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

## S3 - Versioning
1. It is best practice to version your buckets.
2. Any file that is not versioned prior to enabling versioning will have version "null".
3. Suspending versioning does not delete the previous versions.

## S3 - Replication (CRR & SRR)
1. Must enable versioning in source and destination buckets.
2. Cross Region Replication (CRR)
* compliance, lower latency access
3. Same Region Replication (SRR)
* log aggregation, live replication between production and test accounts
4. Replication is asynchronous.
5. Buckets can be in different AWS accounts.
6. Must give proper IAM permissions to S3.
7. After you enable replication only new objects are replicated.
8. Optionally, you can replicate existing objects using S3 Batch Replication.
9. For DELETE operations:
* can replicate delete markers from source to target (optional setting).
* Deletions with version ID are not replicated (to avoid malicious deletes).
10. There is no chaining of replication.

## S3 - Storage Classes
1. Amazon S3 Standard - General Purpose
* Used for frequently accessed data.
* Low latency and high throughput.

2. Amazon S3 Standard - Infrequent Access (IA)
* low cost than S3 Standard

3. Amazon S3 One Zone - Infrequent Access
* High durability in a single AZ.
* But data lost when AZ is destroyed.

4. Amazon S3 Glacier Instant Retrieval
* Milisecond retrieval
* Minimum storage duration: 90 days

5. Amazon S3 Glacier Flexible Retrieval
* expedited 

6. Amazon S3 Glacier Deep Archive
7. Amazon S3 Intelligent Tiering

1. Can move between classes manually or using S3 Lifecycle configurations.

## S3 - Durability and Availability
1. High durability: 11 9's
2. Same for all storage classes.




