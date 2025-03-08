The `#[config_file]` macro in `awpak-rs` allows loading configuration values from JSON files at runtime. This is useful for managing application settings, database credentials, and other configuration data.

## Defining a Configuration Struct

To use a configuration file, apply the `#[config_file]` macro to a struct. The struct must derive `Deserialize` to enable JSON deserialization.

```rust
#[config_file(path="config/settings.json")]
#[derive(Deserialize)]
struct AppConfig {
    db_user: String,
    db_password: String,
}
```

## Accessing Configuration Values

The `config_file` macro automatically generates a `get_config_file()` function to retrieve configuration values:

```rust
let config = AppConfig::get_config_file();
println!("Database user: {}", config.db_user);
```

## Example Configuration File

The following `config/settings.json` file provides sample configuration values:

```json
{
    "db_user": "admin",
    "db_password": "securepass"
}
```

## Using Dynamic JSON Configuration

If you prefer to store the configuration as a `serde_json::Value`, define an empty struct:

```rust
#[config_file(path="config/settings.json")]
struct AppConfigValue;

let json = AppConfigValue::get_config_file();
let db_user = json.get("db_user").unwrap().as_str().unwrap();
```

## Environment Variables in Configuration Files

You can reference environment variables within configuration files using `{VARIABLE_NAME}` syntax. These values will be replaced at runtime.

### Example Configuration with Environment Variables
```json
{
    "db_user": "{DB_USER}",
    "db_password": "{DB_PASSWORD}"
}
```

If the environment variables are set:
```sh
export DB_USER=admin
export DB_PASSWORD=1234
```

Then `AppConfig::get_config_file().db_user` will return `"admin"` and `db_password` will return `"1234"`.

## Config File Path Resolution

The file path specified in `path` is relative to the application's home directory. The home directory can be set using the `AWPAK_RS_HOME` environment variable:
```sh
export AWPAK_RS_HOME=/home/awpak-rs
```
If `AWPAK_RS_HOME` is not set, the home directory defaults to the current working directory.


