# Terraform Remote State and Locking, Done Right

Every Terraform horror story I have ever heard starts the same way: the state file was on someone's laptop. A local `terraform.tfstate` works fine when you are the only engineer and the only machine. The moment a second person runs `apply` — or your laptop dies, or two pipelines run at once — that little JSON file becomes the most dangerous file in your company. The fix is not complicated, but it has to be done right: **remote state in S3, locking with DynamoDB, and a few habits that keep the whole thing safe.**

Here is the setup I use on AWS, and why each piece matters.

## Step 1: Move the state to S3 — and treat it like a database

Terraform state is not a byproduct; it is the map between your code and the real infrastructure. Lose it, corrupt it, or let two people write it at the same time, and Terraform no longer knows what it owns.

The S3 bucket that holds state deserves production-grade care:

- **Versioning ON.** Every state write becomes a new version. A bad apply is no longer a disaster — you roll back to the previous version.
- **Encryption ON** (SSE-S3 or KMS). State files contain resource attributes, sometimes sensitive ones. Treat the bucket like it holds secrets, because it might.
- **Block all public access.** Non-negotiable.
- **A dedicated bucket for state only.** Don't mix it with application artifacts or build outputs.

One bucket can serve many projects — just give each stack its own state key (`network/terraform.tfstate`, `eks/terraform.tfstate`, `app/terraform.tfstate`). Small, separate states are a feature, not overhead: they limit the blast radius of any single apply.

## Step 2: Turn on locking with DynamoDB

Remote state alone doesn't stop two applies from colliding — it just moves the collision to the cloud. **State locking** is what makes concurrent runs safe: before Terraform writes anything, it takes a lock, and any second run waits or fails fast instead of corrupting the state.

The classic AWS pattern is one small DynamoDB table (on-demand billing is fine — it costs almost nothing) with a single partition key, `LockID`. Terraform's S3 backend uses it automatically once you name the table:

```hcl
terraform {
  backend "s3" {
    bucket         = "mycompany-terraform-state"
    key            = "eks/terraform.tfstate"
    region         = "us-east-1"
    dynamodb_table = "terraform-state-lock"
    encrypt        = true
  }
}
```

(A note for teams on the newest Terraform versions: the S3 backend also offers native locking via an S3 lock file — `use_lockfile = true` — which removes the DynamoDB dependency entirely. It works well; just pick one mechanism per state and be consistent across the team.)

And if a run ever dies mid-apply and leaves a stale lock behind? Don't make a habit of it, but `terraform force-unlock` exists for exactly that — after you have confirmed, out loud, with the team, that no apply is actually running. Force-unlocking a live apply is how state gets corrupted with extra steps.

## Step 3: The bootstrap problem — solve it once, on purpose

There's a chicken-and-egg here: you need the S3 bucket and DynamoDB table to exist *before* Terraform can use them as a backend. Two clean ways to handle it:

1. **A tiny bootstrap stack** — a separate, throwaway Terraform config (or even a short CLI script) that creates just the bucket and table, run once per account.
2. **Local state first, then migrate** — start with local state, add the backend block, and let `terraform init` offer to copy the state up to S3. It asks politely; say yes.

Either way, the bootstrap resources themselves are the one thing you create carefully by hand and then leave alone.

## Step 4: Access control is part of the design

State access *is* infrastructure access. Anyone who can write the state can, in effect, rewrite your infrastructure's memory. So:

- Scope bucket and table permissions with IAM to the CI/CD role and the engineers who genuinely run applies — nobody else.
- Let pipelines assume a dedicated Terraform role per environment, instead of long-lived keys.
- Turn on CloudTrail and bucket access logging. When state changes, you want to know who, when, and from where.

## Step 5: Habits that keep it boring

The backend is the foundation; the habits are what keep it boring month after month:

- **One state per environment per stack.** Dev, staging, and prod never share a state file.
- **Never edit state by hand.** If you must touch it, use `terraform state mv` / `state rm` — never a text editor.
- **Pin your provider and Terraform versions**, so a teammate's newer CLI doesn't rewrite state in a format your pipeline can't read.
- **Back up by design** — S3 versioning plus cross-region replication for the accounts that matter most.

## Why this pattern works

- **Safe collaboration** — locking means two engineers (or an engineer and a pipeline) can't apply over each other.
- **Recoverable** — versioned state turns "someone ran the wrong apply" into a rollback, not an incident.
- **Auditable** — every change to the map of your infrastructure is logged.
- **Repeatable** — the same backend block works for every stack, every account, every environment.

Terraform state is the memory of your infrastructure. Keep it in one safe place, lock the door when someone's writing, and never keep the only copy on a laptop. That's the whole discipline — and it's the difference between infrastructure as code and infrastructure as luck.

---

*I'm a Senior DevOps / Cloud Engineer (AWS) based in New York, currently open to new opportunities for January 2027 — DevOps, Cloud Infrastructure, SRE, and Platform roles. Recruiters can reach me here on LinkedIn or at 347-662-8820.*
