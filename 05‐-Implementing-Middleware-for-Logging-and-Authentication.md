Middleware in `awpak-rs` allows modifying requests and responses before or after they reach an endpoint. This is useful for logging, authentication, request validation, and more.

## Creating a Basic Middleware

Middleware functions receive an `IO` object and return a `MiddlewareResponse`. The `IO` object contains the request and response data, allowing modifications.

### Logging Middleware Example
```rust
#[middleware]
fn logging_middleware(mut io: IO) -> MiddlewareResponse {
    println!("Received request: {} {}", io.request.method, io.request.uri.path);
    MiddlewareResponse::Next(io)
}
```
This middleware logs the incoming request method and path before passing the request to the next middleware or endpoint.

## Authentication Middleware

Authentication middleware checks if a request contains valid authentication credentials before allowing access to an endpoint.

### Example: Token-Based Authentication
```rust
#[middleware]
fn auth_middleware(mut io: IO) -> MiddlewareResponse {
    match io.request.headers.get_value("authorization") {
        Some(token) if token == "Bearer secret_token" => MiddlewareResponse::Next(io),
        _ => {
            io.response.status = 401;
            io.response.body = Some(serde_json::json!({"error": "Unauthorized"}));
            MiddlewareResponse::Cancel(io)
        }
    }
}
```
This middleware:
- Retrieves the `Authorization` header.
- If the token is valid, it allows the request to proceed.
- If not, it cancels the request and returns a `401 Unauthorized` response.

## Applying Middleware to Specific Routes

Middleware can be applied to specific routes using the `urls` parameter:
```rust
#[middleware(urls=["/secure/.*"])]
fn restricted_access_middleware(mut io: IO) -> MiddlewareResponse {
    println!("Accessing a secure route: {}", io.request.uri.path);
    MiddlewareResponse::Next(io)
}
```
This middleware will only run for URLs that start with `/secure/`.

## Controlling Execution Order
Middleware execution order can be controlled using the `order` parameter. Lower values run earlier.
```rust
#[middleware(order = 1)]
fn early_middleware(mut io: IO) -> MiddlewareResponse {
    println!("Early middleware executed");
    MiddlewareResponse::Next(io)
}
```
By default, middleware has an order of `10000`. Customizing the order allows precise control over execution.

## Executing Middleware After the Endpoint

By default, middleware executes **before** the endpoint. If you want a middleware to execute **after** the endpoint, use the `execute_after` parameter:

```rust
#[middleware(execute_after = true)]
fn after_response_middleware(mut io: IO) -> MiddlewareResponse {
    println!("Response status: {}", io.response.status);
    MiddlewareResponse::Next(io)
}
```

This middleware runs **after** the endpoint has processed the request, allowing modifications to the response before it's sent to the client.

## Executing Middleware for Specific HTTP Methods

You can limit middleware execution to specific HTTP methods using the `method` parameter. For example, to execute a middleware **only for POST requests**:

```rust
#[middleware(method = "post")]
fn post_only_middleware(mut io: IO) -> MiddlewareResponse {
    println!("Middleware executed only for POST requests");
    MiddlewareResponse::Next(io)
}
```

This middleware will **only** execute when the request method is `POST`. Other request methods will not trigger it.

## Next Steps
- [Using Configuration Files with `config_file`.](https://github.com/afuentesan/awpak-rs/wiki/06%E2%80%90-Using-Configuration-Files-with-%60config_file%60)
