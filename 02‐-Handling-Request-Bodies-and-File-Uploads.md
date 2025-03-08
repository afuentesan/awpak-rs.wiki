In `awpak-rs`, you can process request bodies and handle file uploads using specialized macros. These allow extracting JSON payloads, individual parameters, or handling multipart form data.

## Handling JSON Request Bodies

To deserialize a JSON request body into a Rust struct, use the `#[request_body]` macro. The struct must derive both `Deserialize` and `FromValue`:

```rust
#[derive(Deserialize, FromValue)]
struct User {
    name: String,
    age: u8,
}

#[post(url = "/create-user")]
fn create_user(
    #[request_body] user: User
) -> String {
    format!("User {} (age {}) created!", user.name, user.age)
}
```

### Example Request
```sh
curl -X POST http://127.0.0.1:3001/create-user \
     -H "Content-Type: application/json" \
     -d '{"name": "Alice", "age": 30}'
```

### Response
```sh
User Alice (age 30) created!
```

### About `FromValue`
The `FromValue` trait allows types to be constructed from `serde_json::Value`. It is automatically implemented when using `#[derive(FromValue)]`:

```rust
pub trait FromValue
where Self: for<'a> serde::Deserialize<'a>
{
    fn from_value(value: &Value) -> Option<Self> where Self: Sized;
}
```

## Extracting Individual Parameters from the Request Body

To extract individual values from a request body instead of deserializing the entire payload, use `#[body_param]`:

```rust
#[post(url = "/update-age")]
fn update_age(
    #[body_param] age: u8
) -> String {
    format!("Updated age to {}", age)
}
```

## Handling Multipart Requests (Files and Data)

When handling `multipart/form-data` requests, you can extract both **files** and **data** using different macros:
- Use `#[part_file]` and `#[part_files]` for file uploads.
- Use `#[request_body]` and `#[body_param]` for form fields.

### Uploading a Single File

```rust
#[post(url = "/upload")]
fn upload_file(
    #[part_file] file: FileData
) -> String {
    format!("Received file: {} ({} bytes)", file.filename, file.bytes.len())
}
```

### Uploading Multiple Files

```rust
#[post(url = "/upload-multiple")]
fn upload_multiple_files(
    #[part_files] files: Vec<FileData>
) -> String {
    format!("Received {} files", files.len())
}
```

### Handling Multipart Form Data (Files and Fields)

```rust
#[derive(Deserialize, FromValue)]
struct FormData {
    username: String,
    email: String,
}

#[post(url = "/upload-form")]
fn upload_form(
    #[request_body] form: FormData,
    #[part_file] profile_picture: Option<FileData>
) -> String {
    match profile_picture {
        Some(file) => format!("User {} uploaded {}", form.username, file.filename),
        None => format!("User {} uploaded no file", form.username),
    }
}
```

### Example Request (Multipart Form with File and Data)
```sh
curl -X POST http://127.0.0.1:3001/upload-form \
     -F "username=JohnDoe" \
     -F "email=john@example.com" \
     -F "profile_picture=@profile.jpg"
```

## Accessing Request Body and Files in Middleware

In middleware functions, you can access the request body and uploaded files using `io.request.body.value` and `io.request.body.files`:

```rust
#[middleware]
fn log_request_body(mut io: IO) -> MiddlewareResponse {
    if let Some(body) = &io.request.body.value {
        println!("Request body as JSON: {:?}", body);
    }
    
    for file in &io.request.body.files {
        println!("Received file: {} ({} bytes)", file.filename, file.bytes.len());
    }
    
    MiddlewareResponse::Next(io)
}
```

- `io.request.body.value` contains the request body as `serde_json::Value`, allowing field access using the `serde_json` API.
- `io.request.body.files` is a `Vec<FileData>` containing all uploaded files.

## Next Steps
- [Work with request and response headers.](https://github.com/afuentesan/awpak-rs/wiki/03%E2%80%90-Working-with-Request-and-Response-Headers)
- Work with cookies for session management.


