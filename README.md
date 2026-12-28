# Voice AI Agent

A multi-agent AI system for home-appliance repair appointment management using **LangGraph, LangChain, RAG, PostgreSQL, and MongoDB**.

The system simulates a customer-service calling workflow that can confirm, cancel, or reschedule appointments, collect repair details, answer FAQ questions, schedule technicians, prevent double booking, and escalate unclear or safety-sensitive cases to a human.

## Project Context

This project was developed as part of an AI/ML internship assignment and demonstrates a production-style customer service workflow using multi-agent orchestration, retrieval-augmented generation, structured databases, and human handoff.

---

## Features

- Appointment confirmation
- Appointment cancellation
- Appointment rescheduling
- Customer detail extraction
- Appliance and problem detection
- Preferred time-slot extraction
- Basic language detection
- FAQ and price-list RAG
- Human handoff for unknown information
- Emergency/safety escalation
- Technician assignment
- Appointment availability checking
- Double-booking prevention
- Waiting-list handling
- PostgreSQL operational database
- MongoDB conversation storage
- LangSmith tracing
- LangGraph conditional routing

---

## System Architecture

```text
                         CUSTOMER
                            |
                            v
                    +---------------+
                    | Calling Agent |
                    +---------------+
                            |
              +-------------+-------------+
              |                           |
          Confirm /                     Cancel
          Reschedule                      |
              |                           v
              v                    Decision Agent
       +--------------+                   |
       | Detail Agent |                   |
       +--------------+                   |
              |                           |
              v                           |
         +----------+                     |
         | RAG Agent|                     |
         +----------+                     |
              |                           |
              +-------------+-------------+
                            |
                            v
                    +---------------+
                    | Decision Agent|
                    +---------------+
                       /           \
                      /             \
               Schedule          Human Handoff
                  |                    |
                  v                    v
           +-------------+      +-------------+
           | PostgreSQL  |      |   MongoDB   |
           +-------------+      +-------------+
                  |
                  v
           Final Schedule
```

---

## Multi-Agent Design

### 1. Calling Agent

The Calling Agent handles the initial customer response.

Supported actions:

| Input | Action |
|---|---|
| `1` | Confirm appointment |
| `2` | Cancel appointment |
| `3` | Reschedule appointment |
| Wrong key | Record invalid response |
| No answer | End/record call |

---

### 2. Detail Agent

The Detail Agent extracts useful information from the customer's response.

It identifies:

- Appliance
- Problem description
- Address landmark
- Preferred time slot
- Language

Example:

```text
Customer:
"My washing machine is not working.
I live near Thane station.
Morning would be better."

Extracted:

Appliance: Washing Machine
Problem: Appliance not working
Landmark: Thane station
Time Slot: 09:00-11:00
Language: English
```

---

### 3. RAG Agent

The RAG Agent retrieves information from a small FAQ and price-list knowledge base.

It can answer questions related to:

- Technician visit charges
- Rescheduling
- Appointment preparation
- Technician visit requirements
- Appointment time periods

Example:

```text
Customer:
"What is the technician visit charge?"

Response:
"The standard technician visit charge is ₹199..."
```

### RAG Fallback

The system does not invent information when the required information is unavailable.

Example:

```text
Customer:
"How much will the repair cost?"

Result:
Human Handoff = True

Reason:
Specific repair cost is not available in the knowledge base.
```

---

## 4. Decision Agent

The Decision Agent determines the operational outcome after processing the customer request.

Possible decisions include:

```text
schedule
fill_from_waiting_list
human_handoff
```

The agent checks:

- Customer intent
- Safety conditions
- Preferred time slot
- Technician availability
- Existing bookings
- Whether human intervention is required

---

## Human Handoff

Cases are escalated to a human when automatic processing is unsafe or unreliable.

Examples:

### Safety Emergency

```text
"My refrigerator has a burning smell."

Decision:
human_handoff

Reason:
Potential safety hazard reported.
```

### Unknown Information

```text
"How much will the repair cost?"

Decision:
human_handoff

Reason:
Specific repair cost is not available in the knowledge base.
```

### Unclear Request

```text
"Come sometime after lunch, maybe."

Decision:
human_handoff

Reason:
Customer did not provide a clear preferred time slot.
```

### Full Appointment Slot

If the requested technician/date/time combination is already booked, the system does not create a duplicate booking and escalates the case for further handling.

---

## Database Design

### PostgreSQL

PostgreSQL is used for structured operational data.

Tables include:

- `customers`
- `technicians`
- `visits`
- `waiting_list`
- `call_responses`
- `final_schedule`

Example relationship:

```text
Customer
   |
   +---- Visit
           |
           +---- Technician
           |
           +---- Final Schedule
```

PostgreSQL is used because appointment and technician information is structured and requires reliable relationships and constraints.

A unique constraint on technician, date, and time slot helps prevent double booking.

