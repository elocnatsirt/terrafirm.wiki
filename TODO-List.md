* Integrate module helper(s) with https://github.com/segmentio/terraform-docs as at 5 second glance it appears to be a much more fleshed out solution than shitty bash functions I write.
* Add S3 remote state locking.
  - Add config/helper for creating state bucket and DynamoDB database.
  - Potentially add more remote state options.
* Add in better testing and validation.
  - Helper that validates every file with Terraform extension available?
* Add State-Change Logging
  - S3 bucket versioning might be enough for this
* State encryption
  - https://github.com/hashicorp/terraform/issues/9556