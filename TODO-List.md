## Planned:
* Add S3 remote state locking.
  - Add config/helper for creating state bucket and DynamoDB database.
* Add State-Change Logging
  - S3 bucket versioning might be enough for this
  - The idea is to have some sort of change control process with plan/apply and potentially older state versions in order to show changes that have occurred in the configs and environments over time. Combine with the idea of graphing every plan/apply/etc. This may not be in the Terrafirm project, but in another.

## Maybe:
* State encryption
  - https://github.com/hashicorp/terraform/issues/9556
* Add in better testing and validation.
  - Helper that validates every file with Terraform extension available?
* Integrate module helper(s) https://github.com/segmentio/terraform-docs and/or https://github.com/opencredo/terrahelp etc.
  - 5 second glance appear to be a much more fleshed out solutions than shitty bash functions I write