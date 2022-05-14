# **Data Engineering Discord Export**

## ~~**One-time historical backfill**~~
Export Utility: https://github.com/Tyrrrz/DiscordChatExporter

Don't actually really need a defined one-time backfill given the below outline. When the bot gets added to a channel and tries to run its first export, the process won't find an entry in the KV datbase for any of the server's channels and will just do a full load

## Ongoing exports
* Scheduled daily(?)
* Store completion time in key-value store with key as some combination of server-channel and value as a timestamp. Read this timestamp to filter next export using timestamp as start time. If there's no match for the server-channel, don't filter (i.e. get all posts in channel)
  * DynamoDB?
    * Should be free at this scale
  * This needs to be a timestamp per channel, because channels will start/finish at different times. If we use one time per server we can miss messages.
  * Q: Should we use the export START time or END time?

### Infrastructure
Deploy via CDK

* Execute on Fargate
  * Price should be reasonable https://aws.amazon.com/fargate/pricing/
    * Do a real estimate
* Trigger via EventBridge
  * Essentially free https://aws.amazon.com/eventbridge/pricing/
* Logs to Cloudwatch
* S3 Bucket
* DynamoDB
* EC2 for Elasticsearch?
* Secrets Manager 

## Data Storage

### Export files
* First load into `s3://raw/{server_id}/{channel_id}`
* convert to JSONLines with `jq`
* Store JSONLines files compressed in S3. Partition as:
`s3://{server_id}/{channel_id}/{date}`
* Transition to cheaper storage class quickly. Unlikely to need repeat access to files
* Purge after 30(?) days?

### Search index
* Elasticsearch
* Load via Logstash?
* Need jsonLines
  * jq
* Self-hosted, saas Elasticsearch is $$$$
  * EC2? idk
  * This will probably be somewhat expensive

#### Deleting data
* What if a user opts out?
  * They need to send a DM to the bot with some form of the words "opt out" in the message
  * Then we delete all documents with their ID as the author
  * Delete process should be Fargate too
  * How do we handle deleting them from S3 files?
    * Very much possible but a bit complex

## Front End/Web UI
React. More tbd.

