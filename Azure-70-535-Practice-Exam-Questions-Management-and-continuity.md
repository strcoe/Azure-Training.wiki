Question 1: 
You've created a Microsoft Operations Management Suite (OMS) Workspace inside Azure for Log Analytics, at the free tier. You give it a day to collect data, and come back to it. You log into the OMS portal, and expect to be able to get useful insights and analytics from the Windows and Linux Virtual Machines you are running inside Azure. To your surprise, you cannot see any data. The reports are empty. What is required to get log data to feed Virtual Machines into OMS?

1. Add the OMS connecting string into VM settings tab of the Azure Portal. 
2. OMS Portal can only be connected to an Azure Storage account, so you must enable logging on VMs to save to a storage account. 

3. Download the OMS Agent and install on the VMs with the correct connection string. 
4. Select VMs to add using the OMS Portal (Add Virtual Machines)

ANS: 3 

Explanation: 
Install the OMS agent on the Windows and Linux machines and it will feed data into OMS.

Question 2: 
Acme Inc runs their Azure virtual machines in an availability set. All of the web sites are running in the same availability set. They do this to increase the availability of their application should plan or unplanned outages happen. What is the maximum number of fault domains (FD) and update domains (UD) that your application can be spread across? 

1. 3 Fault Domains and 5 Update Domains 
2. 2 Fault Domains and 5 Update Domains 
3. Unlimited Fault Domains and Update Domains 
4. 2 Fault Domains and 4 Update Domains 
5. 5 Fault Domains and 2 Update Domains 

ANS: 1 

Explanation: 
Microsoft automatically assigns Virtual Machines across 3 Fault Domains (physical servers) and 5 Update Domains to minimise uptime during planned and unplanned outages. 

Question 3: 
Which Microsoft Azure service allows you to automate the replication of virtual machines data whether they are in Azure, or on premises running as Hyper-V, VMWare or as physical servers for the purpose of quickly recovering from a disaster? 

1. Azure Automation
2. Azure Blob Storage 
3. Virtual Machine Data Disks 
4. Azure Site Recovery 
5. Azure Backup

ANS: 4 

Explanation: 
Azure Site Recovery allows you to automate the replication of virtual machines data whether they are in Azure, or on premises.