The following secitions show how to get started with `jotfs` using various storage backends. In all cases, the bucket must be created beforehand. See [Server Configuration](./Server-Configuration.md) for all options. For details on the `jot` client see [Client Configuration](./Client-Configuration) 

  - [AWS S3](#aws-s3)
  - [Google Cloud Storage](#google-cloud-storage)
  - [MinIO](#minio)

## AWS S3 

`jotfs` assumes the object store is AWS S3 by default. It will try to read credentials and congiguration from the standard locations (`$HOME/.aws` and  `$AWS_CONFIG_FILE`). Alternatively, credentials & config may be passed using the flags `-store_region`, `-store_access_key` and `-store_secret_key`.

```
jotfs -store_bucket="my-bucket"
```

## Google Cloud Storage

```
jotfs \
    -store_bucket="my-bucket" \
    -store_endpoint="storage.googleapis.com" \
    -store_region="auto" \
    -store_access_key=<ACCESS KEY>
    -store_secret_key=<SECRET KEY>
```

## MinIO

Connecting to a local [MinIO](https://github.com/minio/minio) instance over a non-encrypted connection:
```
jotfs \
    -store_bucket="my-bucket" \
    -store_endpoint="localhost:9000" \
    -store_path_style \
    -store_disable_ssl \
    -store_region="auto" \
    -store_access_key=<ACCESS KEY>
    -store_secret_key=<SECRET KEY>
```
