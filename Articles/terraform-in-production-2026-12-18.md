# Terraform in Production: How I Build AWS Infrastructure That Doesn't Break at 3 A.M.

*By Md Mostafa Riad — Senior DevOps / Cloud Engineer, New York — December 18, 2026*

*Originally published on LinkedIn: https://www.linkedin.com/pulse/terraform-production-how-i-build-aws-infrastructure-doesnt-md-mostafa-t44hc/*

*Also published on DEV Community: https://dev.to/mustafaridny/terraform-in-production-how-i-build-aws-infrastructure-that-doesnt-break-at-3-am-2fh0*

The test of infrastructure is not how it looks in a demo. It is how it behaves at 3 a.m., when nobody is awake to fix it by hand.

I learned that building AWS infrastructure at Wells Fargo, where a small mistake in a network change can turn into a long night. Over time I settled on a simple rule: if a change cannot be reviewed, tested, and undone, it does not go to production. Terraform is how I put that rule into practice.

## Start with the network, not the servers

Every environment I build starts with the VPC. I design public and private subnets across multiple Availability Zones, route tables that are explicit about where traffic goes, and a NAT path for private workloads that need to reach out without being reachable from the internet. Security groups stay narrow and specific: only the ports and sources a service actually needs. I do not open broad ranges because it is faster in the moment. That shortcut is usually what wakes someone up later.

When the network is right, the rest of the work gets easier. Applications land in private subnets, load balancers sit in public subnets, and the boundaries are clear enough that a new engineer can read the design and understand it.

## Build modules, not copy-paste

I build Terraform in small, reusable modules: one for the VPC and networking, one for compute, one for storage, and so on. Each module has clear inputs and outputs, and no hidden surprises. When I need the same pattern in another environment, I reuse the module instead of copying a folder and editing it by hand. Copy-paste is how environments drift apart. Modules are how they stay consistent.

I keep variables explicit, use sensible defaults, and tag everything. Tags are not paperwork. They are how you find the owner, the environment, and the cost of a resource when something goes wrong.

## Treat plan as a gate, not a formality

My discipline is simple: `terraform plan`, read the plan, then `terraform apply`. I never run apply blind. If the plan shows a resource being destroyed or replaced, I stop and ask why. I keep changes small, so a plan is short enough to actually review. Big, all-at-once changes are hard to review and hard to roll back, so I break them down.

I also keep formatting and validation in the workflow, and I review changes in version control like application code. Infrastructure is code, so it gets the same review.

## Protect the state

Terraform state is the source of truth for what exists. I store it remotely, with locking, so two people cannot apply at the same time and corrupt it. I never edit state by hand unless I have a clear, documented reason, and I never keep production state on a laptop. If state is lost or corrupted, recovery becomes guesswork. Protecting state is protecting the environment.

## Think about rollback before you need it

Before I apply a risky change, I ask one question: how do I undo this? Sometimes the answer is a previous module version. Sometimes it is keeping the old resources until the new ones are proven healthy. Sometimes it is a snapshot or a backup taken before the change. The point is to decide the rollback before the change, not during an incident.

I also prefer changes that can be reversed over changes that cannot. A new security group rule can be removed. A deleted database cannot be un-deleted. That difference should shape how careful the review is.

## Make it observable

Good infrastructure tells you when it is unhappy. I build in logging, metrics, and alarms from the start, not after the first incident. If a service is failing, I want to know which part is failing, and I want the alert to reach the right person with enough context to act.

None of this is fancy. It is VPCs, subnets, security groups, route tables, modules, plans, state, and rollback plans, done carefully and consistently. That is what reliable AWS infrastructure looks like in production.

---

*I am Md Mostafa Riad, a Senior DevOps / Cloud Engineer based in New York. I build and run AWS infrastructure with Terraform, Docker, Kubernetes, and CI/CD, and I am available for Senior DevOps and Cloud roles in New York and remote across the US. You can reach me at 347-662-8820.*
