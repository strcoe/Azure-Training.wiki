Question 1:
Your company would like to allow your employees to use their same Windows login and password on all services and devices, using single sign-on. Your network administrator uses Windows Active Directory to manage user accounts inside your network, and you'd like to use that as the master server for use accounts. You'll use Azure Active Directory for the cloud apps. What officially-supported Azure service allows you to use the same accounts from AD on AAD?

1. Clone AD server running in the cloud, in a forest configuration. 
2. Azure Active Directory Connect.
3. AAD Sync. 
4. Disync. 

ANS: 2 

Explanation: 
AD Connect is what Microsoft recommends to synchronise AD and ADD. AAD Sync and Dirsync are deprecated, and no longer officially supported.
 
Question 2: 
What types of data can be encrypted at rest using Storage Service Encryption (SEE)?

1. General purpose storage accounts and blob storage account; standard storage and premium storage; All redundancy levels; ARM accounts but not classic; All regions for blob storage; some regions for file storage.

2. Only files storage accounts; standard and premium storage; All redundancy levels; ARM accounts but not classic; All regions; 

3. Only blob storage accounts; standard and premium storage; only local and zone redundancy levels; ARM accounts but not classic; All regions;

4. Storage Service Encryption (SSE) is a separate service, and not related to storage accounts; only data stored in SSE specifically can be encrypted; existing data already stored in Azure cannot be encrypted.

5. All types of data can be encrypted at rest, regardless of type, location, or deployment model. 

ANS: 1

Explanation:
SSE works by encrypting the data when it is written to Azure Storage, and can be used for Azure Blob Storage and File Storage (Preview).

Question 3:
What features are supported by Azure Active Directory?

1. Computers and devices 
2. SAML
3. Kerberos
4. User and groups 
5. LDAP

ANS: 2 and 4

Question 4:
What does the recommendation for Endpoint Protection mean within Azure Security Center? 

1. Ensure remote desktop connection can only be accessed over a virtual private network and block access to that port over the open Internet.

2. Set the .NET Framework configuration option to prevent SQL injection in forms.

3. Install antivirus on the virtual machines.

4. Configure CORS to prevent cross-site scripting attacks.

ANS: 3 

Explanation: 
Endpoint Protection refers to anit-virus software being installed on all virtual machines. 

Question 5:
What is the Microsoft Active Directory service that allows you employees of other companies (business partners or agencies) to use their AD credentials to sign on to your application?

1. Azure AD B2C
2. Azure AD Federation Services (FS)
3. Azure AD B2B 
4. Azure AD core functionality 

ANS: 3

Explanation: 
Azure AD B2B allows you to connect your Azure AD with an external partner, allowing them to assign permissions to application you allow them to.

Question 6:
What is the basic philosophy of Role Based Access Control (RBAC)?

1. RBAC has established a resource hierarchy and uses access inheritance to make it easier to assign permissions to broad ranges of resources in a single setting. 

2. There are three basic roles - owner, contributor, and reader. And every user should be assigned one of these permissions. 

3. Administrators should be able to assign fine-grained permissions down to the individual file and blob level if they wish. 

4. Administrators need to consider each individual user's required access to each individual resource. New users are assigned permissions by copying an existing user, and modifying the permissions accordingly. 

5. Companies should focus on giving employees only the permissions they absolutely need. No more, and no less.

ANS: 5

Explanation: 
Role Based Access Control allows the assignment of permissions based on role. This allows fine-grained control over permissions by assigning user to roles, allowing hundreds or thousands of users to get only the permissions they need.

Question 7:
Acme Inc is looking to add some cool features to its public web application. One of them is integration with Facebook Connect as an authentication provider. They already use Azure Active Directory to manage the user accounts of the users of this application. What prerequisites need to be in place before they can connect Facebook as an authentication provider to AAD B2C? 

1. Must create a Facebook application and supply it the necessary parameters to communicate with ACS. 
2. Must have a Facebook account 
3. Must register with Facebook as a developer 
4. Must have established a secure VPN connection between Microsoft Azure and Facebook data centers
5. Must upload the existing user database to Facebook to establish the existing customer list

ANS: 1, 2 and 3

Explanation: 
You need to register with Facebook as a developer, create an application, and tell it how to connect with ACS. 

Question 8:
Which of the following can be used as an authentication provider for an Azure application using Azure AD B2C?

1. Google+
2. Facebook
3. Amazon
4. Linkedin 

ANS: ALL of them 

Explanation: 
Azure B2C supports all four application providers listed.