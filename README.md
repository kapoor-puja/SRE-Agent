# SRE-Agent
Business Requirements Document for an SRE Agent: identify about EC2 downtime and SLA by asking questions, stored in runbooks using Amazon Bedrock Knowledge Base. This is a read-only design, deployable in the owner's AWS account. Requirements stage, not a working product.
# AWS SRE Agent: Business Requirements Document

An AI assistant that lets operations teams ask questions about
their EC2 workloads, such as "when was this machine down?" or "what was its
effective SLA over the last 30 days?"

Status: requirements stage. This is a design document, not a working product.

## Design principles
- Answers based on team's own runbooks in storage via an Amazon Bedrock Knowledge Base
- Strictly read-only: it investigates and explains, humans decide and act
- Designed to run inside the owner's own AWS account
- Availability figures are computed from logs and metrics, not estimated by the LLM

## Documents
- [BRD (PDF)](AWS-SRE-Agent-BRD.pdf)

## Feedback
Open an Issue on this repository, or message me on LinkedIn.

Authors: Puja Kapoor(kapoor.puja@gmail.com)
