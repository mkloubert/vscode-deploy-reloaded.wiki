[[Home]] >> [[Targets|Home#targets-]] >> s3bucket

# Amazon AWS S3 buckets

Deploys to an Amazon AWS S3 bucket.

**HINT:** By default, before you can use it, you have to create a `credentials` file in your user folder of your operating system with the access keys. Read [Configuring the Access Keys](https://docs.aws.amazon.com/sdk-for-javascript/v2/developer-guide/getting-started-nodejs.html#getting-started-nodejs-configure-keys) to learn more.

But you also have the chance to define a [custom credential provider](#credentials).

```json
{
    "deploy.reloaded": {
        "targets": [
            {
                "type": "s3bucket",
                "name": "My S3 bucket",

                "bucket": "my-bucket"
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `acl`<sup>*</sup> | The [ACL](#acl) for the files in bucket, s. [Access Control List (ACL) Overview](https://docs.aws.amazon.com/en_us/AmazonS3/latest/dev/acl-overview.html#canned-acl). Default: `public-read`. |
| `bucket`<sup>*</sup> | The name of the bucket to deploy to. Default: `vscode-deploy-reloaded` |
| `credentials` | The credentials to use. |
| `customOpts` | An object with custom options. |
| `dir`<sup>*</sup> | The directory inside the bucket where to deploy to. Default: `/` |

<sup>* supports [[placeholders|values]]</sup>

## acl

You have the following options to define the ACL for files of a bucket:

### All files

```json
  "acl": "private"
```

### For specific files

```json
  "acl": {
    "public-read": [ "public/**/*" ],

    "private": {
      "files": "private/**/*",
      "exclude": "private/public/**/*"
    }
  }
```

## credentials

| Name | Description |
| ---- | --------- |
| `config` | The configuration data for the credential provider (class constructor). |
| `type` | The credential provider to use. Default: `shared` |

### type

The following providers are supported:

| Name | Description | Class in [AWS SDK](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/index.html) |
| ---- | --------- | --------- |
| `cognito` | Represents credentials retrieved from STS Web Identity Federation using the Amazon Cognito Identity service. | [CognitoIdentityCredentials](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/CognitoIdentityCredentials.html) |
| `ec2` | Represents credentials received from relative URI specified in the ECS container. | [ECSCredentials](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/ECSCredentials.html) |
| `ec2meta` | Represents credentials received from the metadata service on an EC2 instance. | [EC2MetadataCredentials](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/EC2MetadataCredentials.html) |
| `environment`<sup>*</sup> | Represents credentials from the environment. | [EnvironmentCredentials](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/EnvironmentCredentials.html) |
| `file`<sup>*</sup> | Represents credentials from a JSON file on disk. Relative paths will be mapped to your [home directory](https://nodejs.org/api/os.html#os_os_homedir) (`.vscode-deploy-reloaded` or `.aws` sub folder) or the `.vscode` folder. | [FileSystemCredentials](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/FileSystemCredentials.html) |
| `saml` | Represents credentials retrieved from STS SAML support. | [SAMLCredentials](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/SAMLCredentials.html) |
| `shared`<sup>*</sup> | Represents credentials loaded from shared credentials file. Relative paths will be mapped to your [home directory](https://nodejs.org/api/os.html#os_os_homedir) (`.vscode-deploy-reloaded` or `.aws` sub folder) or the `.vscode` folder. | [SharedIniFileCredentials](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/SharedIniFileCredentials.html) |
| `temp` | Represents temporary credentials retrieved from 'AWS.STS'. | [TemporaryCredentials](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/TemporaryCredentials.html) |
| `web` | Represents credentials retrieved from STS Web Identity Federation support. | [WebIdentityCredentials](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/WebIdentityCredentials.html) |

<sup>* supports [[placeholders|values]]</sup>
