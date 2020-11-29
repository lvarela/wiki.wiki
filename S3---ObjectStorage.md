
## aws-cli

### ~/.aws/config Scaleway example
```
[plugins]
endpoint = awscli_plugin_endpoint

[default]
region = fr-par

s3 =
  endpoint_url = https://s3.fr-par.scw.cloud
  signature_version = s3v4
  multipart_threshold = 50MB
  multipart_chunksize = 25MB
s3api =
  endpoint_url = https://s3.fr-par.scw.cloud

cli_history = enabled

#deep archive
[profile db1]
region=us-east-2
output=json
```

### ~/.aws/credentials
```
[default]
aws_access_key_id = 
aws_secret_access_key = 
```
### Commands / Examples
```
 aws s3 cp file.tar.gz s3://container/ --storage-class GLACIER

 aws s3 cp DB.7z s3://db1/ --storage-class DEEP_ARCHIVE --profile db
```

