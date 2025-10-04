<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Launch a Kubernetes Cluster

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-compute-eks1)

**Author:** Pawat Aphirujvasu  
**Email:** p.aphirugvasu@gmail.com

---

## Launch a Kubernetes Cluster

![Image](http://learn.nextwork.org/confident_brown_silly_korimako/uploads/aws-compute-eks1_e5f6g7h8)

---

## Introducing Today's Project!

In this project, I will deploy my very first kubernetes cluster using Amazon EKS. This is because EKS is AWS Service for Deploying Kubernester clusters in the cloud. I also get to learn cool tools like eksctl and cloudformation.

### What is Amazon EKS?

### One thing I didn't expect

### This project took me...

---

## What is Kubernetes?

Kubernetes is tool for automating the management of running containers application. Companies and developers use Kubernetes to deploy and manage large scale ontainerized applications.

I used eksctl to create a kubernetes cluster using command line. The create cluster command I ran defined the name of the cluster its node group's name and node size settings. I also defined the region and the instance type of EC2 instance.

I initially ran into two errors while using eksctl. The first one was because of not having installed eksctl yet.
The second one was because my EC2 instance didn't have permission to my AWS account + service yet.

![Image](http://learn.nextwork.org/confident_brown_silly_korimako/uploads/aws-compute-eks1_ff9bfc221)

---

## eksctl and CloudFormation

I provisioned my EKS cluster using the eksctl create command. The eksctl tool leveraged CloudFormation under the hood to manage the cluster's resource deployment. As a standard best practice, this process created dedicated VPC resources because deploying EKS into the default VPC typically causes networking or resource conflicts.

There was also a second CloudFormation stack for the node group.
The difference between a cluster and node group is that the cluster is the entire Kubernetes setup (including the control plane), while the node group is just a group of EC2 instances inside.

![Image](http://learn.nextwork.org/confident_brown_silly_korimako/uploads/aws-compute-eks1_w3e4r5t6)

---

## The EKS console

I had to create an IAM access entry in order to see the nodes in my new node group.
An access entry is a mapping of AWS IAM policies control system.
I set it up by using the Access Entires page with in the EKS mangement console.

It took over 30 minutes to provision my EKS cluster. Since I plan to re-create this cluster for the next steps in this series, I need to automate the process to save time and ensure consistency.

Switching to an Infrastructure as Code (IaC) solution, such as Terraform or CloudFormation templates, will significantly improve efficiency. While the 30-minute provisioning time is dictated by AWS for the control plane itself, using IaC will allow me to:

Eliminate Manual Setup: Deploy the entire cluster, VPC, and all necessary components with a single command.

Ensure Consistency: Guarantee that every cluster rebuild is identical and error-free, making it fast and easy to start the next project.

![Image](http://learn.nextwork.org/confident_brown_silly_korimako/uploads/aws-compute-eks1_e5f6g7h8)

---

## EXTRA: Deleting nodes

Did you know you can find your EKS cluster's nodes in Amazon EC2? This is because an EC2  Is the nodde in Kuernetes cluster /setup using AWS.

Desired size in a Kubenetes node group is the number of nodes I would like to maintain. Minimum and Maximum sizes are helpful for maintaining high availability (even in low taffic periods) and also preparation for traffic in general.

When I deleted my EC2 instances and then EC2 instance automatic lanuch myself again This is because my Kubernetes cluster wanted to maintain is desired size/state(3).

![Image](http://learn.nextwork.org/confident_brown_silly_korimako/uploads/aws-compute-eks1_q7r8s9t0)

---

---
