# AWS SRE Agent: Reference Architecture Whitepaper

A design for a read-only AI assistant that lets operations teams ask plain-English
questions about their AWS workloads, such as "when was this machine down?" or
"what was its availability over the last 30 days?"

Status: design document, version 0.1. It describes an idea and its reasoning.
It has not been built or tested, and no results are claimed.

## Design principles
- Answers grounded in the team's own runbooks via an Amazon Bedrock Knowledge Base
- Strictly read-only: it investigates and explains, humans decide and act
- Designed to run inside the owner's own AWS account
- Downtime and availability figures are computed by code from CloudWatch evidence, not estimated by the model

## Documents
- [Whitepaper (PDF)](AWS-SRE-Agent-Whitepaper.pdf)

## Feedback
Open an Issue on this repository, or message me on LinkedIn.

Author: Puja Kapoor
Developed with mentoring support from the AWS She Builds Mentorship Program.
