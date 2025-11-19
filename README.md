<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# VPC Traffic Flow and Security

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-networks-security)

**Author:** Łukasz Brodziak  
**Email:** lukasz.brodziak@gmail.com

---

## VPC Traffic Flow and Security

![Image](http://learn.nextwork.org/surprised_maroon_fierce_chinese_gooseberry/uploads/aws-networks-security_92b0b0b4)

---

## Introducing Today's Project!

### What is Amazon VPC?

Amazon VPC is an isolated section of AWS cloud it is useful because it allows to deploy AWS resources in a virtual network and control the security and access to these resources. 

### How I used Amazon VPC in this project

In today's project, I used Amazon VPC to create security groups and ACLs that control access to the VPC.

### One thing I didn't expect in this project was...

One thing I didn't expect in this project was the secret mission in which I've learned about EC2 Global View that allows to view all the resources in all regions.

### This project took me...

This project took me around and hour to complete

---

## Route tables

Route tables are tables of rules, called routes, that decide where the data in your network should go.

Every subnet in your VPC needs to be linked to a route table, because the table tells your subnet's traffic where to travel to send and receive data. For example, if you have a web server (i.e. an EC2 instance) hosting a website, the EC2 instance's subnet needs a route table that knows how to direct incoming traffic to the website.

Routes tables are needed to make a subnet public because it redirects internet bound traffic to the internet gateway which is connected to the subnet.

![Image](http://learn.nextwork.org/surprised_maroon_fierce_chinese_gooseberry/uploads/aws-networks-security_0a07b191)

---

## Route destination and target

Routes are defined by their destination and target. Destination is the IP address range that traffic wants to reach. Target is the road or path that the traffic will have to take to get to its destination.

The route in my route table that directed internet-bound traffic to my internet gateway had a destination of 0.0.0.0/0 and a target of my internet gateway.

![Image](http://learn.nextwork.org/surprised_maroon_fierce_chinese_gooseberry/uploads/aws-networks-security_0a07b191)

---

## Security groups

If VPCs are cities and subnets are neighbourhoods, a security group is a security checkpoint, or security guard, at the entrance for each building (resource) in that neighbourhood (subnet).

Every resource must be associated with a security group. This means security groups don't attach to a VPC or a subnet, they attach to a specific resource within that VPC/subnet. If you don't specify a security group when you launch a resource, it will use the default security group that AWS creates whenever you set up a VPC.

Security groups are responsible for checking who comes in and out. They have strict rules about what kind of traffic can enter or leave the resource based on its IP address, protocols and port numbers.

### Inbound vs Outbound rules

Inbound rules control the data that can enter the resources in your security group, while outbound rules control that data that your resources can send out. In this scenario, setting up inbound rules is important for allowing users to access your public website. 
Examples of inbound data: Visitors and form submissions to your website.
I've created an inbound rule that allows anyone from the internet to access the resources in my VPC.

Outbound rules help manage how your server interacts with other parts of the internet. By default, my security group's outbound rule allows all connections to the internet.
Examples of outbound data: Your server requests data from another service; your app sends out an email notification.

![Image](http://learn.nextwork.org/surprised_maroon_fierce_chinese_gooseberry/uploads/aws-networks-security_92b0b0b4)

---

## Network ACLs

Network ACLs are optional firewalls that act as a security layer at the subnet level to control inbound and outbound traffic. They are stateless, meaning each inbound and outbound rule must be explicitly defined, and they process rules in numerical order, with lower numbers having higher priority. 

### Security groups vs. network ACLs

The difference between a security group and a network ACL is that 
Network ACLs are used to set broad traffic rules that apply to an entire subnet. For example, blocking incoming traffic from a particular range of IP addresses or denying all outbound traffic to certain ports.
Security groups allow for more granular control, managing access to individual resource. You can specify which ports and protocols are allowed for each connected resource.

---

## Default vs Custom Network ACLs

### Similar to security groups, network ACLs use inbound and outbound rules

By default, a network ACL's inbound and outbound rules will deny all traffic.

In contrast, a custom ACL’s inbound and outbound rules are automatically set to allow all the traffic.

![Image](http://learn.nextwork.org/surprised_maroon_fierce_chinese_gooseberry/uploads/aws-networks-security_4faeb056)

---

## Tracking VPC Resources

I created additional VPC, subnet and internet gateway. Instead of my usual region, I used eu-central-1. Teams would use multiple regions to improve latency for their end users, which means apps run faster because resources are physically closer to the users' location and protect themselves from natural disasters and other risks - if one Region experiences an outage, other Regions can maintain operations.

EC2 Global View is a feature that lets you see and manage your EC2 and VPC resources across all AWS Regions from a single dashboard. Instead of switching between Regions to track your resources, this view gives you a single view at everything you have running, which is super useful for multi-region deployments.
EC2 instances need VPCs to send and receive any data, which is why the EC2 Global View is showing us networking resources like security groups and VPCs too.

Now that I've learnt about EC2 Global View, I'd use it again to track all my reasources accross all regions to provide more cost efficiency.

![Image](http://learn.nextwork.org/surprised_maroon_fierce_chinese_gooseberry/uploads/aws-networks-security_b03ea6162)

---

---
