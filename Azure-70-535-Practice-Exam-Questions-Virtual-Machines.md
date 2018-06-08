# Question 1: 
### What is the maximum number of VMs you can have in a single Azure subscription? 

1. 10,000 
2. 100 
3. Unlimited 
4. 10 
5. 500 

### ANS: 1 

### Explanation:
Microsoft limits you to 10,000 VMs in a single subscription.

# Question 2: 
### What is the primary criteria to qualify for Microsoft's Service Level Agreement (SLA), promising 99.95% uptime, for Virtual Machines? 

1. VMs must be running the latest version of Microsoft Windows (2016) and not an older version 
2. VMs must be created using the new Resource Manager model 
3. VMs must be backed up regularly using Azure Backup Service 
4. VMs must have two or more instances in the same availability set 

### ANS: 4 

### Explanation: 
The SLA applies to VMs with two or more instances in the same availability set. 

# Question 3:
###  Acme Inc has defined a standard VM type of web servers, mid-tier servers, API servers and self-hosted SQL database servers. They want to ensure that all of their new Virtual Machines going forward follow this standard. What functionality does Azure provide to ensure that new VMs can be deployed using the exact same configuration each time?

1. Copy VHD files and rename 
2. Write custom deployment scripts using PowerShell and Azure SDK commands manually
3. VM Clone function 
4. ARM Templates 

### ANS: 4 

### Explanation: 
ARM Templates are a way to define the configuration of resources in a consistent and easy-to-use way. You can define parameters, and even embed some logic using functions to ensure your network topology is deployed consistently every time. 

# Question 4: 
### Acme Inc runs both Windows and Linux virtual machines in the Azure environment. This has all been going fairly well until this point. A co-worker recently tried to upload an existing Linux VM into Azure, and was unable to. And so they come to you for help. This particular server is running is running Ubuntu Core, which is a version of Ubuntu that is small, lightweight and doesn't come will all the baggage of the main Ubuntu distro. This will be used for development and testing of an IoT device Acme has under development. You conclude that this cannot be migrated into Azure and needs to remain in a local VM. What is likely the cause of not being able to migrate this VM to Azure? 

1. Azure does not support Ubuntu Core 
2. You would need to more the application into the latest version of Ubuntu Server, which should not be difficult 
3. It does not make sense to have an IoT device in Azure for testing purposes 
4. Azure does not support migrating of existing VMs into Azure. It's better to create a new VM. 

### ANS: 1 

### Explanation: 
Azure has a large collection of Linux distros it supports, but it does not support Ubuntu Core at the current time. Migrating the application into a full server version of Ubuntu probably reduces it's effectiveness for development and testing purposes. 

# Question 5: 
### Acme Inc takes advantages of the benefits of scale sets by developing a large number of VMs at once, and having Azure handle the load balancing and scaling of that. They want to be able to RDP into any of the nodes of the scale set, but those nodes do not have Public IP addresses and so they cannot. What is the best way to allow outside Remote Desktop Connections into the individual nodes of a scale set? 

1. Open up port 22 of the Azure network firewall to allow traffic in 
2. Assign public IPs to each node of the scale set 
3. Use a static IP address for the scale set, instead of dynamic 
4. Connect to the nodes using jump box - a single VM that does have a public IP address from which you can remote into private IP addresses 

### ANS: 4

### Explanation: 
Using a jump box allows you to remotely connect into a virtual network, without having to assign public IP addresses to each of the nodes on that network. Assigning a public IP to each node of a scale set costs money, and requires you track these non-sequential IP addresses. 

# Question 6: 
### Which of the following Virtual Machine sizes can use Premium Storage for their data disks? 

1. D series 
2. DS series 
3. H series 
4. G series
5. GS series 
6. A series 

### ANS: 2 and 5 

### Explanation: 
The DS-seriesm DSv2-seriesm Fs-seriesm and GS-series VMs support Premium Storage. 