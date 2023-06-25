# ToDo:
1. Analyze requirement (done)
2. Find out if there are similar projects and what approach they have used. (see tutorial: [zlaval tutorial](https://awstip.com/terraform-aws-infrastructe-step-by-step-guide-1-5-overview-7c01e9fd4b14))
3. Make a list of questions to ask about the unclear specifications. (done)
4. Setup AWS. (done)
5. Make an "Hello world" with Terraform. (done)
6. Decide if Terraform is the ideal tool considering the available time. (no time stay with terraform)
7. Decide on the type of infrastructure, document the choice, and create a graphical representation. (stay with the tutorial document later)
8. Decide whether to use the "workspace" approach or the folder approach in Terraform for testing, staging, production. (folder approch)
9. Consider security issue (sended mail asking)
10. Decide whether to use prebuilt images or create instances on-the-fly by downloading the code. Document the choise. (no time to study how to prebuild image)
12. Create a first functional test. Document how to run it. (ongoing)
  * Set enviroment variables in module, instance, cloud_config.yaml (done)
  * test installing npm in instance manually (done)
  * automate installing npm/nodejs (done)
  * clean and comment code (done)
  * first commit (done)
  * create documentDB cluster (done)
  * test installing app manually (done)
  * automate installing app (done)
  * test recover from crash (linux service solution?)
  * automate recover from crash
  * implement logrotate
13. Create automation for recover from crash. Test inside the instance or use external tools? Document it
14. Choose how to perform backups and implement it. Document it (use documentDB builtin function)
15. Implements a CI/CD pipeline. Github actions? Other? Document it
16. Studing how to manage scaling and implemt it. Document it
17. Studing how to save log
17. Test entire project starting from scratch following the documentation
18. Write project presentation.