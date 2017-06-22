* Integrate module helper(s) with https://github.com/segmentio/terraform-docs as at 5 second glance it appears to be a much more fleshed out solution than shitty bash functions I write.
* Add S3 remote state locking.
  - Add config/helper for creating state bucket and DynamoDB database.
  - Potentially add more remote state options.
* Add in better testing and validation.
  - Helper that validates every file with Terraform extension available?
* Add State-Change Logging
  - S3 bucket versioning might be enough for this
* Add secrets with PGP
  - Dunno how TF currently does secrets. I saw mention of PGP keys. It would be interesting to allow Terrafirm to automatically handle secret values based on environments, perhaps inside a database even (for instance TF already locks with Dynamo, so why not store secrets there too?).
* State encryption
  - https://github.com/hashicorp/terraform/issues/9556