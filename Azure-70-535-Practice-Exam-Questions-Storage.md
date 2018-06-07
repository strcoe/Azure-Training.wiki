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