# Clearbid: proposed AWS architecture

Clearbid is designed on AWS so large volumes of procurement documents are read quickly, each agency's records stay isolated in its chosen region, and every flag is traceable to its source page.

## Request flow

1. Tender files
2. Amazon S3
3. Amazon Textract
4. AWS Lambda
5. SageMaker AI
6. DynamoDB
7. Reviewer check
8. Bedrock summary

## Services

### Amazon Textract

**Role:** Read scanned tender documents

Turns scanned bids, bills of quantities and award letters into text and tables, keeping page and position for every value.

### Amazon SageMaker AI

**Role:** Train and host the extraction and anomaly models

Trains field extraction, price anomaly and bidder-link models on reviewer-confirmed cases, evaluating each new version before it scores live files.

### Amazon S3

**Role:** Store documents and evidence

Holds tender files and bid submissions with encryption at rest, versioning and per-agency prefixes so evidence is never altered or mixed.

### AWS Lambda

**Role:** Run the review pipeline

Orchestrates each load: triggers text extraction, calls the models, stores flags and notifies the review queue, scaling with document volume.

### Amazon DynamoDB

**Role:** Keep extracted data, flags and decisions

Stores extracted bid records, benchmarks, flags, reviewer decisions and audit events with fast reads for the workspace.

### Amazon Bedrock

**Role:** Draft case summaries

Turns reviewed flags into plain-language case summaries and answers questions about awards, grounded in the agency's records and edited by a reviewer.

## Principles

- **Data stays with the agency**. Records remain in the AWS region agreed with each agency, isolated from every other customer.
- **Evidence is immutable**. Source documents are versioned and never edited; every flag links to the original page.
- **Scales with tender seasons**. Serverless processing handles end-of-year procurement peaks without idle infrastructure.

## Safeguards

- **Reviewers decide**. Clearbid flags risks. A human reviewer examines every flag before any action is taken.
- **Traceable evidence**. Every extracted figure and every flag links to the page and line it came from.
- **Flags are not accusations**. A high price or shared address may have an innocent explanation. Clearbid presents evidence, not verdicts.
- **Least-privilege access**. Role-based permissions, encrypted data and a full audit trail of who viewed and decided what.

## MVP scope

We start with a single agency or sector. Your team loads a year of tender files and awards; Clearbid extracts the data, benchmarks prices and maps bidder links; reviewers examine each flag and the confirmed results form the first oversight report.

- Tender, bid and award document import
- Price and quantity extraction with source links
- Price benchmarks from comparable awards
- Bidder network flags
- Reviewer queue with notes
