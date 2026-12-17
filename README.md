# Smart Factory Fault Detection and Predictive Maintenance Agent using AI Agents and RAG

## 1. Project Overview

The **Smart Factory Fault Detection and Predictive Maintenance Agent** is an AI-powered industrial monitoring system designed to identify abnormal machine conditions, analyze potential faults, retrieve historical maintenance information, and recommend preventive maintenance actions.

The system uses AI agents, Retrieval-Augmented Generation (RAG), and a critic-based review mechanism to improve the reliability of maintenance recommendations.
It receives machine sensor readings through an n8n webhook, validates the data, analyzes abnormal conditions, retrieves relevant maintenance history, and generates a maintenance report.
A critic agent evaluates the generated report. If the report is rejected, the system retries the analysis up to three attempts. If all attempts fail, human intervention is requested.

## 2. Problem Statement
In manufacturing industries, unexpected machine failures can cause:

- Production downtime.
- Increased maintenance expenses.
- Equipment damage.
- Reduced productivity.
- Workplace safety risks.

Traditional maintenance approaches may depend on periodic inspections or manual monitoring. These methods can sometimes fail to identify developing faults early.
This project addresses the problem by introducing an AI-powered system that analyzes sensor readings and historical maintenance records to support faster and more informed maintenance decisions.

## 3. Project Objectives
- Monitor machine temperature and vibration readings.
- Validate incoming sensor data.
- Detect abnormal machine conditions.
- Retrieve relevant historical maintenance records using RAG.
- Generate AI-based fault analysis and maintenance recommendations.
- Review AI-generated reports using a critic agent.
- Implement a maximum three-attempt retry mechanism.
- Request human intervention when repeated analysis is rejected.
- Maintain safer and more reliable maintenance decision support.

## 4. System Architecture

```text
Machine Sensor Data
        |
        v
     Webhook
        |
        v
   Guardrail
        |
        v
   Data Validation
        |
        v
  Initialize Retry
        |
        v
  Maintenance Agent
        |
        +------> Maintenance History
        |          (RAG)
        |             |
        |             v
        |      Simple Vector Store
        |
        v
  Fault Analysis Report
        |
        v
    Critic Agent
        |
        v
  Critic Decision
        |
     +--+--+
     |     |
   ACCEPT REJECT
     |     |
     v     v
  Final   Retry Limit
  Result     |
          +--+--+
          |     |
       Retry 3rd
          |  Rejection
          v     |
     Increment  v
       Attempt  Human
          |   Intervention
          v
   Maintenance Agent
```

## 5. Technologies Used

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and agent orchestration |
| Google Gemini | AI-powered fault analysis and report evaluation |
| Simple Vector Store | Stores and retrieves maintenance history |
| Google Gemini Embeddings | Converts maintenance documents into embeddings |
| RAG | Retrieves relevant historical maintenance information |
| Python | Sends machine sensor data |
| Google Colab | Testing and webhook integration |
| Webhook | Receives machine sensor alerts |

## 6. Workflow Explanation

### Step 1: Sensor Data Collection

Machine sensor readings are sent to the n8n workflow through a POST webhook.

Example:

```json
{
  "machine_id": "MACHINE_101",
  "temperature": 95,
  "vibration": 8.5,
  "timestamp": "2026-12-15T09:30:00Z"
}
```

### Step 2: Guardrail Validation

The Guardrail node validates the incoming data.

It checks:
- Machine ID format.
- Temperature validity.
- Vibration validity.
- Missing or invalid sensor values.

It also identifies abnormal readings based on configured thresholds.

### Step 3: Maintenance History Retrieval

Historical maintenance information is stored in a Simple Vector Store.
The RAG mechanism retrieves relevant records based on the current machine alert.
Example historical record:

> Machine MACHINE_101 previously experienced excessive vibration due to a worn-out bearing. The maintenance team replaced the bearing, and vibration returned to normal.

### Step 4: Maintenance Agent

The Maintenance Agent analyzes:
- Current temperature.
- Current vibration.
- Abnormal sensor conditions.
- Historical maintenance information.

It generates a report containing:
- Detected problem.
- Possible cause.
- Historical evidence.
- Recommended maintenance.
- Risk level.
- Human approval requirement.

### Step 5: Critic Agent

The Critic Agent reviews the maintenance report for:
- Correct interpretation of sensor readings.
- Logical reasoning.
- Relevance of historical evidence.
- Safety considerations.
- Quality of maintenance recommendations.

It returns either:
- ACCEPT
- REJECT

### Step 6: Retry Mechanism

If the Critic Agent rejects the report, the workflow checks the attempt counter.
- Attempt 1: Retry if rejected.
- Attempt 2: Retry if rejected.
- Attempt 3: Stop automatic retries.

If all three attempts are rejected, the workflow requests human intervention.

### Step 7: Final Result

If the critic accepts the report, the workflow generates an approved result.
If the report is rejected three times, the workflow produces a human intervention status.

**Important:** AI approval only means the report passed the critic review. Physical machine shutdowns, repairs, and other industrial actions require authorized human approval and appropriate industrial safety interlocks.

## 7. Example Test Cases

| Test Case | Input / Condition | Expected Result |
|---|---|---|
| Valid sensor data | Temperature: 95°C, Vibration: 8.5 mm/s | Valid alert and fault analysis |
| Invalid machine ID | Incorrect machine ID | Guardrail rejection |
| Missing sensor value | Missing temperature | Guardrail rejection |
| Increasing temperature | Temperature above configured threshold | Abnormal condition detected |
| Historical fault | Previous bearing failure | Relevant history retrieved |
| Critic rejection | Report fails review | Retry analysis |
| Three consecutive rejections | All three attempts rejected | Human intervention required |

## 8. Sample Output

**Input:**

```json
{
  "machine_id": "MACHINE_101",
  "temperature": 95,
  "vibration": 8.5
}
```

**Final Result:**

```json
{
  "machine_id": "MACHINE_101",
  "temperature": 95,
  "vibration": 8.5,
  "attempt": 1,
  "status": "APPROVED",
  "decision": "Decision: ACCEPT"
}
```

This example represents a report accepted by the Critic Agent, not authorization to physically shut down the machine.

## 9. Future Enhancements
- Integrate real-time IoT sensor streams.
- Add dashboards for machine health monitoring.
- Implement machine learning models for failure prediction.
- Support multiple machines and factory locations.
- Integrate email or SMS alerts for maintenance teams.
- Store maintenance history in a persistent vector database.
- Add maintenance scheduling and spare-parts availability tracking.
- Integrate authorized human approval workflows.

## 10. Safety Considerations

This project is designed as a maintenance decision-support system.
- Sensor thresholds must be configured using actual equipment specifications.
- AI-generated fault diagnoses must be verified.
- AI agents must not independently execute physical machine shutdowns or repairs.
- Human approval and industrial safety systems must control critical operations.
- The Simple Vector Store used in this prototype is in-memory and is not a production-grade persistent storage solution.

## 11. Project Status

**Prototype – Workflow implementation and initial testing completed.**

The system demonstrates webhook-based sensor ingestion, data validation, RAG-based maintenance history retrieval, AI agent analysis, critic evaluation, and a retry mechanism.
The complete retry and human intervention paths require separate end-to-end testing before production use.

## 12. Author
**Developed as an AI and Automation Project**

**Domain:** Artificial Intelligence | Industrial Automation | Predictive Maintenance | Agentic AI | RAG
