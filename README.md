# Networking
Of course! Using your detailed lab summary as a template, here's a write-up for a classic AWS networking lab.

---

### Lab Write-Up: Building a Secure VPC with Public and Private Subnets

**Lab Objective:** To create a secure network architecture in AWS by building a custom Amazon VPC (Virtual Private Cloud) with public and private subnets, demonstrating core networking concepts and security controls.

#### What I was supposed to do
1.  Create a new custom VPC with a specified IP address range.
2.  Create two subnets within the VPC: a **public subnet** (accessible from the internet) and a **private subnet** (isolated from the internet).
3.  Create and attach an **Internet Gateway** to the VPC.
4.  Configure a **public route table** with a route to the Internet Gateway and associate it with the public subnet.
5.  Launch an EC2 instance (a simulated web server) in the public subnet and verify it can be reached from the internet.
6.  Launch a second EC2 instance (a simulated database server) in the private subnet and verify it *cannot* be reached from the internet but can access the internet for updates via a **NAT Gateway**.

#### How I did it

1.  **Created the VPC Foundation:**
    *   Logged into the AWS Management Console and navigated to the **VPC service**.
    *   Created a new VPC with the CIDR block `10.0.0.0/16` and named it `Secure-Lab-VPC`.

2.  **Created Public and Private Subnets:**
    *   Within my new VPC, I created the first subnet with the CIDR `10.0.1.0/24` in **us-east-1a**. I named it `Public-Subnet`.
    *   I created a second subnet with the CIDR `10.0.2.0/24`, also in **us-east-1a**. I named it `Private-Subnet`.

3.  **Enabled Internet Access with an Internet Gateway:**
    *   In the VPC console, I created a new **Internet Gateway** (IGW) and named it `Lab-IGW`.
    *   I then **attached the IGW to my `Secure-Lab-VPC`**. This was a critical step to enable internet communication.

4.  **Configured Routing with Route Tables:**
    *   I viewed the **Main Route Table** for the VPC and saw it had only a local route (`10.0.0.0/16` -> local). I explicitly associated the `Private-Subnet` with this route table to ensure it remained private.
    *   I created a new **Custom Route Table** named `Public-Route-Table` and associated it with my VPC.
    *   I **edited the routes** of the `Public-Route-Table` and added a new route:
        *   **Destination:** `0.0.0.0/0`
        *   **Target:** `igw-...` (the Internet Gateway I created)
    *   I then **explicitly associated** the `Public-Subnet` with this custom public route table.

*(Representative Image: Editing the Public Route Table)*
![AWS Route Table showing a route to the Internet Gateway for 0.0.0.0/0](https://docs.aws.amazon.com/vpc/latest/userguide/images/custom-route-table.png)

5.  **Launched and Tested Instances:**
    *   I launched an EC2 instance into the `Public-Subnet`. I configured its **Security Group** to allow inbound **HTTP (80)** and **SSH (22)** traffic.
    *   I assigned a **Public IP** address to this instance.
    *   After launch, I used the web browser to access the instance's public IP address and successfully saw the "Apache Test Page," proving the public subnet was truly public.
    *   I then launched a second EC2 instance into the `Private-Subnet`. This instance was **not** assigned a public IP. I tried to SSH into it using its private IP from my local machine and failed, confirming it was securely isolated.

#### Key Networking Concepts Demonstrated

*   **Amazon VPC (Virtual Private Cloud):** I learned that a VPC is my own logically isolated network in AWS, where I have full control over the IP addressing and network layout.

*   **Subnets and Accessibility:** The lab made the distinction between **public and private subnets** clear. A subnet is only "public" if its route table directs internet-bound traffic (`0.0.0.0/0`) to an **Internet Gateway**.

*   **Route Tables as Traffic Directors:** I saw firsthand that route tables are the "signposts" of the VPC, determining where network traffic is directed. The public route table pointed to the IGW, while the private one did not.

*   **Security Groups as Instance Firewalls:** I applied a **Security Group** to my EC2 instances, which acted as a stateful firewall at the instance level, controlling inbound and outbound traffic.

*   **The Principle of Layered Security:** This architecture is a foundational security pattern. The web server in the public subnet can interact with users, while the critical database server in the private subnet is protected from direct internet access, significantly reducing its attack surface.

By completing this lab, I gained practical experience in building a basic yet highly secure and scalable network infrastructure on AWS, which is a core competency for the Cloud Practitioner exam.
