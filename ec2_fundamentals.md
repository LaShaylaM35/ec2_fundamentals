Explain why Amazon EC2 stands for "Elastic Compute Cloud." What does the word elastic specifically refer to in cloud architecture? Its ability to scale compute resources up or down on demand.

Name and describe the four essential infrastructure features provided by EC2 that classify it as Infrastructure as a Service (IaaS).
It provides virtual machines, which are the EC2 instances themselves. It stores data on virtual storage units (EBS - Elastic Block Store). It distributes the load across machines ( using ELB- Elastic Load Balancer). It enables service scaling.

Detail the billing model used by EC2. What happens to your costs when you scale down or shut down instances when demand decreases? The load balancer can distribute traffic between two or more ec2 instances to use resources more efficient auto scaling allowing your infrastructure to grow or shrink automatically based on traffic optimizing costs while maintaining performance.




What is the process of bundling configuration commands into a script called? Bootstraping
Under which specific user profile are User Data scripts executed? by the root user only once during the first boot of the EC2 instance.
How many times does a User Data script run during the lifecycle of an EC2 instance? 1 time.