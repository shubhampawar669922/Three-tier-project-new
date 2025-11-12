# Three-Tier Web Application Deployment on AWS

## Introduction

This project demonstrates the deployment of a Three-Tier Web Application Architecture on Amazon Web Services (AWS).
It showcases how to separate the Presentation (Web), Application (Logic), and Database (Data) layers using AWS services, ensuring scalability, security, and fault tolerance.

## Requirements

1. AWS Account (to use services like EC2, RDS, VPC)

2. Basic Internet Connection and a Web Browser (Chrome or Firefox)

3. SSH Key Pair to connect EC2 instances

4. Web Server – Nginx, java and mariadb105 server

5. Database – MySQL  (on RDS)

6. Code Editor – VS code or Git bash

7. Mysql connector

## Structure of three-tier project:

![t0](./images/t0.png)

## Deployment steps of three-tier project:

### step1 - Create VPC

![t1](./images/t1.png)

![t2](./images/t2.png)

Give it name,

![t3](./images/t3.png)

VPC is created,

![t4](./images/t4.png)

### step2 - Create subnets

create 1 public and 2 private subnets as shown below:

![t5](./images/t5.png)

![t6](./images/t6.png)

![t7](./images/t7.png)

![t8](./images/t8.png)

![t9](./images/t9.png)

![t10](./images/t10.png)

Our subnets are created successfully.

### step3 - Make public to public and private to private

Now, time to make public subnet to public there are few steps to make public subnet as public as below,

1. Enable auto-assign 

2. Create Internet Gateway and attach to VPC

3. Create route table 

And now to provide internet to private subnets there are few steps as below,

1. Create separate route table for private subnet

2. Create NAT Gateway 

![t11](./images/t11.png)

![t12](./images/t12.png)

![t13](./images/t13.png)

![t14](./images/t14.png)

![t15](./images/t15.png)

![t16](./images/t16.png)

![t17](./images/t17.png)

![t18](./images/t18.png)

![t19](./images/t19.png)

![t20](./images/t20.png)

![t21](./images/t21.png)

![t22](./images/t22.png)

![t23](./images/t23.png)

![t24](./images/t24.png)

![t25](./images/t25.png)

![t26](./images/t26.png)

![t27](./images/t27.png)

![t28](./images/t28.png)

![t29](./images/t29.png)

![t30](./images/t30.png)

![t31](./images/t31.png)

![t32](./images/t32.png)

![t33](./images/t33.png)

Now we have to create security groups, in which we have to allow ssh, http, mysql and 8080 as shown below,

![t34](./images/t34.png)

![t35](./images/t35.png)

![t36](./images/t36.png)

![t37](./images/t37.png)

Here, your security groups has successfully created.

Now we have to create 3 instances

proxy-server, app-server and database-server

![t38](./images/t38.png)

![t39](./images/t39.png)

![t40](./images/t40.png)

![t41](./images/t41.png)

![t42](./images/t42.png)

![t43](./images/t43.png)

![t44](./images/t44.png)

![t45](./images/t45.png)

![t46](./images/t46.png)

![t47](./images/t47.png)

![t48](./images/t48.png)

Here we have successfully created instances.

### step4 - Create RDS

![t49](./images/t49.png)

![t50](./images/t50.png)

![t51](./images/t51.png)

![t52](./images/t52.png)

Here we have successfully created RDS.

After creating rds one username and password will display we can see this username and password at once,

![t53](./images/t53.png)

Now we have to take access of proxy-server as below and install webserver like nginx.

Run this below commands 

     sudo yum update

     sudo yum install nginx -y

     sudo systemctl start nginx

     sudo systemctl enable nginx

and run another commands as below

![t54](./images/t54.png)

![t56](./images/t56.png)

![t57](./images/t57.png)

![t58](./images/t58.png)

![t59](./images/t59.png)

![t60](./images/t60.png)

![t61](./images/t61.png)

Now we have to copy your key as below,

![t62](./images/t62.png)

now take access of app-server

![t63](./images/t63.png)

Run this below commands on app-server,

    sudo yum update

    sudo yum install java -y

    java --version

![t64](./images/t64.png)

![t65](./images/t65.png)

### step5 - Tomcat 9 download

search on browser for tomcat 9 and run future commands as below:

![t66](./images/t66.png)

![t67](./images/t67.png)

![t68](./images/t68.png)

![t69](./images/t69.png)

![t70](./images/t70.png)

Now hit on browser by using proxy-server public ip interface will display but when you enter a data, data will not get saved because we don't add database to this 

![t71](./images/t71.png)

![t72](./images/t72.png)

so for fixing this above issue we need to create database for this as below,

![t73](./images/t73.png)

Now we have to create new database and table for this as below,
and install websever like mariadb105 server

Run this below commands:

sudo yum update

sudo yum install mariadb105-server -y

![t74](./images/t74.png)

![t75](./images/t75.png)

![t76](./images/t76.png)

Now we have to install mysql connector as below,

![t77](./images/t77.png)

![t78](./images/t78.png)

![t79](./images/t79.png)

### step6 - Output

Now, here is your final output of your three-tier project as below:

![t80](./images/t80.png)

## Conclusion

This project shows how to build and deploy a three-tier web application on AWS using separate layers for web, application, and database.
It helps improve security, scalability, and performance by keeping each layer independent.
Overall, it provides a clear understanding of how cloud-based architectures work in real-world applications.