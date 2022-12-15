Here's everything:

![image](https://user-images.githubusercontent.com/65420134/206569853-7857ae59-25f4-4872-8efb-e42c7ac4f14c.png)

START WITH NETWORKING:

- Create new VPC
- Name is FINALVPC

![vpc](https://user-images.githubusercontent.com/65420134/206970632-f226ba29-1baf-4177-9b05-76b56714f8b9.PNG)

- Create subnets, one public (10.10.10.0/24) and one private (10.10.15.0/24). Select their availability zones too (us-east-1a)

![subnets](https://user-images.githubusercontent.com/65420134/206970684-20404dfb-34b1-461b-815f-ce5760a375d2.PNG)

- Create internet gateway: FINALIGW
- Click on the IGW and attach to VPC: FINALVPC

![finaligw](https://user-images.githubusercontent.com/65420134/206970430-02c3dbc8-68cf-42f0-9c80-cb6b01c557cd.PNG)

- Go to route tables: Create route table FINALPUBLICROUTETABLE, FINALPRIVATESUBNET, choose VPC
- Select FINALPUBLICROUTETABLE and go to subnet associations. Edit them and choose the correct subnet to link with. Same with Private.

![finalpublicroutes](https://user-images.githubusercontent.com/65420134/206970541-803bc7c6-b725-4fee-b540-a04674e7fd73.PNG)
![finalprivateroutes](https://user-images.githubusercontent.com/65420134/206970504-b2157bb7-0f8e-44f9-8a65-60c574db75bd.PNG)

- Edit the routes on the public subnet and allow internet traffic by adding destination 0.0.0.0/0 and target IGW
- Go to NAT gateways, make new, FINALNAT, link to public subnet. 

![finalnat](https://user-images.githubusercontent.com/65420134/206970475-adb4ba84-f07e-46b9-9b2e-bb87ac4405f0.PNG)

- Edit private routing table to send all (0.0.0.0/0) to the NAT Gateway. 

![finalprivateroutes](https://user-images.githubusercontent.com/65420134/206970504-b2157bb7-0f8e-44f9-8a65-60c574db75bd.PNG)


EC2:

![INSTANCES](https://user-images.githubusercontent.com/65420134/206970600-4c2a83fc-be4b-4dd0-a275-99a42a693d48.PNG)


- Create new, EC2-WEB-FINAL, VPC = FINALVPC, Subnet = FINALPUBLICSUBNET, key pair = FINALKEY
   - set up php and httpd: sudo yum install httpd, systemctl enable httpd, systemctl start httpd, same w php
- Create new, FINAL-PRIVATE-EC2, VPC = FINALVPC, Subnet = FINALPRIVATESUBNET, Key pair = FINALKEY
- Create new, FINAL-JUMP-EC2, VPC = FINALVPC, Subnet = FINALPUBLICSUBNET, Key pair = FINALKEY

- Make sure that everything can connect, need to scp key files to jump box:
   - scp -i FINALKEY.pem FINALKEY.pem ec2-user@IP: 
- SSH from jump to private subnet should look like this:

![connectionssh](https://user-images.githubusercontent.com/65420134/206971085-0e438ff2-f254-4dd9-b020-ad373c9491c8.PNG)


CHECK RULES:

- SSH from web server to database server should fail: 

![failedssh](https://user-images.githubusercontent.com/65420134/206971563-dbce17ad-8305-4da3-ba57-39584ba215ec.PNG)

- SSH from jumpbox to database should work: 

![connectionssh](https://user-images.githubusercontent.com/65420134/206971741-0186f5fa-daa9-43c4-af11-fabca1fdfab0.PNG)

SECURITY GROUPS:

WEB:

![websec](https://user-images.githubusercontent.com/65420134/206971973-fa1fe6c6-0612-4a6b-ad83-f488974f40a2.PNG)

- took out 22, needed it for testing and config while taking SCs

JUMPBOX:

![jumpsec](https://user-images.githubusercontent.com/65420134/206972368-4c4c5b6b-89eb-4b46-9eec-a3c6b4adfb9e.PNG)

PRIVATE:

![dbrukes](https://user-images.githubusercontent.com/65420134/206994338-6d98802c-617f-4c8f-a03b-d482af648cc3.PNG)


Wordpress:

INSTALL:

on web server:
- wget https://wordpress.org/latest.tar.gz
- tar -xzf latest.tar.gz
- cp wordpress/wp-config-sample.php wordpress/wp-config.php
- sudo cp wordpress/wp-config-sample.php wordpress/wp-config.php
- cp -r wordpress/* /var/www/html/
- sudo vim /etc/httpd/conf/httpd.conf
- AllowOveride All in /var/www/html
- sudo chown -R apache /var/www
- sudo chgrp -R apache /var/www
- sudo chmod 2775 /var/www 
- find /var/www -type d -exec sudo chmod 2775 {} \;
- restart httpd

on db server:
 - sudo systemctl start mariadb
 - mysql -u root -p
 - CREATE USER 'wordpress-user'@'10.10.10.105' IDENTIFIED BY 'password';
 - CREATE DATABASE `wordpress-db`;
 - GRANT ALL PRIVILEGES ON `wordpress-db`.* TO "wordpress-user"@"10.10.10.105";
 - FLUSH PRIVILEGES;
 - exit


![wp](https://user-images.githubusercontent.com/65420134/206994390-a00d89f7-3b0d-4bb0-a96d-f3c74576c80f.PNG)

![newconfig](https://user-images.githubusercontent.com/65420134/207693064-63ddcd33-2685-424a-af3e-e2f30c91fbea.PNG)

![wp](https://user-images.githubusercontent.com/65420134/207695045-29eed319-702e-4dfe-ab17-1ba462d4b172.PNG)


APP LINK: http://54.225.69.54

Monitoring:

FOR WEB SERVER AND DB:

Under actions, enable detailed monitoring. 

Under CloudWatch:

- Go to metrics
- under metrics find EC2
- Under EC2 search CPUUtilization in the search bar in the metrics tab.
- Check the three instances made 
- Profit:

![cpu](https://user-images.githubusercontent.com/65420134/207933333-6439a5b2-7115-4f66-b0b1-d17cde62470a.PNG)

Alarms:

- Go to cloudtrail - alarms - all alarms
- create new alarm
- find a good metric to add an alarm for! I did one on netpackets in for my web server to prevent DOS, CPUUtil for my jump box to prevent unauthorized access, and Network out for my web server to monitor data exfiltration:


![alarm1](https://user-images.githubusercontent.com/65420134/207937264-7c435d7a-edf0-449b-9e26-1076b72d4aac.PNG)


![alarm2](https://user-images.githubusercontent.com/65420134/207937271-b2add768-3ab3-4be6-b42b-3795793be68f.PNG)


![alarm3](https://user-images.githubusercontent.com/65420134/207937276-a7636779-c003-4f98-aa00-85e1c7250d16.PNG)

Cloudtrail:

Create new trail, management and insight events.

Wait fifteen for logs to come in:

Go to your trail and find the logs under the correct availability zone and date in its s3 bucket. Open them in your browser and you will see logs like so:

![acl1](https://user-images.githubusercontent.com/65420134/207948402-9361ac54-0998-482d-8b8e-12ac4bf37e22.PNG)

![acl2](https://user-images.githubusercontent.com/65420134/207948424-a1c45db7-afda-42f7-a889-c2fd29cd9cfe.PNG)

![acl3](https://user-images.githubusercontent.com/65420134/207948439-59cdbae7-3f44-479d-8c88-b413d9415f4e.PNG)


All three of these are logs pertaining to the access of an s3 bucket, most likely due to the creation of the cloud trail and me messing around in the console with the buckets. 

Overall the interfaces for aws make the process of deployment and monitoring streamlined, you just need to understand what is going on. 



