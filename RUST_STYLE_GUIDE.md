# Rust Style Guide

Rust is new to Switch2 and as such our understanding of best practices is fairly immature. Putting together a style guide may make sense to help us standardise around best practices we discover as we use the language in anger. Everything in this guide has been discussed and agreed upon as a team.

## Small constrained types instead of primitive obsession

Where possible we should avoid primitive types like `String` and use smaller, constrainted types. This makes it easier to ensure correctness and reason about the code, as the range of possible values is limited to the sum or product of the type, rather than some practically infinite range.

### Example

Instead of,

```rust
fn f(status: String) -> {}
```

it would be better to use a sum type to limit the range of possibilities (and so errors).

```rust
enum Status {
  Accepted,
  Rejected
};

fn f(status: Status) -> {}
```

## Option naming convention

When assigning an `Option<T>` to a variable, it is a good idea to signify in the variable name itself that the object is optional, either by prefixing it with `maybe` or `opt` or something else. The reason for this is to help avoid declaring shadow variables that can cause confusion. By prefixing the variable name with `maybe` or `opt` we make it clear that the variable is something that maybe contains the value after the prefix.

### Example

```rust
let maybe_user: Option<User> = get_user_by_id(id);

match maybe_user {
  Some(user) => {}
  None => {}
}
```

## Avoid using JSON blobs

When creating structured JSON it is preferred to use a defined type and Serialize it from there. If the producer of the JSON blob is creating it to send to an internal recipient then the recipient would benefit from having a defined structure to Deserialize the data into.

## EventBridge Events Structure

Events dispatched to EventBridge should use the ServiceEvent structure to keep the data format standardised for all recipients.
This can be accomplished by taking the event specific data and adding to the DataOptions enum. The DataOptions enum is an untagged enum meaning that the (De)Serializer will attempt to match against each variant in order and stop at the first match. **NB: If you have an variant which is a subset of another variant, the larger variant should be placed above the subset in the order of the enum**

### Example

```rust
pub struct YourEventData {
  this_id: i32,
  that_value: String,
  this_thing: Vec<u8>
}

#[serde(untagged)]
pub enum DataOptions {
  YourEventData(YourEventData),
}

```
## Functional Core, Imperative Shell

We should follow the `functional core, imperative shell` design pattern. This places core business logic inside a functional core of pure and side-effect free functions. The remaining code, which should constitute "glue" code, should live in the imperative shell where it is responsible for side effects.

The benefit of this approach is that pure functions are easier to test in isolation and easier to compose together, whilst code in the imperative shell is easier to reason about given it consists only of code composing effects and pure functions together.

Our testing approach should reflect this design pattern, where we cover the functional core with unit tests and the imperative shell with integration tests. Integration tests should represent (partial) user journeys and make no use of mocking. Mocking is considered an anti-pattern due to the guarantees we have around type-safety and the fact most of our code will be functional unit-tested code.

### Example

```rust
// Functional Core
// Side-effect free code, easy to unit test
struct Price(f64);

fn sum_prices(prices: Vec<Price>) -> Price {
  Price(prices.iter().map(|p| p.0).sum())
}

fn apply_tax(price: Price) -> Price {
  Price(price.0 * 1.2)
}

// Imperative Shell
// Nothing is happening here besides the glueing of effects with pure functions
// Type-safety guarantees values will be in the right place and errors handled or propagated
// If we want to test the "user journey" then we can write a simple integration test
fn main() {
  reqwest::get("https://api.example.com/prices")
    .await?
    .json::<Vec<Price>>()
    .map(sum_prices)
    .map(|x| apply_tax(x))
    .and_then(async |x| reqwest::post("https://api.example.com/total").json(&x).await)
}
```

## Newtypes

A newtype is a wrapper type around a primitive type, which provides intention to the primitive type and avoids mistakenly passing wrong parameters. A newtype is encoded in Rust as a struct type and helps us avoid the _primitive obsession_ code-smell.

### Example

Create two newtypes `Url` and `Username` wrapping `String` and a function that takes a `Url`, we cannot accidentally give the wrong `String` to the function.

```rust
struct Url(String);

struct Username(String);

fn give_me_a_url(u: Url) -> () {}

let name = Username("hello I am a string")

give_me_a_url(name)
// This will not compile as name =/= Url
```

## Tuple Struct Destructuring

A tuple struct is a struct without named fields, such as in the newtype wrappers above. We can access the inner value of a tuple struct via `.0`, `.1` etc. However, this makes the code harder to read and maintain. Instead we should destructure tuple structs to preserve semantics and readability.

### Example

Imagine we have the following structs:

```rust
struct Person(Name, Age);
struct Name(String);
struct Age(i32);

let person: Person = Person(Name("Harry Potter"), Age(32));
```

We can use `.` to access the inner value of the struct, like so:

```rust
fn f(p: Person) -> () {
  println!("{}", p.0.0, p.0.1)
}
```

But we should prefer to destructure the struct something like this:

```rust
fn f1(Person(Name(name), Age(age)): Person) -> () {
  println!("{}", name, age)
}
```
