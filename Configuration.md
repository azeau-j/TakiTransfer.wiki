# Configuration Guide
TakiTransfer can be configured using a TOML configuration file. The configuration file must be located at:
```
/etc/takitransfer/conf.toml
```
Each change to the configuration require restarting the TakiTransfer service to take effect.

## Default Configuration

By default, TakiTransfer uses the local filesystem for storing files:
```TOML
storage_system = "fs"

[storage_system_config]
directory_path = "/var/takitransfer/datas/"
```

## Available Storage Systems
TakiTransfer supports multiple storage systems. You can choose between:
- [File System](#file-system)
- [Bucket S3](#bucket-s3)

### File System
#### Name: `fs`

#### Properties:
- `directory_path` : Path to the directory where files while be store.

#### Example:
```TOML
storage_system = "fs"

[storage_system_config]
directory_path = "/path/to/datas/"
```

#### Tips:
- Make sure the directory or bucket exists and is writable by the TakiTransfer process.

### Bucket S3
#### Name: `bucket-s3`

#### Properties:
- `bucket`: Name of the bucket.
- `access_key_id`: AWS access key ID.
- `secret_key`: AWS secret key.
- `region`: AWS region.

#### Example:
```TOML
storage_system = "bucket-s3"

[storage_system_config]
bucket = "my-bucket"
access_key_id = "YOUR_ACCESS_KEY"
secret_key = "YOUR_SECRET_KEY"
region = "us-east-1"
```

#### Tips:
- For S3, you can use any S3-compatible provider, not just AWS.