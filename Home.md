Welcome to the TFPhoenix wiki!
In this wiki, I will document all the activities I will carry out to achieve the objectives proposed by the "Phoenix Application Problem" project. This is my first project based on Terraform and the first slightly more complex one based on AWS services.

Having experience with open-source projects and considering that the company has a multi-cloud orientation, starting from scratch, I have chosen to use Terraform and AWS services, which I have previously used for personal projects.

After studying the tutorial ["Terraform: Beginner to Pro"](https://courses.devopsdirective.com/terraform-beginner-to-pro/lessons/00-introduction/01-main) (https://courses.devopsdirective.com/terraform-beginner-to-pro/lessons/00-introduction/01-main), which helped me set up a functional local Terraform environment and provided me with some ideas on how to structure the project, I have analyzed the requirements.

Therefore, I conducted research on how others had approached the problem, and I came across the ["aws-phoenix-container"](https://github.com/cycloptux/aws-phoenix-container) project based on Docker and DocumentDB. Since I didn't have time to study the workings of Docker in an AWS environment, I took notes and studied how to use DocumentDB and the load balancer.

While searching for study material, I liked the infrastructure presented in the guide ["Terraform AWS Infrastructure Step-by-Step Guide"](https://awstip.com/terraform-aws-infrastructe-step-by-step-guide-1-5-overview-7c01e9fd4b14) because it was modular, clear, well-structured, and adaptable in a CI/CD context. I reproduced it, performed some tests, and used it as a foundation for my solution.

I refactored the directory tree to favor a CI/CD logic by creating the modules, dev, staging, and production folders, in order to separate the environments. I chose not to use the solution based on Terraform workspaces to avoid introducing conditional behaviors in the modules, which I am not very confident with.

[ToDo](https://github.com/jiojio74/TFPhoenix/wiki/ToDo)