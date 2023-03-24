# ***Ops 301 Reading 10***

# **What is a Virtual Private Cloud(VPC)**

1. How can one host within a VPC any services that need to be public?
    - By useing a public subnet
2. What are examples of services that would live in the publicly-accessible part of the VPC? The privately-accessible part?
    ### **Publicly-accessible services:**

    - Web servers or applications that need to be accessible from the internet
    - Load balancers that distribute traffic to backend instances or services
    - APIs or web services that are intended to be publicly consumed
    - DNS servers that need to be accessible from the internet
    - Email servers or services that receive messages from the internet
    ### **Privately-accessible services:**

    - Database servers that store sensitive information
    - Application servers or backend services that are only accessed by internal systems
    - Message brokers or queues that are used for inter-service communication
    - File servers or storage systems that contain sensitive data
    - Internal DNS servers that are used to resolve internal hostnames
3. What are the trade-offs of using a VPC vs traditional infrastructure?
    - **Scalability:** Because a VPC is hosted by a public cloud provider, customers can add more computing resources on demand.

    - **Easy hybrid cloud deployment:** It's relatively simple to connect a VPC to a public cloud or to on-premises infrastructure via the VPN. (Learn about hybrid clouds and their advantages.)

    - **Better performance:** Cloud-hosted websites and applications typically perform better than those hosted on local on-premises servers.

    - **Better security:** The public cloud providers that offer VPCs often have more resources for updating and maintaining the infrastructure, especially for small and mid-market businesses. For large enterprises or any companies that face extremely tight data security regulations, this is less of an advantage.

    ### Things I want to know more about