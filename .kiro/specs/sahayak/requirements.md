# Sahayak — Welfare Eligibility & Assisted Application Engine
## Requirements Document

---

## 1. Product Overview

Rural citizens in India face significant barriers accessing government welfare schemes: lack of awareness about available programs, difficulty understanding eligibility criteria, complex application procedures, and limited digital literacy. Many eligible citizens miss benefits due to information asymmetry and procedural complexity.

Sahayak addresses this by providing a conversational interface that helps citizens discover relevant welfare schemes and guides them through the application process. The system extracts citizen information through natural conversation, evaluates eligibility using deterministic policy rules, and generates step-by-step application guidance. The AI component handles conversation and data extraction only—eligibility decisions are made by transparent, auditable rule engines based on official scheme criteria.

---

## 2. Objectives & Non-Objectives

### Objectives
- Enable low-literacy users to discover welfare schemes through conversational input
- Extract structured citizen profile data from unstructured conversation
- Evaluate scheme eligibility using deterministic, explainable policy rules
- Generate actionable application task plans with required documents and steps
- Calculate potential benefit amounts and opportunity costs
- Support multilingual interaction (Hindi, English, regional languages)
- Provide offline-capable operation for low-connectivity environments
- Explain eligibility decisions in simple language

### Non-Objectives
- NOT an AI-based eligibility decision system (rules are deterministic)
- NOT a scheme application submission portal (guides users, doesn't submit)
- NOT a government identity verification system (uses self-reported data)
- NOT a benefits disbursement platform
- NOT a comprehensive database of all schemes (MVP focuses on major central schemes)
- NOT a replacement for official government portals (complementary tool)

---

## 3. User Personas

### Primary Persona: Rural Citizen (Beneficiary)
- **Profile**: Agricultural laborer, small farmer, or daily wage worker
- **Age**: 25-60 years
- **Literacy**: Limited (can speak but may not read/write fluently)
- **Language**: Primarily Hindi or regional language, limited English
- **Digital Skills**: Basic smartphone usage, unfamiliar with forms
- **Connectivity**: Intermittent 2G/3G, limited data
- **Needs**: Discover schemes, understand eligibility, get application guidance
- **Constraints**: Cannot navigate complex forms, needs voice/conversational interface

### Secondary Persona: Kiosk Operator / CSC Agent
- **Profile**: Common Service Center operator in village
- **Age**: 20-40 years
- **Literacy**: Functional literacy, comfortable with basic computers
- **Language**: Bilingual (Hindi/regional + English)
- **Digital Skills**: Moderate, can use web applications
- **Connectivity**: Relatively stable but not high-speed
- **Needs**: Efficiently help multiple citizens, track applications
- **Constraints**: Serves many users daily, needs quick workflow

### Tertiary Persona: NGO Field Worker
- **Profile**: Social worker conducting awareness campaigns
- **Age**: 25-45 years
- **Literacy**: Educated, multilingual
- **Digital Skills**: Good, uses mobile apps regularly
- **Connectivity**: Mobile data, sometimes offline in remote areas
- **Needs**: Bulk eligibility screening, community-level insights
- **Constraints**: Works in field conditions, needs offline capability

### Administrative Persona: Government Officer / Scheme Administrator
- **Profile**: District-level welfare officer
- **Age**: 30-55 years
- **Literacy**: Highly educated
- **Digital Skills**: Proficient with government systems
- **Connectivity**: Office-based, stable internet
- **Needs**: Manage scheme rules, monitor usage, generate reports
- **Constraints**: Must ensure accuracy, compliance with official criteria

---

## 4. Core Use Cases

### Use Case 1: Discover Eligible Schemes
**Actor**: Rural Citizen (via Kiosk Operator)

**Preconditions**: User has basic demographic information

**Flow**:
1. User initiates conversation: "I am a farmer with 2 acres of land"
2. System asks clarifying questions: "What is your age?", "Do you have a BPL card?"
3. User responds conversationally: "I am 45 years old, yes I have BPL card"
4. System extracts structured profile: `{age: 45, occupation: "farmer", landholding: 2, bpl_card: true}`
5. Policy engine evaluates all schemes against profile
6. System presents eligible schemes: "You are eligible for PM-KISAN, PMFBY, PMAY-G"
7. User selects scheme for details
8. System explains scheme benefits, eligibility criteria met, and application process

**Postconditions**: User knows which schemes they qualify for

**Success Metrics**: 
- Profile extraction accuracy >90%
- Eligibility determination matches official criteria 100%
- User can explain why they are eligible

---

### Use Case 2: Calculate Benefit Loss (Opportunity Cost)
**Actor**: Rural Citizen

**Preconditions**: User is eligible for multiple schemes

**Flow**:
1. User asks: "If I apply for PM-KISAN, can I still get other schemes?"
2. System identifies mutual exclusions in policy rules
3. System calculates annual benefit for each scheme
4. System presents comparison: "PM-KISAN: ₹6,000/year, NREGA: ₹50,000/year potential"
5. System explains: "You can apply for both, they are not mutually exclusive"
6. User makes informed decision

**Postconditions**: User understands benefit amounts and trade-offs

**Success Metrics**:
- Accurate benefit calculation based on user profile
- Clear presentation of mutual exclusions
- User can articulate their choice rationale

---

### Use Case 3: Generate Application Task Table
**Actor**: Kiosk Operator assisting Citizen

**Preconditions**: User has selected a scheme to apply for

**Flow**:
1. User selects "PM-KISAN" scheme
2. System generates task table:
   ```
   Task | Document Required | Where to Get | Status
   1. Aadhaar verification | Aadhaar card | Already have | Pending
   2. Land records | 7/12 extract | Taluka office | Pending
   3. Bank account linking | Passbook copy | Bank | Pending
   4. Application form | PM-KISAN form | Online/CSC | Pending
   ```
3. Operator reviews with citizen
4. System provides guidance for each task: "For land records, visit Taluka office with Aadhaar"
5. Operator marks tasks as completed
6. System tracks progress

**Postconditions**: User has clear action plan

**Success Metrics**:
- Task table completeness (all required documents listed)
- Task guidance clarity (user can follow instructions)
- Progress tracking accuracy

---

### Use Case 4: Answer Follow-up Questions
**Actor**: Rural Citizen

**Preconditions**: User is reviewing scheme details

**Flow**:
1. User asks: "What is 7/12 extract?"
2. System provides explanation: "7/12 extract is a land record document showing ownership"
3. User asks: "How much does it cost?"
4. System responds: "₹20-50 at Taluka office, free online in some states"
5. User asks: "Can my son get it for me?"
6. System responds: "Yes, with authorization letter and your Aadhaar copy"

**Postconditions**: User's questions are answered

**Success Metrics**:
- Question answering accuracy >85%
- Response relevance to user context
- User satisfaction with explanations

---

### Use Case 5: Assisted Submission Workflow
**Actor**: Kiosk Operator

**Preconditions**: All documents collected, user ready to submit

**Flow**:
1. Operator opens submission workflow for PM-KISAN
2. System displays checklist: "Aadhaar ✓, Land records ✓, Bank account ✓"
3. System provides submission options: "Online portal, Offline form, CSC submission"
4. Operator selects "Online portal"
5. System displays portal URL and login instructions
6. System provides field-by-field guidance: "Enter Aadhaar number in field 1"
7. Operator completes submission
8. System records submission reference number

**Postconditions**: Application submitted, reference number saved

**Success Metrics**:
- Submission success rate >95%
- Average time to submit <15 minutes
- Reference number capture rate 100%

---

## 5. Functional Requirements

### A. Conversation Interface

**REQ-CONV-001**: System shall accept text input in Hindi, English, and at least 2 regional languages (Marathi, Tamil)

**REQ-CONV-002**: System shall accept voice input and convert to text using speech recognition

**REQ-CONV-003**: System shall respond in the same language as user input

**REQ-CONV-004**: System shall handle conversational context across multiple turns (minimum 10 turns)

**REQ-CONV-005**: System shall ask clarifying questions when profile information is incomplete

**REQ-CONV-006**: System shall handle ambiguous input (e.g., "I have some land" → "How many acres?")

**REQ-CONV-007**: System shall provide voice output for responses (text-to-speech)

**REQ-CONV-008**: System shall support conversation reset/restart

---

### B. Profile Extraction (LLM Structured JSON Output)

**REQ-PROF-001**: System shall extract structured citizen profile from conversational input

**REQ-PROF-002**: Profile schema shall include minimum fields:
- Demographics: age, gender, marital_status, family_size
- Economic: income_annual, occupation, landholding_acres, bpl_card, ration_card_type
- Location: state, district, block, village, pincode
- Identity: aadhaar_available, pan_available, bank_account
- Special categories: sc_st_obc, minority, disability, widow, senior_citizen

**REQ-PROF-003**: System shall validate extracted values against expected ranges (e.g., age 0-120)

**REQ-PROF-004**: System shall flag uncertain extractions with confidence scores <0.7

**REQ-PROF-005**: System shall allow manual correction of extracted profile fields

**REQ-PROF-006**: System shall persist profile data for session continuity

**REQ-PROF-007**: System shall export profile as JSON for external use

---

### C. Policy Rule Engine (Deterministic Eligibility)

**REQ-RULE-001**: System shall evaluate scheme eligibility using deterministic rule engine (NOT AI-based)

**REQ-RULE-002**: Each scheme shall have explicit eligibility rules in machine-readable format (JSON/YAML)

**REQ-RULE-003**: Rules shall support logical operators: AND, OR, NOT, comparison operators (>, <, =, >=, <=)

**REQ-RULE-004**: Rules shall support nested conditions (e.g., (age > 60 AND income < 100000) OR disability = true)

**REQ-RULE-005**: System shall evaluate all schemes against profile and return eligible schemes list

**REQ-RULE-006**: System shall provide eligibility explanation: which criteria were met/not met

**REQ-RULE-007**: System shall identify mutual exclusions between schemes

**REQ-RULE-008**: System shall handle missing profile data gracefully (mark as "insufficient information")

**REQ-RULE-009**: Rule evaluation shall be auditable (log which rules were evaluated and results)

**REQ-RULE-010**: System shall support rule versioning (schemes change over time)

---

### D. Benefit Calculator

**REQ-CALC-001**: System shall calculate annual benefit amount for each eligible scheme

**REQ-CALC-002**: Calculation shall use profile-specific parameters (e.g., landholding for PM-KISAN)

**REQ-CALC-003**: System shall display benefit amount in INR with frequency (one-time, annual, monthly)

**REQ-CALC-004**: System shall calculate total potential benefits across all eligible schemes

**REQ-CALC-005**: System shall identify and explain mutual exclusions affecting total benefits

**REQ-CALC-006**: System shall compare benefit amounts when user must choose between schemes

---

### E. Task Table Generator

**REQ-TASK-001**: System shall generate application task table for selected scheme

**REQ-TASK-002**: Task table shall include columns: Task, Document Required, Where to Obtain, Status

**REQ-TASK-003**: System shall populate tasks based on scheme requirements and user profile

**REQ-TASK-004**: System shall mark tasks as "Already Complete" if profile indicates document availability

**REQ-TASK-005**: System shall provide detailed guidance for each task (step-by-step instructions)

**REQ-TASK-006**: System shall allow status updates (Pending, In Progress, Completed)

**REQ-TASK-007**: System shall calculate application readiness percentage

**REQ-TASK-008**: System shall export task table as PDF for offline reference

---

### F. Document Guidance & Explanation

**REQ-DOC-001**: System shall provide plain-language explanations for required documents

**REQ-DOC-002**: System shall explain where to obtain each document (office name, online portal)

**REQ-DOC-003**: System shall provide estimated cost and time for document procurement

**REQ-DOC-004**: System shall answer follow-up questions about documents using RAG (Retrieval-Augmented Generation)

**REQ-DOC-005**: System shall provide document samples/templates when available

**REQ-DOC-006**: System shall explain document validity periods

---

### G. Admin Scheme Management

**REQ-ADMIN-001**: Admin users shall add new schemes with eligibility rules

**REQ-ADMIN-002**: Admin users shall update existing scheme rules

**REQ-ADMIN-003**: Admin users shall deactivate schemes no longer available

**REQ-ADMIN-004**: System shall validate rule syntax before saving

**REQ-ADMIN-005**: System shall maintain audit log of rule changes

**REQ-ADMIN-006**: Admin users shall view usage analytics (schemes queried, eligibility rates)

**REQ-ADMIN-007**: System shall export eligibility data for reporting

---

## 6. Non-Functional Requirements

### Performance

**REQ-PERF-001**: Profile extraction shall complete within 3 seconds per conversational turn

**REQ-PERF-002**: Eligibility evaluation shall complete within 2 seconds for up to 50 schemes

**REQ-PERF-003**: System shall support 100 concurrent users (MVP target)

**REQ-PERF-004**: System shall handle 1000 eligibility checks per day (MVP target)

---

### Offline / Low Bandwidth Tolerance

**REQ-OFFLINE-001**: System shall cache scheme rules locally for offline operation

**REQ-OFFLINE-002**: System shall queue profile data for sync when connectivity restored

**REQ-OFFLINE-003**: System shall function with 2G connectivity (text-only mode)

**REQ-OFFLINE-004**: System shall compress responses to minimize data usage (<50KB per response)

---

### Multilingual Support

**REQ-LANG-001**: System shall support Hindi, English, Marathi, Tamil (MVP languages)

**REQ-LANG-002**: System shall auto-detect input language

**REQ-LANG-003**: System shall translate scheme names and descriptions to user language

**REQ-LANG-004**: System shall handle code-mixed input (e.g., "Mera age 45 hai")

---

### Explainability

**REQ-EXPLAIN-001**: System shall explain why user is eligible for each scheme (criteria met)

**REQ-EXPLAIN-002**: System shall explain why user is NOT eligible (criteria not met)

**REQ-EXPLAIN-003**: Explanations shall use simple language (6th grade reading level)

**REQ-EXPLAIN-004**: System shall provide examples when explaining complex criteria

---

### Reliability

**REQ-REL-001**: System shall have 99% uptime during business hours (9 AM - 6 PM IST)

**REQ-REL-002**: System shall gracefully handle LLM API failures (fallback to form-based input)

**REQ-REL-003**: System shall validate all user inputs to prevent injection attacks

**REQ-REL-004**: System shall encrypt profile data at rest and in transit

---

### Accessibility

**REQ-ACCESS-001**: System shall support screen readers for visually impaired users

**REQ-ACCESS-002**: System shall provide voice input/output for illiterate users

**REQ-ACCESS-003**: System shall use high-contrast UI for low-vision users

**REQ-ACCESS-004**: System shall support keyboard-only navigation

---

## 7. Data Requirements

### Citizen Profile Schema

```json
{
  "profile_id": "string (UUID)",
  "created_at": "timestamp",
  "demographics": {
    "age": "integer (0-120)",
    "gender": "enum (male, female, other)",
    "marital_status": "enum (single, married, widowed, divorced)",
    "family_size": "integer"
  },
  "economic": {
    "income_annual": "integer (INR)",
    "occupation": "string",
    "landholding_acres": "float",
    "bpl_card": "boolean",
    "ration_card_type": "enum (none, aay, bpl, apl)"
  },
  "location": {
    "state": "string",
    "district": "string",
    "block": "string",
    "village": "string",
    "pincode": "string (6 digits)"
  },
  "identity": {
    "aadhaar_available": "boolean",
    "pan_available": "boolean",
    "bank_account": "boolean"
  },
  "special_categories": {
    "sc_st_obc": "enum (none, sc, st, obc)",
    "minority": "boolean",
    "disability": "boolean",
    "widow": "boolean",
    "senior_citizen": "boolean"
  }
}
```

### Scheme Rule Schema

```json
{
  "scheme_id": "string",
  "scheme_name": "string",
  "scheme_name_translations": {
    "hi": "string",
    "mr": "string",
    "ta": "string"
  },
  "description": "string",
  "eligibility_rules": {
    "conditions": [
      {
        "field": "string (profile field path)",
        "operator": "enum (>, <, =, >=, <=, !=, in, not_in)",
        "value": "any",
        "logic": "enum (AND, OR)"
      }
    ]
  },
  "benefit_amount": {
    "type": "enum (fixed, calculated)",
    "value": "integer or formula",
    "frequency": "enum (one_time, monthly, annual)"
  },
  "required_documents": [
    {
      "document_name": "string",
      "where_to_get": "string",
      "estimated_cost": "integer",
      "estimated_time_days": "integer"
    }
  ],
  "application_steps": ["string"],
  "mutual_exclusions": ["scheme_id"],
  "active": "boolean",
  "version": "string"
}
```

---

## 8. Constraints

### Hackathon Scope Limits

- MVP will cover 10-15 major central government schemes (PM-KISAN, PMAY, NREGA, etc.)
- State-specific schemes excluded from MVP
- No integration with actual government submission portals (guidance only)
- No real-time scheme data updates (manual admin updates)

### Incomplete Data

- User may not know exact income or landholding (system must handle estimates)
- Scheme rules may be ambiguous or subject to interpretation (document assumptions)
- Document requirements vary by state (provide general guidance)

### Policy Ambiguity

- Eligibility criteria may have exceptions not captured in rules
- Mutual exclusions may not be fully documented
- Benefit amounts may vary by implementation (provide typical amounts)

### Legal Disclaimers

- System provides guidance only, not official eligibility determination
- Users must verify eligibility with official sources
- System is not liable for incorrect information or denied applications
- Profile data is self-reported and not verified

---

## 9. Acceptance Criteria

### MVP Demo Success Criteria

**AC-001**: User can complete eligibility discovery in <5 minutes through conversation

**AC-002**: System correctly identifies eligible schemes for 3 test personas (farmer, laborer, senior citizen)

**AC-003**: Eligibility explanations are understandable to non-technical users (validated by user testing)

**AC-004**: Task table includes all required documents for PM-KISAN application

**AC-005**: System operates in Hindi and English with accurate translations

**AC-006**: System handles 20 concurrent demo users without performance degradation

**AC-007**: Profile extraction accuracy >85% on test conversations

**AC-008**: Rule engine produces same results as manual eligibility check (100% match on test cases)

**AC-009**: System provides offline capability for scheme discovery (cached rules)

**AC-010**: Admin can add a new scheme and test eligibility within 10 minutes

---

## Appendix: Initial Scheme Coverage (MVP)

1. PM-KISAN (Pradhan Mantri Kisan Samman Nidhi)
2. PMAY-G (Pradhan Mantri Awas Yojana - Gramin)
3. MGNREGA (Mahatma Gandhi National Rural Employment Guarantee Act)
4. PMFBY (Pradhan Mantri Fasal Bima Yojana)
5. Ayushman Bharat (PM-JAY)
6. National Social Assistance Programme (NSAP) - Old Age Pension
7. NSAP - Widow Pension
8. NSAP - Disability Pension
9. Sukanya Samriddhi Yojana
10. PM Mudra Yojana

---

**Document Version**: 1.0  
**Last Updated**: 2026-02-15  
**Status**: Draft for Review
