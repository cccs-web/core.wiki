## About S3

## Working with S3

### Root user


### User accounts

[Granting Applications that Run on Amazon EC2 Instances Access to AWS Resources](http://docs.aws.amazon.com/IAM/latest/UserGuide/role-usecase-ec2app.html)

[Administering Access Keys for IAM Users](http://docs.aws.amazon.com/IAM/latest/UserGuide/ManagingCredentials.html#Using_CreateAccessKey)

[And I created users via the Identity and Access Management console:](https://console.aws.amazon.com/iam/#home)


### Gaining terminal access
s3cmd

### Copying without redundancy

* [man page](http://s3tools.org/usage)
* [quick examples for file syncing](http://s3tools.org/s3cmd-sync)

## Mounting S3 to your file system

http://cloud-engineering.forthscale.com/2011/04/mounting-s3-as-file-system-on-linux.html

`s3cmd sync -r --skip-existing . s3://foldername/`