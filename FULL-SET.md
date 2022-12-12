Here's everything:

![image](https://user-images.githubusercontent.com/65420134/206569853-7857ae59-25f4-4872-8efb-e42c7ac4f14c.png)

START WITH NETWORKING:

- Create new VPC
- Name is FINALVPC
- Create subnets, one public (10.10.10.0/24) and one private (10.10.15.0/24). Select their availability zones too (us-east-1a)
- Create internet gateway: FINALIGW
- Click on the IGW and attach to VPC: FINALVPC
- Go to route tables: Create route table FINALPUBLICROUTETABLE, FINALPRIVATESUBNET, choose VPC
- Select FINALPUBLICROUTETABLE and go to subnet associations. Edit them and choose the correct subnet to link with. Same with Private.
- Edit the routes on the public subnet and allow internet traffic by adding destination 0.0.0.0/0 and target IGW
- Go to NAT gateways, make new, FINALNAT, link to public subnet. 
- Edit private routing table to send all (0.0.0.0/0) to the NAT Gateway. 

EC2:

- Create new, EC2-WEB-FINAL, VPC = FINALVPC, Subnet = FINALPUBLICSUBNET, key pair = FINALKEY
   - set up php and httpd: sudo yum install httpd, systemctl enable httpd, systemctl start httpd, same w php
- Create new, FINAL-PRIVATE-EC2, VPC = FINALVPC, Subnet = FINALPRIVATESUBNET, Key pair = FINALKEY
- Create new, FINAL-JUMP-EC2, VPC = FINALVPC, Subnet = FINALPUBLICSUBNET, Key pair = FINALKEY
