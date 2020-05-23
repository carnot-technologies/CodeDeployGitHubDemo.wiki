# Why AWS CICD
With many of the PAAS (platform as a service), continuous integration from github is managed by the platform.  
AWS is more of a IAAS (infrastructure as a service) and code integration to EC2 / ASG / Lambda is not managed by default.  

In a typical development phase, engineers release lot of features, bug-fixes and/or maintenance changes frequently. If we have to manually integrate the changed code on EC2 instance, we might be able to manage when there's 1-2 instances only. But, as the number of instances increase, the code integration task itself consumes lot of bandwidth, which can be otherwise used for fruitful development.

This is why AWS offers CICD which ensure continuous integration & continuous delivery (or continuous deployment).

# What is AWS CICD
To understand, what is AWS CICD, we will first look at the broad picture of AWS code pipeline.

Below picture demonstrates a typical development cycle.

![AWS Code Pipeline](https://d1.awsstatic.com/Products/product-name/diagrams/product-page-diagram_CodePipeLine.7b8dd19eb6478b7f6f747d936c2f0b0b66757bbf.png)

1. Developers change their source code and upload it to a version control software.
2. Prior to releasing these changes on the production, we typically want to ensure that the code build is stable after new changes
3. Optionally, we can create additional functional tests to ensure critical features are not mistakenly affected by a bad code
4. Many a times, it is a good practice to test out the new changes on a staging server
5. Finally, once all stability is proven & testing is done, we want these changes to be deployed to production server.

This entire process can be automated to save the headache of manual work after each change. AWS Code Pipeline is the automation-manager.