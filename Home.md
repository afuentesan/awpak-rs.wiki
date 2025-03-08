## Welcome to the awpak-rs Wiki

awpak-rs is a lightweight web framework for Rust, built on top of Tokio and Hyper. It simplifies request handling, middleware processing, and response generation using declarative macros.

## Installation

To use `awpak-rs`, add the following dependencies to your `Cargo.toml`:

```toml
[dependencies]
awpak-rs = "0.0.1"
serde = { version = "1.0", features = ["derive"] }
```

## Running the Application

Once the dependencies are added, you can run your application using:

```sh
cargo run
```

## Basic Example

Here's a simple example of a web server using `awpak-rs`:

```rust
use awpak_rs::*;

#[awpak_main(ip = "127.0.0.1", port = "3001")]
fn main() {}

#[get(url = "/hello")]
fn hello() -> &'static str {
    "Hello, world!"
}
```

### Explanation
- `#[awpak_main]` defines the main function and configures the server.
- `#[get(url = "/hello")]` defines a GET endpoint at `/hello`.
- The function `hello()` returns a simple `"Hello, world!"` response.

### Running the Example
After running `cargo run`, you can test the endpoint using `curl`:

```sh
curl http://127.0.0.1:3001/hello
```

This should return:

```sh
Hello, world!
```

## Asynchronous Execution

All endpoint functions and middlewares in `awpak-rs` are executed asynchronously. There is no need to manually mark functions with `async`, as the macros automatically handle this.

This means you can use `await` inside any function annotated with an endpoint macro (such as `#[get]`, `#[post]`, etc.) or inside a middleware function.

### Example: Using `await` in an Endpoint

```rust
async fn fetch_data() -> String {
    tokio::time::sleep(std::time::Duration::from_secs(1)).await;
    "Data loaded".to_string()
}

#[get(url = "/async-example")]
fn async_example() -> String {
    fetch_data().await
}
```

## Next Steps
- [Learn how to handle query parameters and path variables.](https://github.com/afuentesan/awpak-rs/wiki/01.%E2%80%90-Handling-Query-Parameters-and-Path-Variables)
- Learn how to handle query parameters and path variables.
- Implement middleware for logging and authentication.
- Work with request and response headers.
- Handle request bodies and file uploads.

Check out the other pages in the wiki for more details!


