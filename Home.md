# AI Inference Lab

Welcome to the `ai-inference-lab`.

Before you can engineer enterprise systems, you have to understand the plumbing. This repository was our hands-on playground at West AI Labs for deploying a serverless AI inference API on Google Cloud Platform.

It's procedural, it's flat, and it's exactly what a "first iteration" looks like when you are rapidly standing up foundational cloud resources (VPC, Cloud Run, Load Balancers, Secret Manager).

If you are learning GCP and Terraform, this is where you start.

## The Breakdown

This wiki is the operational history and learning resource generated while we built the lab:

- [Architecture Overview](architecture) - How a VPC, Cloud Run service, Load Balancer, and Secret Manager fit together on the board.
- [AI Insights & Change Log](AI_INSIGHTS) - The operational history, the roadblocks we slammed into, and the lessons learned.
- [GCP Networking Reference](gcp/networking-reference) - How VPCs and subnets are actually configured under the hood.
- [Terraform Design Rationale](terraform/design-rationale) - Core concepts like state management and lifecycle rules, explained next to how we use them in this lab.
- [Troubleshooting Guide](terraform/troubleshooting) - Common Terraform/GCP errors and exactly how we resolved them.

*Note: Once you've got your head around the plumbing here, you need to learn how to scale it. Head over to the [ai-inference-enterprise](https://github.com/westailabs/ai-inference-enterprise) repository to see how we refactored this exact architecture into Object-Oriented modules.*
