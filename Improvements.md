Possible improvements:

* Parameterize the instance type.
* Parameterize the DocumentDB instance class.
* Modify autoscaling to scale up when a single instance receives more than 100 connections per minute, allowing it to scale beyond the two instances.
* Use Amazon SNS to send notifications.
* Generate a pre-configured EC2 instance image and launch it instead of regenerating it on the fly to speed up the upscaling process.
* Use a specific tool for managing CI/CD automation.
* Implemenet route53 integration
* Make the Terraform user permissions more restrictive.
