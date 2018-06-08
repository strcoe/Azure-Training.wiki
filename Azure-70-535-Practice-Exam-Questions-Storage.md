Question 1: 
When considering migrating an on-premises SQL Server database to Azure SQL Database, what are the primary metrics you should use to determine the number of DTUs (Database Transaction Units) you will need? 

1. Number of schema objects (tables, procedures, users, etc)
2. Disk space GB used for data files 
3. Processor usage % 
4. Database log flushes per second 
5. Disk reads and writes per second 

ANS: 3, 4 and 5

Explanation: 
Processor - % Processor TimeLogical Disk - Disk Reads/secLogical Disk - Disk Writes/secDatabase - Log Bytes Flushed/sec

Question 2:
Acme Inc wants to increase the performance of their popular social media website. They are using a CDN to store all large static assets around the globe, but also want to be able to store application specific (but temporary) data such as localization strings, and user session data, in a reliable data store as well. They need a high-performance, low-latency data storage solution that will follow a basic key-value pattern. The application is robust enough handle cases where the data it needs does not appear in the temporary data storage (by going to the backend-database which is a bit slower). Which Azure data storage product seems like a good fit for this need?

1. Redis
2. Table Storage
3. File storage within the VM
4. DocumentDB
5. Azure Queue

ANS: 1 

Explanation: 
Redis is the preferred temporary data caching solution in Azure. There were other solutions in the past, hut Microsoft has settled on Redis going forward. Redis is based on an open-source project, and is used widely outside of Azure. The product has a lot of features and is proven technology for temporary storage (but also support persistence if needed).

Question 3: 
Acme Inc is very concerned about data security, as they should be. The CIO has specifically told you that they have a data policy that requires all data to be encrypted - in transit and at rest. What two solutions does Azure provide as part of their SQL Database service that allows you to fulfil these requirements? 

1. TLS (Transport Level Security) - provides end-to-end encryption between the database and the application calling the database - regardless of whether it exists inside or outside Azure. 

2. SQL Database uses a client-server certification model, such that the application uses the public key of the SQL Database to encrypt data before sending, and the server can use its private key to decrypt. 
 
3. Data should be encrypted in the application, so that it is transferred over the wire encrypted and stored in the database encrypted. 

4. Transparent Data Encryption (TDE) - encrypts the database, backups, and log files in a transparent way without requiring changes to the application. 

ANS: 1 and 4 

Explanation: 
TLS and TDE are the two main ways that Azure provides in-transit and at-rest encryption within the SQL Database. Azure, also provides several other methods for encrypting data in-use, and masking sensitive data so that queries only return obfuscated values. 

Question 4: 
Your Azure application writes a lot of blob files to disk. In fact, you are starting to see throttling errors because the number of files you are attempting to create exceeds the limits that Azure places on storage accounts. As a result, you're looking to refactor your application a little bit to be able to handle more blobs per second. What is the recommended solution for handling this problem?

1. Instead of saving blobs into subfolders, save all blobs into the root of the container. 
2. Create multiple storage accounts, and use manual sharding to place blobs into these accounts. 
3. Compress the files before writing, to reduce the amount of data being written to disk. 
4. Create multiple containers within the storage account, so that blobs are logically separated. 
5. Handling the throttling errors by retrying the write after a few seconds. 
6. Create multiple storage accounts, and use automated sharding to allow Azure to automatically assign blobs to these accounts. 

ANS: 2 

Explanation: 
Azure throttling IO per second limits are based on the account level, so in order to exceed them you will need to create multiple accounts. There is no automated way to shard blobs into separate accounts. That must be done by the application.

Question 5: 
True or False: Azure Table Storage is good for large amounts of unstructured object data. 

1. True
2. False

ANS: 2 

Explanation: 
False. Azure Table Storage is for storing large amounts of structured data. It uses a NoSQL datastore which is ideal for storing structured, non-relational data.

Question 5: 
Acme Inc has many large video files that they would like to store in Azure storage. Every day, they produce several terabytes of video that needs to be uploaded to the cloud for storage and archival purposes. It's been decided that these will be stored as blobs using Azure Blob storage. You need to decide the type of blob to choose when storing these files. Which type do you recommend they choose for these files, and why? 

1. Page blobs, because they are for large binary file types. For instance, Azure Virtual Machines use Page Blobs. 

2. Block blobs, because even though they support smaller maximum file size of 1 TB, you can have many blocks in a single container - up to the maximum storage limit of the account. 

3. Page blobs, because they are best for data that needs to be frequently accessed with reads and writes. Page blobs support up to 4.75 TB for a single file, which is ideal for Acme's video files. 

4. Block blobs are ideal for storing binary or text files, such as video files. A single block blob can contain up to 4.75 TB - 50,000 blocks up to 100MB per block. These are best for files that for not need to be frequently accessed or updated. 

ANS: 4 

Explanation: 
Block blobs are idea for large binary (or text) file storage that don't need to be frequently read from or accessed to. Page blobs are better for Virtual machine VHD files, but block blobs suit the needs of Acme Inc the best for this situation. Block blobs support up to 50,000 blocks of up to 100MB each, or approximately 4.75 TB.

Question 6: 
How do you give an application the correct level of access to a storage account without having to embed he security keys to the account in the application itself?

1. Use Role Based Access Control (RBAC)
2. Create a Shared Access Signature for each application that requires access at the individual container / blob level. 
3. Azure Active Directory allows settings of permissions at the file / container level. 
4. Create a Shared Access Signature for each application that requires access at the account level. 
5. Enable CORS access on the account. 

ANS: 4

Explanation: 
The Shared Access Signature (SAS) allows you specific and limited access to a storage account without having to hand over the keys to the account. You can only do this at the account level, and not limit access to individual blobs or containers. If you do need to specify access to only certain blobs or containers, you may need a separate account for those. 

Question 7: 
When using Azure Geo Redundant Storage (GRS), in how many regions around the globe does Azure store you data? 

1. 4
2. 3
3. 2
4. 1

ANS: 2

Explanation: 
LRS and ZRS storage stores 3 copies of your data in a single region, while GRS and RA-GRS stores 6 copies across two regions.

Question 8:
Acme Inc is developing a mobile application, and is expecting it to have a large installed base. They are expecting over 1 million mobile installations by the end of the first year. The application needs to store small bits of data in the cloud to store application state and ensure data persistence across re-installs, multiple devices, and multiple users using the same device. What Azure data storage solution is specifically aimed at highly available, low latency access for small bits of data? 

1. DocumentDB 
2. Azure Queue 
3. SQL Database 
4. Table Storage 
5. Page Blob

ANS: 1

Explanation: 
DocumentDB is specifically designed as a NoSQL data service that guarantees low-latency and quick response time. Perfect for storing small bits of JSON there.