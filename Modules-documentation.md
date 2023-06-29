# "network" module
The "network" module builds the VPC, public subnets, private subnets, and the load balancer. It requires the following variables:

* Namespace and project_name, which are used to give a meaningful name to the load balancer and its corresponding security group.

It returns the following variables:
* vpc: The created VPC to be used in other modules.
* subnet: The public and private subnets.
* alb: Contains the references to the load balancer and its corresponding security group.

# "database"module
The "database" module creates a documentDB cluster (compatible with MongoDB) with a single node and associates it with two private subnets and a security group for communication with the instances. It requires the following variables to be passed:
* Namespace and project_name to provide unique names for the security group, associated subnet group, cluster, and its instance.
* vpc: The VPC in which to create the security groups and the cluster.
* app_security_group: The security group of the instances from which the cluster will receive requests.
* subnet: The private subnets to associate with the cluster.

It returns the variable db_config, which will be used by the app on the instances and contains the following parameters:
* user: Username for authenticating with the database.
* password: Randomly generated password for authentication with the database.
* hostname: Cluster address.
* port: Port number to connect to.

# "instance" module
The "instance" module define the template that the load balancer will use to create the first instance and the second instance if the number of requests exceeds 100 per minute. It uses an Amazon Linux 2 AMI, which is customized using cloud-init and its corresponding cloud_config.yaml template. It defines the target group and the listener that forwards requests on port 80 to port 8080 of the instances. It creates the security group for the instances, allowing incoming traffic on port 8080 only from the load balancer and SSH access from any source for potential instance access needs. It also sets up the SSH key. The module defines a profile, a role, and a policy for the CloudWatch agent installed on the instance to forward logs to the CloudWatch service. It defines an autoscaling group, its scaling policies, and the associated alarm. Finally, it defines an alarm if an instance exceeds 80% CPU usage.

The cloud_config.yaml template customizes the AMI by installing git, CloudWatch agent, and collectd packages. It sets environment variables, creates a script for application startup, creates the service that launches the application and restarts it if it fails. It configures CloudWatch to collect logs with a retention period of seven days. 
Only during the first boot, it activates and launches the CloudWatch agent, installs npm, downloads and installs the application, downloads the certificate for communication with the database, and activates and starts the service that launches the application.

The module requires the following variables to be passed:

* Namespace, projectname, subnet, and vpc for the same purposes as other modules.
* ssh_key: The SSH key for accessing the instances.
* alb: Contains the load balancer's security group and its references.
* db_config: The database parameters to be passed to the app.
* app_url: The GitHub URL from which to download the app.

It returns the variable security_group associated with the instance group, so that it can be consumed by the database module to permit communication.