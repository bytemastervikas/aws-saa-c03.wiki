# S3 (Simple Storage Service)

## S3 - Buckets
1. S3 looks like a global service but buckets are created in a region.
2. Buckets must have a globally unique name.
3. Objects (files) have a key.
4. The key is composed of prefix + object name e.g. s3://my-bucket/my_folder/another_folder/my_file.txt
5. There is no concept of "directories" within buckets (although UI trick us to think otherwise).
6. Max object size is 5TB (5000 GB).
7. If uploading more than 5GB, must use "multi-part upload".

## S3 - Security
1. User based
* IAM Policies
2. Resource Based
* Bucket Policies
3. Example: An IAM principal can access an S3 object if 
* the user IAM permission ALLOW it OR the resource policy ALLOW it
* AND there is no explicit DENY

## S3 - Bucket Policies
1. JSON based policies
* Resources: buckets and objects
* Effect: Allow or Deny
* Action: Set of API to Allow or Deny
* Principal: The account or user to apply the policy to
`{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": "*",
            "Action": [
                "s3:GetObject",
                "s3:ListBucket"
            ],
            "Resource": [
                "arn:aws:s3:::example-bucket",
                "arn:aws:s3:::example-bucket/*"
            ]
        }
    ]
}`

2. Use S3 bucket policy to:
* Grant public access to the bucket.
* Force objects to be encrypted at upload (through conditions)
* Grant access to another account (cross account).



