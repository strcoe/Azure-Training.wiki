Question 1: 
Which Azure Virtual Machine sizes are specifically designed for compute-intensive applications? 

1. G-series 
2. A0 - A7 series 
3. H-series 
4. D-series 
5. A8 - A11 series

ANS: 3 and 5 

Explanation:
The A8 - A11 series of Virtual Machines, as well as the H-series, are known as compute-intensive instances. The hardware that runs those sizes use high-performing Intel Xeon E5 processors, and come in 8- and 16- core configurations. They are designed to work in HPC clusters. 

Question 2: 
Acme Inc has traditionally run it's internal applications on it's own hosted servers, and have over 100 applications that they support. They're not ready to more everything to the cloud, but there is one application they are wanting to test. The problem is that the application relies on a number of WCF services that connect to their backend databases and other applications. They are not able to move the WCF services running in their hosted data center in a secure fashion, without having to modify firewall settings or set up secure VPNs? 

1. Event Hub 
2. Service Bus Relay 
3. Table Storage 
4. Notification Hub 
5. Queue Service 

ANS: 2 

Explanation: 
The Azure Service Bus Replay is designed to allow applications to communicate with WCF services across a firewall. It does this by opening an outgoing connection to Azure, which allows the Azure application to communicate back over that open channel. 

Question 3: 
Azure Machine Learning is one of the exciting newer services within Azure that allow companies to come up with algorithms based on past data to predict or forecast the future. Even with perfect data as input, which if the following applications would Machine Learning find it difficult to come up with an accurate predictive algorithm about the future?

1. Financial fraud in credit card purchases 
2. Weather forecasting 
3. Whether a consumer will enjoy a movie or not 
4. The results of an election 
5. Spam emails. 

ANS: 4 

Explanation: 
People have been predicting the weather for more than a century, and certainly computers can too. The use of machine learning within fraud detection has driven down the incidences of credit card fraud considerably. Netflix, Amazon and others have very successful algorithms that can predict if you will like something based on what you and others have likes in the past. And Google (and others) have reduced the visibility of spam considerably. But there may never be a what to predict the outcome of an election fat in advance, because of the near-infinite number of factors that are at play.

Question 4: 
You are designing a web app that creates some temporary files as part of its normal operation. You don't want these temporary files to exist forever, and so you've also written a small program to clean up these files and like this application to run every few hours to clean up the mess. What two options do you have to schedule a web job to run every few hours? 

1. Have the associated web app trigger the job to run 
2. Create a continuously running WebJob and use the Timer Sleep function for it to wake up every few hours 
3. CRON Job 
4. Use Azure Timed Functions 
5. Azure Scheduler 

ANS: 3 and 5 

Explanation: 
Azure Web Jobs are scheduled using wither CRON jobs or Azure Scheduler. The web app only runs when a user is accessing the web app, so it cannot be relied upon to trigger the job. 

Question 5: 
By default, what happens when a job fails in Azure Scheduler? 

1. The details of the job that failed are emailed to the administrators and others who have signed up to receive notifications. 
2. Azure Scheduler will immediately attempt to rerun the job
3. The details of the job that failed are written to the Windows Event Viewer, Application Log
4. There is no way to determine if a job has failed withing Azure. It's up to the application to handle its failures, and perform tasks that need to be done on failure. 
5. The URI defined in the task errorAction will be invoked. 

ANS: 5 

Explanation: 
The errorAction in the job definition will specify what to do with a failed job. 

Question 6: 
Acme Inc has a popular mobile application with over 1 million app installs across several different brands of devices. For performance reasons, you've decided to use queues to asynchronously handle requests from the mobile application client to the backed services. As users make requests in the app, the app will feed those requests into a queue, and the backend services will pull items from the request queue, perform the task, and then add the results into a response queue. The mobile apps will monitor the request queue for confirmation of successful processing of the task, and update the UI accordingly. There is no concern over the lag time between request and response, because of the nature of the application, as long as the response is within a few seconds (less than 10). One concern you have is if too many users are using the application at once, the queue can easily grow in size and the response time does become an issue as it exceeds 10 seconds. What two things can do to ensure the queue does not grow above a certain size? 

