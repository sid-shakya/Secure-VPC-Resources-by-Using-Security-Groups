# Secure VPC Resources by Using Security Groups

## Objective
This project shows how AWS Security Groups control which network traffic can reach a cloud server. I launched an Amazon Linux EC2 instance, opened SSH and HTTP access, and ran an Apache web server on it. I then removed the HTTP rule to confirm the page was blocked, and added the rule back to confirm it loaded again. Controlling inbound traffic at this level is a basic way to limit exposure in a cloud environment.

## Skills Learned
- Launching an EC2 instance with a chosen AMI, instance type, and key pair
- Creating a Security Group and defining inbound rules for SSH (port 22) and HTTP (port 80)
- Connecting to a Linux instance and installing a web server with the package manager
- Starting and enabling a service so it runs after reboot
- Testing a Security Group by removing a rule and confirming the traffic is blocked
- Restoring access by re-adding a rule and verifying the change

## Tools Used
- AWS Management Console
- Amazon EC2 (Elastic Compute Cloud)
- Amazon Linux 2023 (the AMI used for the instance)
- Apache HTTP Server (httpd)
- EC2 Instance Connect, used to open a terminal in the browser

## Steps

### Part A: Launching an EC2 Instance
I signed in to the AWS Management Console with my IAM user and opened EC2 from the console home page. From the EC2 page I opened Launch Instance. I named the instance it481-lab5-ec2, chose the Amazon Linux 2023 AMI, and selected the t3.micro instance type. I created a new RSA key pair named it481-lab5-key in .pem format.

![Ref 1: Console home signed in as the IAM user](images/ref1.png)
*Ref 1: Console home page signed in as the IAM user IT481-Sid, with the account panel open.*

![Ref 2: EC2 overview page](images/ref2.png)
*Ref 2: EC2 overview page with the Launch instance button.*

![Ref 3: Launch an instance page](images/ref3.png)
*Ref 3: Empty Launch an instance page before configuration.*

![Ref 4: Instance name entered](images/ref4.png)
*Ref 4: Instance name it481-lab5-ec2 entered.*

![Ref 5: Amazon Linux 2023 AMI selected](images/ref5.png)
*Ref 5: Amazon Linux 2023 selected from the Quick Start images.*

![Ref 6: Instance type t3.micro](images/ref6.png)
*Ref 6: Instance type t3.micro selected.*

![Ref 7: Create key pair dialog](images/ref7.png)
*Ref 7: Create key pair dialog with the name it481-lab5-key, RSA type, and .pem format.*

![Ref 8: Key pair selected for launch](images/ref8.png)
*Ref 8: Key pair it481-lab5-key selected, with the network settings and launch summary shown.*

### Part B: Configuring the Network and Security Group
I kept the default VPC and enabled auto-assign public IP so the instance would receive a public IPv4 address. I created a new Security Group named it481-lab5-sg with the description IT 481 Lab 5 Security Group. I added two inbound rules, one for SSH on TCP port 22 and one for HTTP on TCP port 80, both open to 0.0.0.0/0. I then launched the instance and waited for it to start.

![Ref 9: Network settings with default VPC](images/ref9.png)
*Ref 9: Network settings showing the default VPC and auto-assign public IP set to Enable.*

![Ref 10: Subnet and public IP settings](images/ref10.png)
*Ref 10: Subnet selection with auto-assign public IP enabled and a new Security Group chosen.*

![Ref 11: Security Group name and description](images/ref11.png)
*Ref 11: New Security Group named it481-lab5-sg with the description IT 481 Lab 5 Security Group.*

![Ref 12: Inbound rules for SSH and HTTP](images/ref12.png)
*Ref 12: Inbound rules for SSH on port 22 and HTTP on port 80, both with source 0.0.0.0/0.*

![Ref 13: Instance launch in progress](images/ref13.png)
*Ref 13: Launch in progress, creating the security group rules.*

![Ref 14: Launch success message](images/ref14.png)
*Ref 14: Success message confirming that the instance launch was started.*

