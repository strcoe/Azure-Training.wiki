Question 1: 
What does the term "scale up" refer to when dealing with scaling of web apps? 

1. Add more CPU and memory by upgrading to a higher pricing tier. 
2. Increase the number of instances of the app running? 
3. Add more CPUs to the application without changing the pricing tier. 
4. Add more memory to the application without changing the pricing tier. 
5. Increase the CPU speed. 

ANS: 1 

Explanation: 
Scaling up an application involves moving to a higher pricing tier, which can be done in the Azure portal in a few minutes. 

Question 2: 
What is the maximum number of web apps that you can be running on a single app service plan in the Standard tier? 

1. 20.
2. 10. 
3. 100.
4. 1.
5. Unlimited. 

ANS: 5

Explanation: 
The standard pricing tier allows unlimited number of apps. Limited only by the CPU, Storage and RAM. In fact, all tiers at Basic or above are unlimited. 

Question 3: 
True or False: Azure Notification Hubs are for broadcasting messages to mass audiences of users, filtered by device or profile setting, and not for sending notifications to specific individual users. (i.e. notification of financial activity on their account). 

1. False
2. True

ANS: 1

Explanation:
Notification Hubs can be used to send messages tailored to individual users or targeted to mass audience. 

Question 4: 
What levels of web app pricing tiers provide a Service Level Agreement (SLA) from Microsoft that provides a financial guarantee of 99.95% uptime? 

1. Free
2. Premium 
3. Standard 
4. Shared 
5. Basic 

ANS: 2, 3 and 5 

Explanation: 
The 99.95% SLA is available for all tiers except Free and Shared. 

Question 5: 
Acme Inc has a web app they use to host their web application. One of the problems they have been facing is, when updating the application, users notice a bit of slowness on the web app after the deployment starts, and as the app warms up. It takes a minute or two for the app to return to normal responsiveness. Another problem was that recently an important image file was missed during the deployment, and the web app has a broken image in the header until it could be repackaged and redeployed. What feature of Web Apps allows you to most easily avoid these types of problems. 

1. Deployment Slots 
2. Application Settings
3. Continuous Integration with GitHub 
4. WebJobs 
5. Monitoring and Diagnostics 

ANS: 1 

Explanation: 
Deployment Slots allow applications to warm up after deployment, before being swapped in as the main application. They also allow you to do testing and final validation which would allow you to catch obvious cosmetic problems like missing images. 

Question 6: 
What programming languages are supported by Microsoft Web Apps? 

1. ASP.NET, PHP
2. ASP.NET, Java
3. ASP.NET
4. ASP.NET, PHP, Java, Node.js

ANS: 4

Azure Web Jobs supports ASP.NET PHP, Java, Node.js