# Initial Infrastructure Setup
The following sections are for setting up the AWS services from a dry state - which we define as a state where none of these instances are created or running. They should be done in order.

1. [Creating IAM Roles](#creating-iam-roles)
    - [Instance Role](#instance-role)
    - [Service Role](#service-role)
2. [Creating EC2 Instance](#creating-ec2-instance)
3. [Creating RDS PostgreSQL Instance](#creating-rds-postgresql-instance)
4. [Creating ElasticIP Address](#creating-elasticip-address)
5. [Configuring CodeDeploy](#configuring-codedeploy)
6. [Sources](#sources)

## Creating IAM Roles
First we need to setup the IAM roles. These will allow the `RDS` and `CodeDeploy` instances to communicate with the `EC2` instance, as well as allowing the public to access the website being served from the `EC2` instance. There are two roles we need to set up - `Instance` and `Service` roles.

### Instance Role
To create the instance role follow these steps.
1. Proceed to IAM in the AWS console and click on `Roles`. Once we have entered the `Roles` page, click on `Create Role`.
2. We will create roles for an `EC2 instance`, therefore select `EC2` as our use case.
3. Add the following policy: ```AmazonEC2RoleForAWSCodeDeploy```.
4. Finally, give the `EC2 role` a name such as `AWS_EC2_ROLE` and Click on `Create Role`.

### Service Role
To create the service role follow these steps.
1. Go back to the `Roles` page, click on `Create Role`.
2. We will create roles for an `EC2 instance`, therefore select `EC2` as our use case.
3. Add the following policy: ```AWSCodeDeployRole```.
4. Give the `CodeDeploy role` a name such as `AWS_CODE_DEPLOY_ROLE` and Click on `Create Role`.
5. Now, we need to edit the trust relationship of the service role. In order to do this, we need to go to the `Roles` page and click on the service role name that we have created.
6. Go the to `Trust Relationships` tab and click on `Edit trust relationships`.
7. Edit the policy document so that it matches the following:
```
{
    “Version”: “2012–10–17”, 
    “Statement”: [
        {
            “Effect”: “Allow”,
            “Principal”: {
                “Service”: [
                    “codedeploy.amazonaws.com”
                ]
            },
            “Action”: “sts:AssumeRole”
        }
    ]
}
```
8. Once edited, click on `Update Trust Policy`. And you're done!

## Creating EC2 Instance
To create the EC2 Instance follow these steps.
1. Proceed to EC2 in the AWS console, go to `Instances` in the left sidebar and then click on `Launch Instances`.
2. Go down the list and select `Ubuntu Server 20.04 LTS (HVM), SSD Volume Type` as the AMI, with `64-bit (x86)`.
3. Choose the instance type you require (we chose t2.medium) and then click on `Next: Configure Instance Details`.
4. Under `IAM Role` click the dropdown and select the instance role you created above (which we gave the example name of `AWS_EC2_ROLE`). Then click on `Next: Add Storage`.
5. We chose the default here for storage since we didn't really need anything extra. Feel free to choose whatever size is required. Then click on `Next: Add Tags`
6. Click on `Add Tag` and create a tag with `name` for the key and `skule_vote_django_server` for the value. Then click on `Next: Configure Security Group`
7. Name the security group something intuitive like `skule_vote_django_security_group`. Add a rule for `HTTP` (Port Range 80) and add another rule for `HTTPS` (Port Range 443). 
8. Finally, click on `Review and Launch`.

## Creating RDS PostgreSQL Instance
Now we setup an RDS instance with PostgreSQL to serve as the database for the webserver. To create the PostgreSQL Instance follow these steps.
1. Proceed to `RDS` in the AWS console, and then click on `Create database`.
2. Use the `Standard create` option, and select `PostgreSQL` as the engine, with version `PostgreSQL 12.5-R1`.
3. For templates select `Production` if this is for the production database, otherwise select `Free Tier`.
4. Under `DB instance identifier`, name your database instance. Something like `skulevote_db`.
5. Leave the `Master username` as-is. Create a `Master password` and remember it. You will need it later.
6. For `DB instance class` select `Burstable classes (includes t classes)` and choose the resources required. We chose the `db.t3.small` with 2GB RAM and 2vCPUs.
7. Under `Storage` -> `Storage type` make sure that `General Purpose (SSD)` is selected.
8. Under `Availability & durability` make sure that `Do not create a standby instance` is selected.   
9. Under `Connectivity` -> `Existing VPC security groups` : select the security group created above when the `EC2` instance was created. For this example that would be `skule_vote_django_security_group`. As well expand `Additional configuration` and ensure that the port is set to `5432`.
10. For `Database Authentication` select `Password authentication`.
11. Under `Additional configuration` -> `Initial database name` enter an initial name for the default database created on the database instance. This will be what the django server will connect to. If this is not specified an error will occur since there will be no database to connect to. The name we chose was simply `skule_vote`.
12. Click on `Create database` and wait until it is created.
13. Now you have to allow connections from the `EC2 Instance`. Go to the `RDS instance` and click on the security group in the `Connectivity & Security` tab. This will take you to the configure the security group assigned to your RDS instance. If it takes you to a list, click on the security group in that list.
14. Go to the `Inbound Rules` tab and click on `Edit inbound rules`.
15. Click on `Add rule` and select the type to be `PostgreSQL`. Select the source to be the security group the contains your `RDS` and `EC2` instances, which would be the `skule_vote_django_security_group` security group.



## Creating ElasticIP Address
In order for the `vote.skule.ca` domain to work, it needs to point to an IP Address. A static IP was chosen for ease of use - otherwise every time the EC2 instance is shutdown, the IP address would change. This is done by allocating what AWS calls an ElasticIP Address and assigning it to the EC2 instance. To create the ElasticIP Address follow these steps.

1. Proceed to `EC2` in the AWS console, go to `Elastic IPs` in the left sidebar and then click on `Allocate Elastic IP address`.
2. For the `Public IPv4 address pool` select `Amazon's pool of IPv4 addresses` (should be the default)
3. Click on `Allocate` to allocate the IP address.
4. Now you should be back in the list view of all your `ElasticIP Addresses`. If not then go to `Elastic IPs` in the left sidebar. Click on the IP address you just allocated and you should see a button `Associate Elastic IP address` at the top right. Click on it.
5. For `Resource type` select `Instance`. For `Instance` select the `EC2` instance you created before from the dropdown.
6. Click `Associate`. Your `EC2` instance should now have a static ip address.


## Configuring CodeDeploy
Finally, we setup an `Application` and `Deployment` with `CodeDeploy` so that whenever there is a push to the `master` branch, it is automatically deployed to production (which is our EC2 instance).
To use the `AWS CodeDeploy` service we need to define the application and deployment group. All of these can be set up in the `AWS CodeDeploy` page.

1. Proceed to `CodeDeploy` in the AWS console, go to `Applications` in the left sidebar and click on `Create application`.
2. Select the application name (for example, `skule_vote_application`) and select `EC2/On-premises` as the compute platform.
3. Go to the application you just created and click on `Create deployment group`. Select the deployment name (for example, `skule_vote_deployment`). Select the previously created service role (which we called `AWS_CODE_DEPLOY_ROLE`). Make sure `In-place` is selected for `Deployment type`.
4. Under `Environment configuration` select `Amazon EC2 instances`. For the tag group put `name` for the key and `skule_vote_django_server` (the tag of the `EC2` instance) for the value. You should see a message under the checkbox saying `1 unique matched instance.`
5. For `Agent configuration`, we can leave it as it is (as the default settings). In the `Deployment settings`, select `CodeDeployDefault.OneAtATime`. You can enable the load balancing if it is suit your use case otherwise just unselect it.
6. Click on `Create deployment group`. In our `CodeDeploy` application, we can now see the newly created deployment group.

We will configure the required `appspec.yml` file in the `AWS Deployment` guide.



## Sources:
[1] [Amazon EC2 Deployment: Complete CI/CD Pipeline using GitHub Actions and AWS CodeDeploy](https://medium.com/thelorry-product-tech-data/amazon-ec2-deployment-complete-ci-cd-pipeline-using-github-actions-and-aws-codedeploy-8a477123ff7e)

[2] [How to Setup RDS and connect with EC2 in AWS](https://www.cloudbooklet.com/how-to-setup-rds-and-connect-with-ec2-in-aws/)