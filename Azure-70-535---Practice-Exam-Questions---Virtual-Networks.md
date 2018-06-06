Question 1: 
Which Azure load-balancing solution can direct traffic to any internal or external endpoint, and is not restricted to Azure hosted application? 
1. Application Gateway
2. Virtual Machine Scale Sets 
3. Azure Traffic Manager 
4. Azure Load Balancer 

ANS: 1 and 3.

Explanation: 
Azure Application Gateway can send HTTP and HTTP traffic to any IP address - internal or external. Azure Load Balancer directs traffic only on Azure Virtual Networks. Traffic Manager supports any IP endpoint.

Question 2: 
How many free static IP addresses are Azure customers entitled per account to in the ARM model?
1. 20 
2. 0
3. No limit
4. 100
5. 1
6. 5

ANS: 1

Explanation: 
Azure customer are limited to 20 static IP addresses per account by default. This limit can be increased on request. 

Question 3: 
Your company has an application that runs in the cloud that occasionally needs access to a WCF web service running on a server on your on-premises network. You decide to use a hybrid connection using BizTalk Services to enable the cloud application to get access to the WCF service. What is the main benefit to using a hybrid connection compared with exposing your WCF service to the open internet? 

1. Is more secure since connectivity is not open to whole world. 
2. Requires few code changes, reducing development efforts. 
3. Does not require changes to corporate firewall settings which are sometimes difficult to make changes to.
4. Reduces the number of open connections to your network since all requests can share a connection. 

ANS: 1, 3, and 4. 

Explanation: 
Hybrid Connections only require outbound internet access from the WCF application, and not open inbound access. It is a more secure way of connecting to an op-premises service, and reduces the number of open connections. Neither approach requires coding changes. 

Question 4: 
Your IT department has done some analysis of your company's use of its existing hosted datacenter, and has come back with an objection over moving these applications to Azure. They say that traffic between your company headquarters and the datacenter spikes to around 1 Gbps during peak periods, and they are concerned with that speed of traffic over the public Internet to Azure. In addition, they are concerned with private company details travelling over the public Internet, even if it's encrypted. What Azure networking solution would satisfy the requirements of higher-speed traffic and increased privacy of that traffic? 

1. Azure Site-to-Site VPN (S2S)
2. Always use an HTTPS connection 
3. Azure ExpressRoute 
4. Azure Gateway 

ANS: 3 

Explanation: 
Azure Express Route is a private high-speed connection between a company, a network provider, and Microsoft Azure. There are many options for speed, at different price points. 

Question 5: 
Your company has decided to extend it's on-premises network by utilizing some of Azure's cloud storage options. There will be significant cost-savings from being able to use storage on demand and not have to build out additional servers and drives as needs grow. Your concerns is performance. You believe that traffic from your network to Azure will be very slow and not be able to support the Terabytes per day that need to be stored. Which network solution offers the fastest connection to Azure datacenter? 

1. Point-to-Site VPN (P2S)
2. Site-to-Site (S2S)
3. ExpressRoute 

ANS: 3

Explanation: 
ExpressRoute offers up to 10 Gbps bandwidth connection into it's datacenter. Other options travel over the open Iternet at regular speeds.  

Question 6: 
Are resources in a Network Security Group limited geographically? 

1. Yes, only resources in the same region can be added to an NSG. 
2. No, any resource can be added to any NSG. 
3. Yes, only resources in the same country / geo can be added to an NSG. 

ANS: 3

Explanation: 
NSGs can only be applied to resources within the region it's created. 

Question 7: 
Which Azure technology is responsible for translating a website or service name (domain name or fully-qualified name) to its IP address?

1. Azure Delegate Service 
2. Azure Active Directory
3. Domain Name Service
4. Azure Service Fabric 
5. Azure Automation Service

ANS: 3

Explanation: 
A Domain Name Service (DNS) is responsible for translating a domain name to an IP address.

Question 8: 
Which Azure technology provides layer-7 load balancing capabilities for applications, and can only handle HTTP/HTTPS requests and not all TCP requests? 

1. Azure Traffic Manager 
2. All of the above 
3. Application Gateway 
4. Azure Load Balancer 

ANS: 3 

Explanation: 
Azure Application Gateway is a layer-7 load balancer, which is the application level. Azure Load Balancer is layer-4, transport level. Traffic Manager works at the DNS level.

Question 9: 
Which of the following are recommended options for connecting an Azure network to an on-premises network? 

1. WAN
2. Point-to-Site VPN (P2S)
3. Extended LAN 
4. ExpressRoute 
5. Site-to-Site VPN (S2S)

ANS: 4 and 5 

Explanation: 
Point-to-site is only recommended for a development scenario. Site-to-site and ExpressRoute are both production options for connecting to Azure from on premises. WANs are more traditional network technology.