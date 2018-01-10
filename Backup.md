Being able to restore data in the case of data loss, defect hardware, etc. is essential for a service like elmah.io. We have either backup or replication in place for all data stored on elmah.io.

## Personal data

Meta data about users, organizations, logs, etc. are stored in Elasticsearch. Our Elasticsearch cluster is backed up to Azure storage. Furthermore, we replicate the backup set to a data center in another region.

## Log data

Log data is stored in both Elasticsearch and Azure Blob Storage. As log data in Elasticsearch is backed up as explained in the previous paragraph. Log data stored on blob storage is replicated to a data center in another region as well.