# Using presigned URLs to share data

An S3 presigned URL is a temporary URL which allows you to grant access to specific file(s) within a bucket to your collaborators, without making your bucket public, and without your collaborators needing EIDF S3 accounts, access keys or secrets.

Presigned URLs can be used to allow collaborators to either download files from or upload files into your bucket.

Presigned URLs offer greater security than policies for allowing non-EIDF collaborators access to your bucket in that they grant access to the recipient of the URL only. Presigned URLs can be coupled with a policy that can further constrain access to hosts with specific IP addresses only.

!!! Note "Why not use a policy that allows anonymous public uploads?"

    [Create an anonymous S3 download link for a project bucket](policies.md#create-an-anonymous-s3-download-link-for-a-project-bucket) shows an example of a policy that allows anonymous downloads only within a specific time period from only from hosts which have specific IPs addresses. Why not use a complementary policy that allows anonymous public uploads?

    While such a policy can be defined, it would be insecure. Anyone who knows the bucket URL and expected key could upload anything. While constraining uploads to a specific time period and set of IP addresses does offer some degree of security, it does not prevent anyone with access to those hosts from uploading a malicious file or one that is very large.

!!! Info "More information on S3 presigned URLs"

    This page is a necessarily brief introduction to the rich topic of S3 presigned URLs For more information, see, for example, AWS pages on:

    * [Sharing objects with presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/ShareObjectPreSignedURL.html).
    * [Presigned URLs](https://docs.aws.amazon.com/boto3/latest/guide/s3-presigned-urls.html).

---

## Create an S3 account for presigned URLs

As will be seen, part of a presigned URL includes the access key used when creating it. As an access key is equivalent to a username, sharing a presigned URL with an access key is acceptable, whereas a secret, which is equivalent to a password, and which must be kept private, is never included within a presigned URL.

However, to ensure that your own S3 account's access key does not need to be made public, a dedicated S3 account can be used to create presigned URLs. This account can be created and your bucket configured as follows.

Assuming you have a bucket that you want to create presigned URLs for, to allow for downloads and/or uploads:

1. Create, or ask your project lead to create, an S3 account for using with presigned URLs with the maximum number of buckets set to zero, and with a maximum storage quota of 1 byte. See [Create an S3 account for collaboration](manage.md#create-an-s3-account-for-collaboration).
1. Apply a policy that grants access to your bucket to this presigned URL S3 account:
    - Grant `Action` `s3:GetObject` for downloads. An example is given in [Grant S3 account for presigned URLs read-only access](#grant-s3-account-for-presigned-urls-read-only-access), below.
    - Grant `Action` `s3:PutObject` for uploads. An example is given in [Grant S3 account for presigned URLs write-only access](#grant-s3-account-for-presigned-urls-write-only-access), below.
1. Use the access key and secret for the S3 you created for using with presigned URLs to create a presigned URL for the bucket or files within it.

---

## Create presigned URLs to download files from a bucket

### Grant S3 account for presigned URLs read-only access

If you followed the recommendation to [Create an S3 account for presigned URLs](#create-an-s3-account-for-presigned-urls), then you need to apply a policy that allows this account to download files. Here is a policy document which grants to your S3 account for presigned URLs read-only access to your bucket, constraining downloads only to files with a `downloads/` prefix:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "GuestGet",
            "Effect": "Allow",
            "Principal": {
                "AWS": [
                    "arn:aws:iam::eidfNNN:user/nnnurluser"
                ]
            },
            "Action": [
                "s3:GetObject"
            ],
            "Resource": [
                "arn:aws:s3:::mybucket/downloads/*"
            ]
        }
    ]
}
```

Here, `eidfNNN` is the project to which the bucket belongs, and `nnnurluser` is the S3 account created specifically for creating presigned URLs only.

Here is the same policy document, defined programmatically in Python:

```python
bucket_name = 'mybucket'
prefix = 'downloads/*'
guest_project = 'eidfNNN'
guest_account = 'nnnurluser'

# Define bucket policy with 'Principal' and 'Resource' values defined
# using Python f-strings so that the values of 'guest_project',
# 'guest_account' and 'bucket_name' are inserted.
bucket_policy = {
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "GuestGet",
            "Effect": "Allow",
            "Principal": {
                "AWS": [
                    f"arn:aws:iam::{guest_project}:user/{guest_account}"
                ]
            },
            "Action": [
                "s3:GetObject"
            ],
            "Resource": [
               f"arn:aws:s3:::{bucket_name}/{prefix}"
            ]
        }
    ]
}
```

For more information on S3 policies and applying them to buckets, see [Using policies to share data](./policies.md).

!!! Tip "Constrain downloads to a single file"

    To apply a policy to constrain to downloads to a single file, specify the complete key for the file as the prefix, for example, `downloads/edinburgh.csv`.

!!! Tip "Constrain downloads to specific IP addresses"

    A policy statement can be added to constrain the use of a presigned URL to a specific IP address or range of IP addresses. For example, the following constrains use of a presigned URL for bucket `mybucket` and prefix `downloads/*` to a host with IP address `10.24.9.999` only:

    ```json
    {
        "Sid": "DenyUnknownIPs",
        "Effect": "Deny",
        "Principal": "*",
        "Action": "s3:GetObject",
        "Resource": "arn:aws:s3:::mybucket/downloads/*",
        "Condition": {
            "NotIpAddress": {
                "aws:SourceIp": [
                    "10.24.9.999/32"
                ]
            }
        }
    }
    ```

    `SourceIp` can be a comma-delimited list of one or more IP addresses in CIDR notation i.e., of form `<ip-address>/<routing-prefix>`. Use a `<routing-prefix>` of 32 to specify a single IP address (e.g., `11.22.33.44/32`) or 24 to specify a range of 256 addresses (e.g., `11.22.33.0/24)`.

### Create a presigned download URL using AWS CLI

To create a presigned URL for a specific file, run:

```bash
aws s3 presign s3://<bucket>/<key> [--expires-in <seconds>]
```

where `--expires-in` specifies an optional expiry time (default 3600 seconds (1 hour), maximum 604800 seconds (7 days)).

For example:

```bash
$ aws s3 presign s3://mybucket/downloads/edinburgh.csv --expires-in 15
https://s3.eidf.ac.uk/mybucket/downloads/edinburgh.csv?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=1234567890ABCDEF1234%2F20261217%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20261217T162443Z&X-Amz-Expires=15&X-Amz-SignedHeaders=host&X-Amz-Signature=bd534b3b2d956f3ac514a794ca6220817b25f57fa354458a3c853b07fd38d2de
```

The URL can now be shared with a collaborator who can use the URL via a browser or programmatically, by issuing an HTTP GET request, to download the file. For example, using cURL (with `-s` to suppress download progress, `-i` to display response headers and `-x` to specify the HTTP operation):

```bash
$ curl -s -i -X GET https://s3.eidf.ac.uk/mybucket/downloads/edinburgh.csv?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=1234567890ABCDEF1234%2F20261217%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20261217T162443Z&X-Amz-Expires=15&X-Amz-SignedHeaders=host&X-Amz-Signature=bd534b3b2d956f3ac514a794ca6220817b25f57fa354458a3c853b07fd38d2de
HTTP/1.1 200 OK
...
name,postcode
The University of Edinburgh,EH8 9YL
Edinburgh Napier University,EH14 1DJ
Heriot-Watt University,EH14 4AS
Queen Margaret University,EH21 6UU
```

!!! Info "Presigned URL query parameters"

    The presigned URL consists of the following query parameters:

    | Parameter           | Description |
    | ------------------- | ----------- |
    | X-Amz-Algorithm     | AWS Signature (e.g., AWS4) and signing algorithm (e.g., HMAC-SHA256) |
    | X-Amz-Credential    | URL-encoded credential of form `<access_key>/<date>/<s3_service_region>/s3/aws4_request`. Note, URL-encoding converts `/` to `%2F`. |
    | X-Amz-Date          | Date and time URL was created, of form `<YYYY><MM><DD><HH><MM><SS>Z` |
    | X-Amz-Expires       | Time (seconds) after which URL expires |
    | X-Amz-SignedHeaders | HTTP headers used to calculate signature | 
    | X-Amz-Signature     | Signature to authenticate request |

    For more information, see [Authenticating Requests: Using Query Parameters (AWS Signature Version 4)](https://docs.aws.amazon.com/AmazonS3/latest/developerguide/sigv4-query-string-auth.html).

!!! Info "Presigned URLs do not prefix bucket names with EIDF project names"

    As the presigned URL includes an access key, the EIDF S3 Service itself can infer from the access key the associated project.

!!! Info "Presigned URLs and access keys"

    Part of a presigned URL includes the access key used when creating it. As an access key is equivalent to a username, this is acceptable, whereas a secret, which is equivalent to a password, is never included and must be kept private.

    However, to ensure that your own S3 account's access key does not need to be made public, you can [Create an S3 account for presigned URLs](#create-an-s3-account-for-presigned-urls) which was described earlier.

!!! Info "Presigned URLs are created client-side"

    When a presigned URL is created, the EIDF S3 service itself is not contacted. The EIDF S3 service does not maintain a list of presigned URLs.

    Instead, the presigned URL's query parameters include all the information needed to authenticate the request, identify the bucket and file, and deny access after the expiry time. The signature prevents any tampering with these other parameters by a client. For example, if given the URL above, a client were to change `edinburgh.csv` to `glasgow.csv`, then their use of the URL would result in an 'HTTP/1.1 403 Forbidden' error with response:

    ```xml
    <?xml version="1.0" encoding="UTF-8"?>
    <Error>
    <Code>SignatureDoesNotMatch</Code>
    <Message></Message>
    <RequestId>tx00000570b43656cbfcbb8-006b240ccb-1770847450-default</RequestId>
    <HostId>1770847450-default-default</HostId>
    </Error>
    ```

Any attempt to use the URL after the expiry results in an 'HTTP/1.1 403 Forbidden' error with response:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Error>
<Code>AccessDenied</Code>
<Message>The pre-signed URL has expired</Message>
<RequestId>tx000006acf37dc697db10a-006b240cda-1772738675-default</RequestId>
<HostId>1772738675-default-default</HostId>
</Error>
```


!!! Warning "Expiry times must be no greater than 604800 seconds (7 days)"

    Any expiry time can be set. However, if you set an expiry time greater than 604800 seconds (7 days), then anyone using the URL will get an 'HTTP/1.1 403 Forbidden' error with response: 

    ```xml
    <?xml version="1.0" encoding="UTF-8"?>
    <Error>
    <Code>AccessDenied</Code>
    <Message></Message>
    <RequestId>tx000004f72ff5c4feb7e54-006b227a6e-1772736449-default</RequestId>
    <HostId>1772736449-default-default</HostId>
    </Error>
    ```

    It is up to you to ensure that the expiry date is less than 604800 seconds.

!!! Tip "Deactivating a presigned URL"

    As presigned URLs are created by S3 clients, once you have shared a presigned URL with a collaborator, your only means of deactivating the URL before its expiry time is to do one of:

    * Delete, move, or rename the file.
    * Update the bucket policy to either deny access to the S3 account, or the file cited in the presigned URL.
    * Rotate the access key for the S3 account which you used to create the presigned URL.

!!! Tip "Download URLs for multiple files"

    AWS CLI cannot be used to create a presigned URL to download multiple files from a project bucket.

    You can either create a presigned download URL for each file or bundle the files up into a 'tar' file or 'zip' file, then create a presigned download URL for the bundle.

### Create a presigned download URL using Python

Use Boto3's [generate_presigned_url](https://docs.aws.amazon.com/boto3/latest/reference/services/s3/client/generate_presigned_url.html) to create a presigned download URL.

There follows the source code for an example Python script, `create_presigned_download_url.py` that creates a presigned download URL for a file in a bucket.

```python
#!/usr/bin/env python
"""
Create a presigned S3 download URL for a file.

Usage::

    python create_presigned_download_url.py \
        <bucket> <key> <expiry>

    python create_presigned_download_url.py \
        mybucket downloads/edinburgh.csv 60

``<bucket>`` is assumed to exist and have a file with key, ``<key>``.

``<expiry>`` is an expiry time in seconds. The maximum allowed is
604800 seconds (7 days).

The presigned S3 download URL is printed.
"""
import sys
import boto3
from botocore.client import Config
from botocore.exceptions import ClientError

# Bucket in project
bucket_name = sys.argv[1]
# Key
key = sys.argv[2]
# URL expiry time (seconds)
expiry = int(sys.argv[3])
# The maximum allowed expiry is 604800 seconds (7 days). Any expiry
# greater than that could be accepted, but attempts to use the URL
# would raise '403 Forbidden' with detail 'Access Denied' for
# clients. So, prevent such an expiry being set.
assert expiry <= 604800, \
       "Expiry must be less than 604800 seconds (7 days)"

s3client = boto3.client(
    's3',
    endpoint_url='https://s3.eidf.ac.uk',
    config=Config(
        signature_version='s3v4',
        s3={'addressing_style': 'path'}
    )
)

try:
    response = s3client.generate_presigned_url(
        ClientMethod='get_object',
        Params={
            'Bucket': bucket_name,
            'Key': key
        },
        ExpiresIn=expiry
    )
except ClientError as e:
    print(str(e))
    sys.exit(1)
print(response)
```

The script can be run as follows.

```bash
python create_presigned_download_url.py <bucket> <key> <expiry>
```

where:

* `<bucket>` is assumed to exist and have a file with key, `<key>`.
* `<expiry>` is an expiry time in seconds. The maximum allowed is 604800 seconds (7 days).

The presigned S3 download URL is printed.

For example:

```bash
$ python create_presigned_download_url.py mybucket downloads/edinburgh.csv 15
https://s3.eidf.ac.uk/mybucket/downloads/edinburgh.csv?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=1234567890ABCDEF1234%2F20261217%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20261217T162443Z&X-Amz-Expires=15&X-Amz-SignedHeaders=host&X-Amz-Signature=bd534b3b2d956f3ac514a794ca6220817b25f57fa354458a3c853b07fd38d2de
```

The URL can now be shared with a collaborator who can use the URL via a browser or programmatically, by issuing an HTTP GET request, to download the file. For example, using cURL:


```bash
$ curl -s -i -X GET https://s3.eidf.ac.uk/mybucket/downloads/edinburgh.csv?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=1234567890ABCDEF1234%2F20261217%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20261217T162443Z&X-Amz-Expires=15&X-Amz-SignedHeaders=host&X-Amz-Signature=bd534b3b2d956f3ac514a794ca6220817b25f57fa354458a3c853b07fd38d2de
HTTP/1.1 200 OK
...
name,postcode
The University of Edinburgh,EH8 9YL
Edinburgh Napier University,EH14 1DJ
Heriot-Watt University,EH14 4AS
Queen Margaret University,EH21 6UU
```

!!! Note "`addressing_style`, Boto3 and Ceph S3"

    Boto3 [Presigned URLs](https://docs.aws.amazon.com/boto3/latest/guide/s3-presigned-urls.html) comments that:

    > It is recommended [...] to use virtual-hosted style addressing `s3={'addressing_style': 'virtual'}` when generating presigned URLs.

    With virtual-hosted style addressing, Boto3 will create presigned URLs of form `https://<bucket>.s3.eidf.ac.uk/`. However Ceph S3, by default, uses path-style addressing i.e., `https://s3.eidf.ac.uk/<bucket>/`. This requires that Boto3 be configured with `s3={'addressing_style': 'path'}` when creating presigned URLs for the EIDF S3 Service.

!!! Tip "Download URLs for multiple files"

   Boto3 `generate_presigned_url` cannot be used to create a presigned URL to download multiple files from a project bucket. You can either create a presigned download URL for each file or bundle the files up into a 'tar' file or 'zip' file, then create a presigned download URL for the bundle.

---

## Create presigned URLs to upload files to a bucket

### Grant S3 account for presigned URLs write-only access

If you followed the recommendation to [Create an S3 account for presigned URLs](#create-an-s3-account-for-presigned-urls), then you need to apply a policy that allows this account to upload files. Here is a policy document which grants to your S3 account for presigned URLs write-only access to your bucket, constraining uploads only to files with an `uploads/` prefix:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "GuestPut",
            "Effect": "Allow",
            "Principal": {
                "AWS": [
                    "arn:aws:iam::eidfNNN:user/nnnurluser"
                ]
            },
            "Action": [
                "s3:PutObject"
            ],
            "Resource": [
                "arn:aws:s3:::mybucket/uploads/*"
            ]
        }
    ]
}
```

Here, `eidfNNN` is the project to which the bucket belongs, and `nnnurluser` is the S3 account created specifically for creating presigned URLs only.

Here is the same policy document, defined programmatically in Python:

```python
bucket_name = 'mybucket'
prefix = 'uploads/*'
guest_project = 'eidfNNN'
guest_account = 'nnnurluser'

# Define bucket policy with 'Principal' and 'Resource' values defined
# using Python f-strings so that the values of 'guest_project',
# 'guest_account' and 'bucket_name' are inserted.
bucket_policy = {
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "GuestPut",
            "Effect": "Allow",
            "Principal": {
                "AWS": [
                    f"arn:aws:iam::{guest_project}:user/{guest_account}"
                ]
            },
            "Action": [
                "s3:PutObject",
            ],
            "Resource": [
                f"arn:aws:s3:::{bucket_name}/{prefix}"
            ]
        }
    ]
}
```

!!! Note "Grant S3 account for presigned URLs read and write access"

    If you want to grant the S3 account for presigned URLs both read and write acess, then you need to apply a combined policy including both the policy statements above and those of [Grant S3 account for presigned URLs read-only access](#grant-s3-account-for-presigned-urls-read-only-access) described earlier.

!!! Info "Why does the policy not require that the bucket owner be granted full control over uploaded files?"

    This can be enforced when the presigned URLs are created as is shown below.


!!! Tip "Constrain uploads from specific IP addresses"

    A policy statement can be added to constrain the use of a presigned URL to a specific IP address or range of IP addresses. For example, the following constrains use of a presigned URL for bucket `mybucket` and prefix `uploads/*` to a host with IP address `10.24.9.999` only:

    ```json
    {
        "Sid": "DenyUnknownIPs",
        "Effect": "Deny",
        "Principal": "*",
        "Action": "s3:PutObject",
        "Resource": "arn:aws:s3:::mybucket/uploads/*",
        "Condition": {
            "NotIpAddress": {
                "aws:SourceIp": [
                    "10.24.9.999/32"
                ]
            }
        }
    }
    ```

    `SourceIp` can be a comma-delimited list of one or more IP addresses in CIDR notation i.e., of form `<ip-address>/<routing-prefix>`. Use a `<routing-prefix>` of 32 to specify a single IP address (e.g., `11.22.33.44/32`) or 24 to specify a range of 256 addresses (e.g., `11.22.33.0/24)`.

### Create a presigned upload URL using AWS CLI

AWS CLI cannot be used to create a presigned URL to upload a file into a bucket.

### Create a presigned upload URL using Python

Boto3's [generate_presigned_url](https://docs.aws.amazon.com/boto3/latest/reference/services/s3/client/generate_presigned_url.html) can also be used to create presigned URLs for file uploads.

There follows the source code for an example Python script, `create_presigned_upload_url.py` that creates a presigned upload link for a file in a bucket.

```python
#!/usr/bin/env python
"""
Create a presigned S3 upload URL for a file.

Usage::

    python create_presigned_upload_url.py \
        <bucket> <key> <expiry>

    python create_presigned_upload_url.py \
        mybucket uploads/city.csv 60

``<bucket>`` is assumed to exist.

``<key>`` is the key to be given to the file when uploaded into
``<bucket>``.

``<expiry>`` is an expiry time in seconds. The maximum allowed is
604800 seconds (7 days).

The presigned S3 upload URL is printed.
"""
import sys
import boto3
from botocore.client import Config
from botocore.exceptions import ClientError

# Bucket in project
bucket_name = sys.argv[1]
# Key
key = sys.argv[2]
# URL expiry time (seconds)
expiry = int(sys.argv[3])
# The maximum allowed expiry is 604800 seconds (7 days). Any expiry
# greater than that could be accepted, but attempts to use the URL
# would raise '403 Forbidden' with detail 'Access Denied' for
# clients. So, prevent such an expiry being set.
assert expiry <= 604800, \
              "Expiry must be less than 604800 seconds (7 days)"

s3client = boto3.client(
    's3',
    endpoint_url='https://s3.eidf.ac.uk',
    config=Config(
        signature_version='s3v4',
        s3={'addressing_style': 'path'}
    )
)

try:
    response = s3client.generate_presigned_url(
        ClientMethod='put_object',
        Params={
            'Bucket': bucket_name,
            'Key': key,
            "ACL": "bucket-owner-full-control"
        },
        ExpiresIn=expiry
    )
except ClientError as e:
    print(str(e))
    sys.exit(1)
print(response)
```

The script can be run as follows.

```bash
python create_presigned_upload_url.py <bucket> <key> <expiry>
```

where:

* `<bucket>` is assumed to exist.
* `<key>` is the key to be given to the file when uploaded into `<bucket>`.
* `<expiry>` is an expiry time in seconds. The maximum allowed is 604800 seconds (7 days).

The presigned S3 upload URL is printed.

For example:

```bash
$ python create_presigned_upload_url.py mybucket uploads/city.csv 15
https://s3.eidf.ac.uk/mybucket/uploads/city.csv?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=1234567890ABCDEF123456%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20261217T162459Z&X-Amz-Expires=15&X-Amz-SignedHeaders=host%3Bx-amz-acl&X-Amz-Signature=147b10596c2e38815b9372bf58618c495ae919041bf776b1b4f9b552990bdf60
```

!!! Info "Why require `bucket-owner-full-control`?"

    The URL requires that the uploader grant full control over the uploaded file to the bucket owner. By default, the owner of the uploaded file is the S3 account associated with the access token used to create the presigned URL. If using a dedicated S3 account for provisioning presigned upload links, as recommended in [Create an S3 account for presigned URLs](#create-an-s3-account-for-presigned-urls) earlier, then requiring this grant allows for the bucket owner to access any files that have been uploaded.

The URL can now be shared with a collaborator who can use the URL programmatically, by issuing an HTTP PUT request, to upload the file, with the requirement that the HTTP request include a `x-amz-acl: bucket-owner-full-control` header. For example, using cURL:

```bash
$ curl -s -i -X PUT -H "x-amz-acl: bucket-owner-full-control" -T ${DATA}/aberdeen.csv ${URL}
HTTP/1.1 200 OK
...
```

If the  `x-amz-acl: bucket-owner-full-control` header is not provided, then any attempt to use the URL results in an 'HTTP/1.1 403 Forbidden' error with response:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Error>
<Code>SignatureDoesNotMatch</Code>
<Message></Message>
<RequestId>tx0000090c2421c3ffe11c4-006b23d70c-1771988958-default</RequestId>
<HostId>1771988958-default-default</HostId>
</Error>
```

### Create a presigned multi-file upload URL using Python

Boto3's [generate_presigned_post](https://docs.aws.amazon.com/boto3/latest/reference/services/s3/client/generate_presigned_post.html) can also be used to create presigned URLs for file uploads. This function allows for richer constraints on the file uploads, for example, mandating minimum and maximum file sizes or content types. It can also be used to provide reusable URLs that can be used to upload multiple files into a bucket. Rather than a URL that can be used with HTTP PUT, this function returns a URL to be used with HTTP POST and the expected form fields for the HTTP POST.

Below is the source code for an example Python script, `create_presigned_multi_file_upload_url.py` that creates a presigned upload link for uploading multiple files into a bucket and which enforces a maximum file size.

```python
#!/usr/bin/env python
"""
Create a presigned S3 upload URL for multiple files.

Usage::

    python create_presigned_multi_file_upload_url.py \
        <project> <bucket> <prefix> <max_size> <expiry> \
        [<curl_file>]

    python create_presigned_multi_file_upload_url.py \
        eidfNNN mybucket uploads 1024 120 upload_sh

``<bucket>`` is assumed to exist and belong to a user of
``<project>``.

``<prefix>`` is the prefix to be given to the file keys when uploaded
into ``<bucket>``.

``<max_size>`` is a maximum file size in bytes.

``<expiry>`` is an expiry time in seconds. The maximum allowed is
604800 seconds (7 days).

The following are printed:

* Presigned URL to POST to.
* Required form fields for POST to presigned URL.
* Presigned URL policy document (base64-decoded).

If ``<curl_file>`` is provided, then a bash script with the cURL
command to POST files to the presigned URL is written to this
file. The bash script accepts a file to upload as an argument and can
be run as follows::

    bash <curl_file> <file_to_upload>
"""
import base64
import shlex
import sys
import boto3
from botocore.client import Config
from botocore.exceptions import ClientError

# EIDF project
project = sys.argv[1]
# Bucket in project
bucket_name = sys.argv[2]
# Key prefix
prefix = sys.argv[3]
# Maximum file size (bytes)
max_file_size = int(sys.argv[4])
# URL expiry time (seconds)
expiry = int(sys.argv[5])
curl_file = None
if len(sys.argv) > 6:
    curl_file = sys.argv[6]

# The maximum allowed expiry is 604800 seconds (7 days). Any expiry
# greater than that could be accepted, but attempts to use the URL
# would raise '403 Forbidden' with detail 'Access Denied' for
# clients. So, prevent such an expiry being set.
assert expiry <= 604800, \
       "Expiry must be less than 604800 seconds (7 days)"

s3client = boto3.client(
    's3',
    endpoint_url='https://s3.eidf.ac.uk',
    config=Config(
        signature_version='s3v4',
        s3={'addressing_style': 'path'}
    )
)

try:
    response = s3client.generate_presigned_post(
        Bucket=f"{bucket_name}",
        # '${filename} tells S3 to use the uploaded file's name
        # as part of the key.
        Key=(prefix + "/${filename}"),
        Fields={
            'acl': 'bucket-owner-full-control'
        },
        Conditions=[
            # Constrain minimum and maximum allowable file size.
            ["content-length-range", 1, max_file_size],
            {'acl': 'bucket-owner-full-control'}
        ],
        ExpiresIn=expiry
    )
except ClientError as e:
    print(str(e))
    sys.exit(1)

# When using POST URLs within the EIDF S3 Service, the project name
# needs to prefix the bucket name, so customise the URL.
response['url'] = response['url'].replace(bucket_name,
                                          f"{project}:{bucket_name}")

print("\nPresigned URL to POST to:\n")
print(response['url'])
print("\nRequired form fields for POST to presigned URL:\n")
for k, v in response['fields'].items():
    print(f"{k}: {v}")
print("\nPresigned URL policy document (base64-decoded):\n")
print(base64.b64decode(response['fields']['policy']))

if curl_file:
    fields = " \\\n  ".join(
        f"-F {shlex.quote(f'{k}={v}')}" for k, v in
        response['fields'].items()
        )
    with open(curl_file, 'w', encoding='utf-8') as f:
        f.write(f"curl -i -X POST {shlex.quote(response['url'])} \\\n"
                f"  {fields} \\\n"
                f"  -F file=@$1\n")
```

!!! Note "Presigned URLs created by `generate_presigned_post` need to prefix prefix bucket names with EIDF project names"

    Both `generate_presigned_url` and `generate_presigned_post` return a `url` field in their response which includes the bucket name e.g., `https://s3.eidf.ac.uk/mybucket`. 

    For `generate_presigned_url`, as the presigned URL includes an access key, the EIDF S3 Service itself can infer from the access key the associated project.

    However, for `generate_presigned_post`, the URL does not include an access key. Instead, this is provided as part of the body of the POST request. As Ceph S3 looks up the bucket before parsing this request body, it will assume that the bucket is in the default tenancy and either raise a `NoSuchBucket` or `AccessDenied` error. The URL must be edited to prefix the bucket name with the name of the EIDF project to which the bucket belongs e.g., `https://s3.eidf.ac.uk/eidfNNN:mybucket`.

The script can be run as follows.

```bash
python create_presigned_multi_file_upload_url.py \
    <project> <bucket> <prefix> <max_size> <expiry> \
    [<curl_file>]
```

where:

* `<bucket>` is assumed to exist and belong to a user of `<project>`.
* `<prefix>` is the prefix to be given to the file keys when uploaded into `<bucket>`.
* `<max_size>` is a maximum file size in bytes.
* `<expiry>` is an expiry time in seconds. The maximum allowed is 604800 seconds (7 days).

The following are printed:

* Presigned URL to POST to.
* Required form fields for POST to presigned URL.
* Presigned URL policy document (base64-decoded).

If `<curl_file>` is provided, then a bash script with the cURL command to POST files to the presigned URL is written to this file. The bash script accepts a file to upload as an argument and can be run as follows:
```bash
bash <curl_file> <file_to_upload> 
```

For example:
```bash
$ python create_presigned_multi_file_upload_url.py eidfNNN mybucket uploads 1024 15 upload.sh
Required form fields for POST to presigned URL:

acl: bucket-owner-full-control
key: uploads/${filename}
x-amz-algorithm: AWS4-HMAC-SHA256
x-amz-credential: 1234567890ABCDEF1234/20261217/us-east-1/s3/aws4_request
x-amz-date: 20261217T162517Z
policy: eyJleHBpcmF0aW9uIjogIjIwMjYtMTItMTdUMTY6MjU6MzJaIiwgImNvbmRpdGlvbnMiOiBbWyJjb250ZW50LWxlbmd0aC1yYW5nZSIsIDEsIDEwMjRdLCB7ImFjbCI6ICJidWNrZXQtb3duZXItZnVsbC1jb250cm9sIn0sIHsiYnVja2V0IjogIm15YnVja2V0In0sIFsic3RhcnRzLXdpdGgiLCAiJGtleSIsICJ1cGxvYWRzLyJdLCB7IngtYW16LWFsZ29yaXRobSI6ICJBV1M0LUhNQUMtU0hBMjU2In0sIHsieC1hbXotY3JlZGVudGlhbCI6ICJKRUFKQk1ZQzZRNDY4RUVITUcwTS8yMDI2MTIxNy91cy1lYXN0LTEvczMvYXdzNF9yZXF1ZXN0In0sIHsieC1hbXotZGF0ZSI6ICIyMDI2MTIxN1QxNjI1MTdaIn1dfQ==
x-amz-signature: d28c54e8a510baa0d76bf0de676773d1ed0537d0d049ed8257c91547572a819f

Presigned URL policy document (base64-decoded):

b'{"expiration": "2026-12-17T16:25:32Z", "conditions": [["content-length-range", 1, 1024], {"acl": "bucket-owner-full-control"}, {"bucket": "mybucket"}, ["starts-with", "$key", "uploads/"], {"x-amz-algorithm": "AWS4-HMAC-SHA256"}, {"x-amz-credential": "1234567890ABCDEF1234/20261217/us-east-1/s3/aws4_request"}, {"x-amz-date": "20261217T162517Z"}]}'
```
```bash
$ cat upload.sh
curl -i -X POST https://s3.eidf.ac.uk/eidfNNN:mybucket \
  -F acl=bucket-owner-full-control \
  -F 'key=uploads/${filename}' \
  -F x-amz-algorithm=AWS4-HMAC-SHA256 \
  -F x-amz-credential=1234567890ABCDEF1234/20261217/us-east-1/s3/aws4_request \
  -F x-amz-date=20261217T162517Z \
  -F policy=eyJleHBpcmF0aW9uIjogIjIwMjYtMTItMTdUMTY6MjU6MzJaIiwgImNvbmRpdGlvbnMiOiBbWyJjb250ZW50LWxlbmd0aC1yYW5nZSIsIDEsIDEwMjRdLCB7ImFjbCI6ICJidWNrZXQtb3duZXItZnVsbC1jb250cm9sIn0sIHsiYnVja2V0IjogIm15YnVja2V0In0sIFsic3RhcnRzLXdpdGgiLCAiJGtleSIsICJ1cGxvYWRzLyJdLCB7IngtYW16LWFsZ29yaXRobSI6ICJBV1M0LUhNQUMtU0hBMjU2In0sIHsieC1hbXotY3JlZGVudGlhbCI6ICJKRUFKQk1ZQzZRNDY4RUVITUcwTS8yMDI2MTIxNy91cy1lYXN0LTEvczMvYXdzNF9yZXF1ZXN0In0sIHsieC1hbXotZGF0ZSI6ICIyMDI2MTIxN1QxNjI1MTdaIn1dfQ== \
  -F x-amz-signature=d28c54e8a510baa0d76bf0de676773d1ed0537d0d049ed8257c91547572a819f \
  -F file=@$1
```

!!! Info "Presigned URL form fields"

    To use the presigned URL requires submitting a POST request to the URL with following form fields, some of which are comparable to presigned URL query parameters.

    | Field            | Description |
    | ---------------- | ----------- |
    | x-amz-algorithm  | AWS Signature (e.g., AWS4) and signing algorithm (e.g., HMAC-SHA256) |
    | x-amz-credential | Credential of form `<access_key>/<date>/<s3_service_region>/s3/aws4_request` |
    | x-amz-date       | Date and time URL was created, of form `<YYYY><MM><DD><HH><MM><SS>Z` |
    | x-amz-signature  | Signature to authenticate request |
    | key              | Key name for uploaded file. `${filename}` means that the uploaded filename will be appended to the key |
    | policy           | Base64-encoded policy document, see below. |
    | file             | Local file to upload |

    The policy document is formed from the `Bucket`, `Key`, `Fields`, `Conditions`, and `ExpiresIn` arguments passed to `generate_presigned_post` and also includes the date and time the URL was created, the AWS signature and signing algorithm and the credential. If the `${filename}` wildcard is cited in the `Key`, then a corresponding `starts-with` condition is added. For example:

    ```json
    {
        "expiration": "2026-12-17T16:25:32Z",
        "conditions": [
            ["content-length-range", 1, 1024],
            {"acl": "bucket-owner-full-control"}, {"bucket": "mybucket"},
            ["starts-with", "$key", "uploads/"],
            {"x-amz-algorithm": "AWS4-HMAC-SHA256"},
            {"x-amz-credential": "1234567890ABCDEF1234/20261217/us-east-1/s3/aws4_request"},
            {"x-amz-date": "20261217T162517Z"}
        ]
    }
    ```

The URL and form fields can now be used programmatically, by issuing an HTTP POST request to upload files. Here, the bash script which invokes cURL, created by `create_presigned_multi_file_upload_url.py`, is used:

```bash
$ bash upload.sh data/aberdeen.csv
HTTP/1.1 204 No Content
...
$ bash upload.sh data/edinburgh.csv
HTTP/1.1 204 No Content
...
$ bash upload.sh data/glasgow.csv
HTTP/1.1 204 No Content
...
```

Any attempt to upload a file greater than 1024 bytes results in an 'HTTP/1.1 4030 Bad Request' error with response:`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Error>
<Code>EntityTooLarge</Code>
<Message></Message>
<BucketName>mybucket</BucketName>
<RequestId>tx00000f6b7e4e26b4be02d-006b240cee-1772737514-default</RequestId>
<HostId>1772737514-default-default</HostId>
</Error>
```

Any attempt to use the URL after the expiry results in an 'HTTP/1.1 403 Forbidden' error with response:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Error>
<Code>AccessDenied</Code>
<Message></Message>
<BucketName>mybucket</BucketName>
<RequestId>tx000007d65f9f06e6219e3-006b240cfd-1770845053-default</RequestId>
<HostId>1770845053-default-default</HostId>
</Error>
```
