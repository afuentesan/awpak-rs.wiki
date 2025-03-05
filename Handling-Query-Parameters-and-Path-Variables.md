# Handling Query Parameters and Path Variables

In `awpak-rs`, you can extract query parameters and path variables easily using macros. This allows you to handle dynamic data in your routes.

## Query Parameters

Query parameters are key-value pairs appended to a URL after `?`. To extract them in `awpak-rs`, use the `#[query_param]` or `#[query_params]` macros.

### Extracting a Single Query Parameter
Use `#[query_param]` to extract an individual query parameter:

```rust
#[get(url = "/greet")]
fn greet(
    #[query_param] name: String
) -> String {
    format!("Hello, {}!", name)
}
```

**Example Request:**
```sh
curl "http://127.0.0.1:3001/greet?name=John"
```
**Response:**
```sh
Hello, John!
```

### Extracting Multiple Query Parameters
Use `#[query_params]` to deserialize multiple parameters into a struct:

```rust
#[derive(Deserialize)]
struct SearchParams {
    query: String,
    limit: Option<u32>,
}

#[get(url = "/search")]
fn search(
    #[query_params] params: SearchParams
) -> String {
    format!("Searching for: {}, limit: {:?}", params.query, params.limit)
}
```

**Example Request:**
```sh
curl "http://127.0.0.1:3001/search?query=rust&limit=10"
```
**Response:**
```sh
Searching for: rust, limit: Some(10)
```

## Path Variables

Path variables allow extracting dynamic segments from the URL path. Use `#[path_variable]` to retrieve values from the path.

### Extracting a Single Path Variable

```rust
#[get(url = "/user/{id}")]
fn get_user(
    #[path_variable] id: usize
) -> String {
    format!("User ID: {}", id)
}
```

**Example Request:**
```sh
curl "http://127.0.0.1:3001/user/42"
```
**Response:**
```sh
User ID: 42
```

### Extracting Multiple Path Variables

```rust
#[get(url = "/users/{group}/{id}")]
fn get_user_from_group(
    #[path_variable] group: String,
    #[path_variable] id: usize
) -> String {
    format!("Group: {}, User ID: {}", group, id)
}
```

**Example Request:**
```sh
curl "http://127.0.0.1:3001/users/admin/99"
```
**Response:**
```sh
Group: admin, User ID: 99
```

### Using `FromAsyncStr` to Convert Path Variables

If you need to convert a path variable into a custom type asynchronously, you can implement the `FromAsyncStr` trait.

```rust
struct User {
    id: usize,
    name: String,
}

#[async_trait]
impl FromAsyncStr<User> for User {
    async fn from_async_str(io: &IO, s: &str) -> Result<User, ()> {
        let user = get_user_from_db(s).await;
        Ok(user)
    }
}

#[get(url = "/user_async/{id}")]
fn get_user_async(
    #[path_variable] user: User
) -> String {
    format!("User ID: {}, Name: {}", user.id, user.name)
}
```

In this example:
- The `FromAsyncStr` trait is implemented for `User`, allowing asynchronous retrieval of user data.
- The `#[path_variable]` macro uses this trait to convert the `id` from the URL into a `User` struct.

**Example Request:**
```sh
curl "http://127.0.0.1:3001/user_async/42"
```
**Response:**
```sh
User ID: 42, Name: John Doe
```

## Next Steps
- Learn how to handle request and response headers.
- Implement middleware for logging and authentication.
- Work with request bodies and file uploads.

