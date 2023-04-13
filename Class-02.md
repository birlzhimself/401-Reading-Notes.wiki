### Why this matters

As we study cloud computing in this module, understanding the levels of abstraction in AWS is crucial. The use of cloud computing has become increasingly popular for organizations to scale and manage their infrastructure efficiently. AWS offers a range of compute services that abstract the underlying infrastructure, making it easier for developers to focus on their applications' functionality without worrying about the infrastructure's management. This blog post provides a visual story of the different compute abstractions on AWS, enabling us to better understand how we can leverage these services to build and deploy our applications.

### Explain the levels of abstraction in AWS to someone without a technical background.

AWS is a cloud computing platform that allows businesses to use various computing resources (such as servers and databases) without having to manage the physical infrastructure themselves. AWS offers multiple levels of abstraction, which means that users can interact with the platform at different levels of complexity.

At the lowest level of abstraction, users have access to the physical hardware, such as servers and storage devices. This is the most complex level and requires the most technical expertise.

The next level of abstraction is the virtualization layer, where users have access to virtual machines that can run various operating systems and software. This layer provides more abstraction than physical hardware, making it easier to manage and scale infrastructure.

The next level up is the container layer, which provides a lightweight way to package and deploy applications. Containers allow users to isolate their applications from the underlying infrastructure and run them consistently across different environments.

Finally, at the highest level of abstraction, users have access to serverless computing. This means that users don't have to worry about provisioning or managing servers; instead, they can write and deploy code that runs on a fully managed infrastructure provided by AWS.

### What are the control plane and data plane responsible for in container abstraction?

Now, let's talk about the control plane and data plane in container abstraction. In container orchestration, the control plane is responsible for managing the overall state of the cluster, while the data plane is responsible for handling network traffic and routing requests to the appropriate containers.

### Where does AWS Lambda fall in the layers of abstraction and what makes it so special?

AWS Lambda is an example of serverless computing, which falls at the highest level of abstraction. It allows users to write and deploy code without having to worry about managing servers, operating systems, or infrastructure. With AWS Lambda, users only pay for the compute time their code actually uses, rather than having to pay for servers running 24/7.

Conclusion, Just as grapes go through a process of crushing, fermentation, and aging to become wine, AWS services go through a process of abstraction to become higher-level services. At each stage, the wine (or service) becomes more refined and complex. Similarly, at each level of abstraction in AWS, the service becomes more refined and complex, providing more specific functionality and simplifying the development process.

## Links Provided:

### Reading 
[AWS Architecture Blog - Compute Abstractions on AWS: A Visual Story](https://aws.amazon.com/blogs/architecture/compute-abstractions-on-aws-a-visual-story/)