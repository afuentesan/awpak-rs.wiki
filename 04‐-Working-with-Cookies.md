Cookies are a common way to manage user sessions and store temporary data between requests. In `awpak-rs`, you can access and modify cookies using the `#[request_cookies]` and `#[response_cookies]` macros.

## Accessing Request Cookies

To retrieve cookies from an incoming request, use the `#[request_cookies]` macro:

```rust
#[get(url = "/get-session")]
fn get_session(
    #[request_cookies] cookies: Cookies
) -> String {
    match cookies.find_first_by_name("session_id") {
        Some(cookie) => format!("Session ID: {}", cookie.value()),
        None => "No session cookie found".to_string(),
    }
}
```

### Example Request
```sh
curl -b "session_id=abc123" http://127.0.0.1:3001/get-session
```

### Response
```sh
Session ID: abc123
```

## Setting Cookies in the Response

To set cookies in the response, use the `#[response_cookies]` macro:

```rust
#[post(url = "/set-session")]
fn set_session(
    #[response_cookies] mut res_cookies: Cookies
) -> String {
    res_cookies.add_cookie("session_id=xyz789; Path=/; HttpOnly;").unwrap();
    "Session cookie set".to_string()
}
```

### Example Request
```sh
curl -X POST http://127.0.0.1:3001/set-session
```

### Response Headers
```
Set-Cookie: session_id=xyz789; Path=/; HttpOnly;
```

## Updating or Removing Cookies

You can replace existing cookies using `replace_cookie`:

```rust
#[post(url = "/update-session")]
fn update_session(
    #[response_cookies] mut res_cookies: Cookies
) -> String {
    res_cookies.replace_cookie("session_id=new_value;").unwrap();
    "Session updated".to_string()
}
```

To delete a cookie, set its expiration date to the past:

```rust
#[post(url = "/logout")]
fn logout(
    #[response_cookies] mut res_cookies: Cookies
) -> String {
    res_cookies.replace_cookie("session_id=; Expires=Thu, 01 Jan 1970 00:00:00 GMT;").unwrap();
    "Logged out, session cleared".to_string()
}
```

## Accessing Cookies in Middleware

In middleware functions, you can access and modify cookies using `io.request.cookies` and `io.response.cookies`:

```rust
#[middleware]
fn log_cookies(mut io: IO) -> MiddlewareResponse {
    for (name, values) in &io.request.cookies.cookies {
        println!("Request cookie: {} = {:?}", name, values);
    }
    
    io.response.cookies.add_cookie("tracking_id=abc123; Path=/;").unwrap();
    MiddlewareResponse::Next(io)
}
```

## Next Steps
- [Implementing Middleware for Logging and Authentication.](https://github.com/afuentesan/awpak-rs/wiki/05%E2%80%90-Implementing-Middleware-for-Logging-and-Authentication)