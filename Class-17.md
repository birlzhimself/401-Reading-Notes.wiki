## What are some of the key features of the VPC model?

![image](https://github.com/birlzhimself/401-Reading-Notes/assets/122793759/dad479a7-6717-4a30-a9e2-9a0f8da4df80)


Key features of the VPC model include:

Isolation: VPCs provide logical isolation, allowing you to create separate virtual networks within the AWS Cloud. This isolation ensures that your resources and data are segregated from other VPCs and networks.

Subnetting: VPCs support subnetting, which allows you to divide your VPC's IP address range into smaller subnets. This enables you to allocate IP addresses efficiently and organize your resources based on their specific requirements.

Security: VPCs offer built-in security features such as security groups and network access control lists (ACLs). These mechanisms allow you to control inbound and outbound traffic, apply granular security rules, and restrict access to your resources.

Connectivity: VPCs can be connected to your on-premises network or other VPCs using AWS Direct Connect, VPN connections, or transit gateways. This facilitates hybrid cloud architectures and seamless communication between different networks.

Scalability: VPCs are highly scalable, allowing you to expand and adapt your network infrastructure as your needs grow. You can add or remove subnets, modify routing tables, and scale your resources within the VPC without impacting your overall network.

## What are the three tiers that comprise the three-tier architecture model?

The three tiers that comprise the three-tier architecture model are:

Presentation Tier (or User Interface Tier): This tier is responsible for presenting the user interface and handling user interactions. It typically consists of web servers, mobile applications, or any other front-end components that interact directly with users.

Application Tier (or Business Logic Tier): The application tier contains the core business logic and processing components. It handles tasks such as data processing, business rules implementation, and communication between different systems or services. This tier often includes application servers, APIs, and backend services.

Data Tier (or Data Storage Tier): The data tier is responsible for storing and managing data. It can include databases, data warehouses, file systems, or any other storage mechanisms used by the application. The data tier ensures data persistence and provides access to the necessary data for the application tier.

## Describe the differences between a VPC and a VPN to someone you know from your previous job.

Differences between a VPC and a VPN can be described as follows:

A VPC (Virtual Private Cloud) is a virtual network infrastructure provided by AWS. It allows you to create and manage your own isolated network environment in the cloud. With a VPC, you have control over IP addressing, subnets, routing tables, and network security. It is primarily used for organizing and securing your AWS resources and services within a private network.

On the other hand, a VPN (Virtual Private Network) is a technology used to establish a secure, encrypted connection between two or more networks over the internet. A VPN creates a virtual tunnel that encapsulates network traffic, ensuring privacy and data security. It is commonly used to connect remote networks, branch offices, or individual devices to a central network, such as a company's on-premises network. A VPN provides a secure communication channel, often referred to as a VPN tunnel, between the connected networks or devices.

To summarize, while a VPC is a virtual network infrastructure within AWS that allows you to organize and secure your cloud resources, a VPN is a technology used to establish a secure connection between networks, regardless of whether they are within AWS or on-premises.


### Sources

[IBM Cloud Learn Hub - What is a Virtual Private Cloud?](https://www.ibm.com/cloud/learn/vpc)