![Ref 15: Instance listed as running](images/ref15.png)
*Ref 15: Instance it481-lab5-ec2 listed as running, with its status checks still initializing.*

![Ref 16: Status checks passed](images/ref16.png)
*Ref 16: Instance running with 3 of 3 status checks passed.*

### Part C: Connecting and Installing Apache
I selected the running instance and opened the connect page. I used EC2 Instance Connect to open a terminal in the browser. In the terminal I ran a system update, installed the Apache HTTP server (httpd), started the service, and enabled it so it would start when the instance boots. I then checked the service status and confirmed that it was active and running.

![Ref 17: Connect to Linux instance page](images/ref17.png)
*Ref 17: Connect to Linux instance page with the EC2 Instance Connect option selected.*

![Ref 18: Terminal connected to the instance](images/ref18.png)
*Ref 18: Terminal session connected to the instance as ec2-user.*

![Ref 19: System update completed](images/ref19.png)
*Ref 19: sudo yum update -y finished with nothing left to update.*

![Ref 20: Apache installation completed](images/ref20.png)
*Ref 20: Apache (httpd) and its dependencies installed, with 13 of 13 packages verified.*

![Ref 21: Apache started and enabled](images/ref21.png)
*Ref 21: Commands to start httpd and enable it at boot, with the enable symlink created.*

![Ref 22: Apache service status](images/ref22.png)
*Ref 22: Output of systemctl status httpd showing the service active and running and listening on port 80.*

### Part D: Testing HTTP Access Through the Security Group
I opened the instance details page and found its public IPv4 address. I entered that address in a browser over HTTP, and the Apache test page loaded. This showed that the HTTP rule in the Security Group allowed traffic on port 80.

![Ref 23: Instance details with public IPv4 address](images/ref23.png)
*Ref 23: Instance details page showing the public IPv4 address and the running state.*

![Ref 24: Apache page loaded](images/ref24.png)
*Ref 24: Apache test page, "It works!", loaded in the browser using the public IPv4 address.*

### Part E: Removing the HTTP Rule to Test the Security Group
I opened the Security tab of the instance, which showed the Security Group and its inbound rules for port 80 and port 22. I then opened the Security Group and selected Edit inbound rules. I deleted the HTTP rule on port 80 and kept the SSH rule so I could still connect. After I saved the change, I refreshed the browser and the page no longer loaded.

![Ref 25: Security tab of the instance](images/ref25.png)
*Ref 25: Security tab of the instance, listing inbound rules for port 80 and port 22.*

![Ref 26: Security Group with two inbound rules](images/ref26.png)
*Ref 26: Security Group page listing both the HTTP and SSH inbound rules.*

![Ref 27: HTTP rule deleted in the editor](images/ref27.png)
*Ref 27: Edit inbound rules page with the HTTP rule removed and the SSH rule still in place.*

![Ref 28: Rules saved with only SSH](images/ref28.png)
*Ref 28: Confirmation that the inbound rules were modified, leaving only the SSH rule.*

![Ref 29: Page blocked after removing the rule](images/ref29.png)
*Ref 29: Browser message showing the page could not be reached after the HTTP rule was removed.*

### Part F: Restoring HTTP Access and Verifying
I opened Edit inbound rules again and added the HTTP rule back, using TCP port 80 with source 0.0.0.0/0. After I saved the change, I refreshed the browser and the Apache test page loaded again. This confirmed that the Security Group controls whether HTTP traffic can reach the web server.

![Ref 30: HTTP rule added back in the editor](images/ref30.png)
*Ref 30: Edit inbound rules page with the HTTP rule on port 80 re-added alongside SSH.*

![Ref 31: Both rules saved](images/ref31.png)
*Ref 31: Confirmation that the rules were saved, with HTTP and SSH listed in the Security Group.*

![Ref 32: Apache page loaded again](images/ref32.png)
*Ref 32: Apache test page loading again in the browser after the HTTP rule was restored.*