1. You can use Azure's scaling options for web apps, web jobs and Vms to monitor the backend applications to detect that their CPU usage exceeds a certain threshold, and auto-scale the backend application s based on that. 

2. You can enable diagnostics on the queue, and have it notify you by email when the queue falls below a certain performance metric. You can then manually start up extra backend application instances to reduce the size of the queue. 

3. You can enable diagnostics on the queue, and have it call a webhook when the size of the queue exceeds a certain threshold. The Webhook can be a job that starts another backend application instance to reduce the size of the queue. Similarly, diagnostics can trigger a job to reduce the number of instances when the queue size falls below a threshold. 

4. You can develop a WebJob that monitors the queue length, and programmatically starts extra backend application instances to process the items if the queue grows above a certain size. The same job can shut down those extra instances when the queue falls below a certain size. 

5. You can run your backend application on a high-performance server that can handle more requests per second than your highest estimate for peak traffic. There's no harm in having a really big server or cluster of servers standing by ti receive requests even if it's idle most of the time. 

ANS: 3 and 4

Explanation: 
It's clear that manual solutions would be ineffective here. It could take a long time for an alert to be received and acted on. Similarly, it's inefficient to provision a cluster of high-performing servers that would be idle most of the time from a cost perspective. And monitoring CPU usage of the application server may not be an accurate reflection of the amount of time users are spending waiting for responses to their in-app requests. The only options are automated monitoring of the queue length - be it using custom programmed scripts or utilising the diagnostics functions to trigger an action. 

Question 7:
Acme Pharma Inc is searching for the next big medical breakthrough. They have a plan (and budget) to develop an application that will go through the millions of protein and nucleotide sequences looking for a particular pattern. The problem is that it takes about a second to analyse each one, and so it could take years to run this analysis using a single computer. From an architectural perspective, how best can you design an application such as this? 

1.Using Virtual Machine Scale Sets, you can design applications that work across hundreds of virtual machines at the same time, coordinating their work through a central database. You'd also need to write a central traffic cop application to monitor the various applications and ensure all the work is done. 

2. When designing long-running applications, the most important thing is that they can be restarted and not lose all the work they had performed previously. 

3. Break the application into tasks that can be done in parallel, and use Azure Batch to process them across thousands of servers at a time. 

4. Create a large cluster of machines, with hundreds of cores, operating as one supercomputer in order to get through the job as fast as possible. 

5. Design an application that uses processes and threads to allow work to complete in parallel. 

ANS: 3 

Explanation: 
Running through millions of protein and nucleotide sequences looking for a pattern seems to be the ideal scenario for using Azure Batch, which is a tool for creating defining each as a task, and having thousands or tens of thousands of computing resources to perform the work. 
 
Question 8: 
What is the primary concern you should have when designing a background job that is expected to take more than 100 hours to complete? 

1. Cost
2. Scalability 
3. Resiliency 
4. Security 
5. Performance 

ANS: 3 

Explanation: 
Resiliency. Long-running applications have an increased chance of needing to be able to recover from unexpected failures without needing to start over. You should design your application, if possible, to operate in a way where it occasionally saves important state information so that it can recover where it left off. The nature of Microsoft Azure (and all cloud platforms) is that sometimes you cannot control when updates happen, or unexpected downtimes.

Question 9: 
TRUE or FALSE: you can Azure API Management as a front-end management portal for API apps, even if those API apps are hosted outside of Azure - on your own on premises or even within Amazon AWS. 

1. True
2. False

ANS: 1 

Explanation: 
True. You can use API Management to act as a portal for any HTTP endpoint you give it.