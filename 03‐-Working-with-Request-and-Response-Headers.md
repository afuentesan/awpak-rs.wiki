In `awpak-rs`, you can access and modify HTTP headers using the `#[request_headers]` and `#[response_headers]` macros. This allows handling metadata such as content types, authentication tokens, and custom headers.

## Accessing Request Headers

To retrieve headers from an incoming request, use the `#[request_headers]` macro:

```rust
#[get(url = "/header-example")]
fn header_example(
    #[request_headers] headers: Headers
) -> String {
    match headers.get_value("content-type") {
        Some(content_type) => format!("Content-Type: {}", content_type),
        None => "Content-Type not found".to_string(),
    }
}
```

### Example Request
```sh
curl -H "Content-Type: application/json" http://127.0.0.1:3001/header-example
```

### Response
```sh
Content-Type: application/json
```

## Modifying Response Headers

To modify headers before sending a response, use the `#[response_headers]` macro:

```rust
#[post(url = "/set-header")]
fn set_header(
    #[response_headers] mut headers: Headers
) -> String {
    headers.replace_header("content-type".to_string(), "application/json".to_string());
    "Header set successfully".to_string()
}
```

### Example Request
```sh
curl -X POST http://127.0.0.1:3001/set-header
```

### Response Headers
```
Content-Type: application/json
```

## Adding and Replacing Headers

You can add multiple headers or replace existing ones using `Headers` methods:

```rust
#[post(url = "/modify-headers")]
fn modify_headers(
    #[response_headers] mut headers: Headers
) -> String {
    headers.add_header("X-Custom-Header".to_string(), "CustomValue".to_string());
    headers.replace_header("Content-Type".to_string(), "text/plain".to_string());
    "Headers modified".to_string()
}
```

## Checking Header Existence

Use `has()` to check if a header is present:

```rust
#[get(url = "/check-header")]
fn check_header(
    #[request_headers] headers: Headers
) -> String {
    if headers.has("authorization") {
        "Authorization header found".to_string()
    } else {
        "Authorization header missing".to_string()
    }
}
```

## Accessing Headers in Middleware

In middleware functions, headers can be accessed through the `IO` struct:

- `io.request.headers` contains the request headers.
- `io.response.headers` contains the response headers.

### Example: Modifying Headers in Middleware

```rust
#[middleware]
fn add_security_headers(mut io: IO) -> MiddlewareResponse {
    io.response.headers.add_header("X-Frame-Options".to_string(), "DENY".to_string());
    io.response.headers.add_header("X-Content-Type-Options".to_string(), "nosniff".to_string());
    MiddlewareResponse::Next(io)
}
```

This middleware adds security headers to every response.

## Next Steps
- [Working with cookies.](https://github.com/afuentesan/awpak-rs/wiki/04%E2%80%90-Working-with-Cookies)
- Using Configuration Files with `config_file`