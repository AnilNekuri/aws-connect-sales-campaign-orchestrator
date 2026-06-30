# AWS Connect Automated Sales Outreach POC

## Overview

This project is a proof-of-concept for an automated outbound sales outreach platform built with Amazon Connect, AWS Lambda, DynamoDB, and EventBridge. The goal is to demonstrate how a sales team can automatically place follow-up calls to qualified leads, play a personalized message, capture customer input, and record the outcome for reporting and traceability.

This POC directly supports a senior AWS Connect engineering role by showing:

- Amazon Connect outbound calling
- Lambda-based business logic
- Contact flow orchestration
- DynamoDB persistence
- IaC with Terraform
- Structured logging, metrics, and operational quality

---

## POC Title

Automated Sales Outreach Calling Platform using Amazon Connect, Lambda, DynamoDB, and EventBridge

---

## Business Scenario

A sales team stores or uploads leads into a system. The platform automatically places outbound calls to qualified leads, plays a personalized message, captures keypad input, and records the customer response.

Example call:

> "Hi John, this is an automated follow-up from ABC Health Plans. Press 1 if you are interested in speaking to an advisor. Press 2 if you are not interested."

### Customer Input Handling

- Press 1: Create callback task / mark as interested
- Press 2: Mark as not interested
- No input: Mark as no response
- Failed call: Mark retry eligible

Amazon Connect supports outbound calling through contact flows and the StartOutboundVoiceContact API, which makes this a strong fit for the POC.

---

## Recommended Architecture

```text
Lead Source
  -> DynamoDB: SalesLeads
  -> EventBridge Scheduler / Manual API Trigger
  -> Lambda: Campaign Orchestrator
  -> Amazon Connect StartOutboundVoiceContact API
  -> Amazon Connect Contact Flow
       -> Lambda: Lead Lookup / Personalization
       -> Play Prompt / Capture Customer Input
       -> Lambda: Save Call Outcome
  -> DynamoDB: CallResults
  -> CloudWatch Logs / Metrics
```

### Optional Advanced Layer

```text
Amazon Connect Contact Records
  -> Kinesis Data Stream / Firehose
  -> S3
  -> Athena / Dashboard
```

---

## POC Scope

The solution should stay focused and impressive while remaining manageable.

### Phase 1 - Core AWS Connect Outbound Call

Create an Amazon Connect instance and enable outbound calling.

Main goal:

```text
Lambda starts outbound call -> Amazon Connect flow runs -> result is saved
```

### Phase 2 - Contact Flow

Create a contact flow that:

1. Starts the outbound call
2. Invokes Lambda to retrieve lead details
3. Plays a personalized prompt
4. Captures customer keypad input
5. Routes based on the input
6. Invokes Lambda to persist the outcome
7. Disconnects the call

### Phase 3 - Lambda Business Logic

Create three Lambda functions:

- campaign-orchestrator-lambda
  - Reads eligible leads and starts outbound calls
- lead-lookup-lambda
  - Returns lead name, product, and campaign message
- call-result-lambda
  - Stores customer input and call outcomes

### Phase 4 - DynamoDB Tables

#### SalesLeads

```json
{
  "leadId": "LEAD-1001",
  "phoneNumber": "+1XXXXXXXXXX",
  "customerName": "John",
  "campaignName": "Medicare Outreach",
  "status": "READY_TO_CALL",
  "attemptCount": 0,
  "lastAttemptAt": null
}
```

#### CallResults

```json
{
  "contactId": "connect-contact-id",
  "leadId": "LEAD-1001",
  "customerInput": "1",
  "outcome": "INTERESTED",
  "calledAt": "2026-06-28T10:00:00Z"
}
```

### Phase 5 - Observability and Quality

Add operational quality measures such as:

- Structured CloudWatch logs
- CloudWatch metrics
- Lambda error handling
- Retry rules
- Input validation
- IAM least privilege
- Unit tests
- Terraform infrastructure definitions
- README and design documentation

---

## Suggested Repository Structure

```text
aws-connect-sales-outreach-poc/
├── README.md
├── docs/
│   ├── architecture.md
│   ├── contact-flow-design.md
│   ├── api-design.md
│   └── operational-runbook.md
├── terraform/
│   ├── main.tf
│   ├── variables.tf
│   ├── dynamodb.tf
│   ├── lambda.tf
│   ├── iam.tf
│   └── outputs.tf
├── src/
│   ├── campaign_orchestrator/
│   │   ├── app.py
│   │   └── requirements.txt
│   ├── lead_lookup/
│   │   ├── app.py
│   │   └── requirements.txt
│   └── call_result/
│       ├── app.py
│       └── requirements.txt
├── tests/
│   ├── test_campaign_orchestrator.py
│   ├── test_lead_lookup.py
│   └── test_call_result.py
└── sample-data/
    └── leads.json
```

