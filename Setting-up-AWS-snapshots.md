We more or less followed the AWS instructions to [automate snapshot lifecycles](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/snapshot-ami-policy.html).

# Configuration
* Policy
  * Target resource types: volume
  * Target resource tags: [name] [<hub>-Production]
  * Description: <hub>-snapshots
  * IAM: default role
  * Tags: skip
  * Policy: enable
  * Submit
* Schedule 
  * Schedule name: Nightly backups
  * Daily, every 24 hours, 8:00am (UTC)
  * Keep last 30
  * Leave all of the advanced stuff alone
  * Submit
* Tag volume
  * Instances -> select instance -> go to storage tab -> click volume ID -> select volume -> go to tags tab -> add tag (volume-name:<hub>-Production)
  * On volumes list, click the lil icon in the name column and give it a name (<hub>-Production)

# Create a snapshot
  * Choose the volume by name, give it a name, create snapshot