---

## MongoDB

MongoDB is used for conversation and agent-execution records.

Stored information includes:

- Customer ID
- Customer name
- Visit ID
- Customer response
- Call response
- Conversation transcript
- Extracted details
- Agent decision
- Human-handoff information
- Timestamp

MongoDB is suitable for this information because conversation documents can contain flexible and varying structures.

---

## Technology Stack

### Programming

- Python

### AI / Agent Frameworks

- LangGraph
- LangChain
- Retrieval-Augmented Generation (RAG)
- BM25 Retriever

### Databases

- PostgreSQL
- MongoDB

### Monitoring

- LangSmith

### Development Environment

- Google Colab
- GitHub

---

## Test Cases

The system was tested against the required customer scenarios:

| # | Scenario | Expected Result |
|---|---|---|
| 1 | Customer presses wrong key | Invalid/no-action handling |
| 2 | Customer does not answer | Call ends safely |
| 3 | Customer confirms but will not be home | Human/rescheduling handling |
| 4 | Customer gives unclear time | Human handoff |
| 5 | Requested slot is already full | No double booking / escalation |
| 6 | Customer reports burning smell | Emergency human handoff |
| 7 | Customer asks unknown repair cost | RAG fallback / human handoff |
| 8 | Customer requests no further calls | Do-not-call handling |

---

## Example Successful Flow

```text
Customer confirms appointment
          ↓
Calling Agent
          ↓
Detail Agent
          ↓
Extract appliance + problem + time
          ↓
Decision Agent
          ↓
Check technician availability
          ↓
Assign technician
          ↓
Save appointment in PostgreSQL
          ↓
Save conversation in MongoDB
```

Example result:

```text
Call: confirmed
Decision: schedule
Technician: T001
Human Handoff: False
```

---

## Example Cancellation Flow

```text
Customer presses 2
       ↓
Calling Agent
       ↓
Cancelled
       ↓
Decision Agent
       ↓
Fill slot from waiting list
```

Example result:

```text
Call: cancelled
Decision: fill_from_waiting_list
```

---

## Example Emergency Flow

```text
Customer reports burning smell
             ↓
Detail Agent
             ↓
Safety issue detected
             ↓
Decision Agent
             ↓
Human Handoff
```

Example result:

```text
Decision: human_handoff
Handoff: True
Reason: Potential safety hazard reported.
```

---

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/Sunder1010/voice-ai-agent.git
cd voice-ai-agent
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Open the notebook

Open:

```text
shramii_voice_ai.ipynb
```

The notebook can be executed using Google Colab or Jupyter Notebook.

### 4. Configure database credentials

Database connection strings should be provided securely using environment variables or `getpass()`.

Example:

```python
from getpass import getpass
import os

POSTGRES_URL = getpass("Enter PostgreSQL connection string: ")
os.environ["POSTGRES_URL"] = POSTGRES_URL
```

Similarly, MongoDB credentials should be entered at runtime.

**Never commit database passwords, API keys, connection strings, or other secrets to GitHub.**

---

## Project Structure

```text
voice-ai-agent/
│
├── README.md
├── shramii_voice_ai.ipynb
├── requirements.txt
├── test_cases.json
├── training_examples.jsonl
├── flow_diagram.png
└── integration_design.png
```

---

## Demo

The project demo demonstrates:

1. Successful appointment confirmation
2. Technician assignment
3. Appointment cancellation
4. Waiting-list handling
5. Emergency escalation
6. RAG FAQ response
7. Unknown-information fallback
8. PostgreSQL schedule records
9. MongoDB conversation records
10. LangSmith execution traces

A short demo video is included as part of the project submission.

---

## Monitoring and Tracing

LangSmith is used to trace the agent workflow and observe execution paths.

The traces help identify:

- Agent execution
- Conditional routing
- Successful scheduling
- RAG retrieval
- Human-handoff cases
- Errors and failures

---

## Future Improvements

Possible future improvements include:

- Real telephony integration
- Speech-to-text
- Text-to-speech
- WhatsApp integration
- Real-time technician location
- Automated SMS/WhatsApp notifications
- More advanced LLM-based structured extraction
- Production authentication
- Real-time calendar integration
- Automated waiting-list allocation

---

## Security

This project uses demonstration data.

Sensitive credentials are not stored in the repository.

Production deployment should additionally use:

- Environment variables
- Secret management
- Database access controls
- Authentication
- HTTPS
- Restricted network access
- Proper logging and monitoring

---

## Project Status

**Status: Working Prototype / Internship Assignment**

The core multi-agent workflow, RAG fallback, database persistence, scheduling logic, safety escalation, and test scenarios have been implemented.

---

## Author

**Sunder Vaidya**

GitHub: `https://github.com/Sunder1010`

LinkedIn: `https://www.linkedin.com/in/sunder-vaidya-9b9756208`