---

## Example Lambda Pattern

### Campaign Orchestrator

```python
import os
import boto3
import logging
from datetime import datetime, timezone

logger = logging.getLogger()
logger.setLevel(logging.INFO)

connect = boto3.client("connect")
dynamodb = boto3.resource("dynamodb")

LEADS_TABLE = os.environ["LEADS_TABLE"]
CONNECT_INSTANCE_ID = os.environ["CONNECT_INSTANCE_ID"]
CONTACT_FLOW_ID = os.environ["CONTACT_FLOW_ID"]
SOURCE_PHONE_NUMBER = os.environ["SOURCE_PHONE_NUMBER"]

table = dynamodb.Table(LEADS_TABLE)


def lambda_handler(event, context):
    response = table.scan(
        FilterExpression="#status = :status",
        ExpressionAttributeNames={"#status": "status"},
        ExpressionAttributeValues={":status": "READY_TO_CALL"},
        Limit=5,
    )

    results = []
    for lead in response.get("Items", []):
        lead_id = lead["leadId"]
        phone_number = lead["phoneNumber"]
        try:
            connect_response = connect.start_outbound_voice_contact(
                DestinationPhoneNumber=phone_number,
                ContactFlowId=CONTACT_FLOW_ID,
                InstanceId=CONNECT_INSTANCE_ID,
                SourcePhoneNumber=SOURCE_PHONE_NUMBER,
                Attributes={
                    "leadId": lead_id,
                    "customerName": lead.get("customerName", "Customer"),
                    "campaignName": lead.get("campaignName", "Sales Outreach"),
                },
            )
            contact_id = connect_response["ContactId"]
            table.update_item(
                Key={"leadId": lead_id},
                UpdateExpression="""
                    SET #status = :status,
                        lastAttemptAt = :lastAttemptAt,
                        lastContactId = :contactId,
                        attemptCount = attemptCount + :inc
                """,
                ExpressionAttributeNames={"#status": "status"},
                ExpressionAttributeValues={
                    ":status": "CALL_STARTED",
                    ":lastAttemptAt": datetime.now(timezone.utc).isoformat(),
                    ":contactId": contact_id,
                    ":inc": 1,
                },
            )
            logger.info({
                "message": "Outbound call started",
                "leadId": lead_id,
                "contactId": contact_id,
            })
            results.append({
                "leadId": lead_id,
                "contactId": contact_id,
                "status": "STARTED",
            })
        except Exception as ex:
            logger.exception({
                "message": "Failed to start outbound call",
                "leadId": lead_id,
            })
            results.append({
                "leadId": lead_id,
                "status": "FAILED",
                "error": str(ex),
            })

    return {
        "processed": len(results),
        "results": results,
    }
```

---

## Contact Flow Design Summary

The contact flow should:

1. Start the outbound call
2. Invoke Lambda to retrieve lead details
3. Play a personalized message
4. Capture DTMF input from the customer
5. Route based on input
   - Press 1: interested
   - Press 2: not interested
   - No input: no response
6. Invoke Lambda to save the outcome
7. Disconnect the call

### Contact Attributes

| Attribute | Description |
| --- | --- |
| leadId | Unique lead identifier |
| customerName | Customer first name |
| campaignName | Campaign name |
| outcome | Final call result |

---

## Advanced Version Ideas

### Option A - Outbound Campaign Style

Use Amazon Connect outbound campaigns for higher-volume calling in a future phase. For the first POC, StartOutboundVoiceContact is a simpler and more controlled approach.

### Option B - Analytics

Stream contact records to Kinesis and persist them in S3 for Athena reporting and dashboards.

### Option C - Human Handoff

If a customer presses 1, route to a queue, create a callback task, or send a notification to a sales team.

---

## What Not to Overbuild

Keep the first version focused on:

- AWS Connect
- Lambda
- Contact flows
- Outbound calls
- DynamoDB
- CloudWatch
- Terraform
- Code quality

Avoid starting with Lex, Bedrock, or overly complex AI voice assistants for this POC.

---

## Demo Narrative for Interviews

> I built a POC that automates outbound sales outreach using Amazon Connect. A Lambda function reads qualified leads from DynamoDB and starts outbound calls through Amazon Connect. The contact flow invokes Lambda for personalization, captures customer keypad responses, and writes the results back to DynamoDB. I also added structured logging, retry handling, IAM least privilege, and Terraform-based infrastructure.

---

## Final POC Summary

Built an AWS Connect automated outbound sales outreach POC using Amazon Connect contact flows, AWS Lambda, DynamoDB, and EventBridge. The solution initiates outbound calls, personalizes call prompts through Lambda, captures customer keypad responses, stores call outcomes, and provides operational logs and metrics through CloudWatch. The design emphasizes Terraform, IAM least privilege, structured logging, retry handling, and modular Lambda services.
