# Technical Design Document: Sahayak

## Overview

Sahayak is a welfare eligibility and application assistance system that uses AI for information extraction and deterministic rule engines for decision-making. The system follows a strict separation: LLMs extract structured facts from conversational input, while a policy rule engine makes all eligibility determinations using transparent, auditable logic.

This design targets hackathon-to-production deployment with a pragmatic technology stack: FastAPI backend, SQLite database, OpenAI/Anthropic API for LLM extraction, and a custom Python-based rule engine.

## System Architecture

### End-to-End Request Flow

```
User Input (Voice/Text in Regional Language)
    ↓
[Frontend Interface] - Web UI or Kiosk Terminal
    ↓
[API Gateway] - FastAPI REST endpoints
    ↓
[Conversation Manager] - Session state, context tracking
    ↓
[LLM Extraction Service] - Converts conversation → structured JSON profile
    ↓
[Profile Validator] - Validates extracted data, identifies gaps
    ↓ (if complete)
[Policy Rule Engine] - Evaluates all schemes against profile
    ↓
[Benefit Calculator] - Computes benefit amounts for eligible schemes
    ↓
[Explainer Service] - Generates human-readable eligibility reasoning
    ↓
[Task Plan Generator] - Creates application checklist for selected scheme
    ↓
[Translation Service] - Converts output to user's language
    ↓
[API Response] - JSON with eligibility results, explanations, task table
    ↓
[Frontend Display] - Renders results in user's language
```


### Key Architectural Principles

1. **LLM as Extractor, Not Decider**: LLMs only convert unstructured input to structured JSON. All eligibility decisions use deterministic rules.
2. **Stateless API Design**: Each request is self-contained. Session state stored in database, not in-memory.
3. **Offline-First Data**: Scheme rules cached locally for offline operation.
4. **Fail-Safe Defaults**: When LLM extraction fails, fall back to form-based input.
5. **Audit Trail**: Every eligibility evaluation logged with input hash and results.

## Component Breakdown

### 1. Frontend Interface

**Responsibility**: User interaction, input collection, result display

**Technology**: React/Next.js web app or simple HTML/JS for kiosk terminals

**Inputs**:
- User text/voice input
- Language selection
- Session ID (for resuming)

**Outputs**:
- Conversational prompts
- Eligibility results table
- Task checklist (printable)

**Key Features**:
- Voice input via Web Speech API
- Text-to-speech for low-literacy users
- Offline mode with service worker caching
- Print-friendly task table layout

### 2. API Gateway / Backend

**Responsibility**: Request routing, authentication, rate limiting

**Technology**: FastAPI (Python 3.11+)

**Endpoints**:
```
POST /api/session/start - Create new session
POST /api/conversation/message - Submit user message
GET /api/eligibility/evaluate - Evaluate profile against schemes
POST /api/task-table/generate - Generate application checklist
GET /api/schemes/list - List all active schemes
POST /api/admin/scheme/create - Add new scheme (admin only)
```

**Inputs**: HTTP requests with JSON payloads

**Outputs**: JSON responses with status codes

**Key Features**:
- JWT-based session tokens
- Request validation with Pydantic models
- CORS configuration for web clients
- Rate limiting (10 requests/minute per IP)


### 3. LLM Extraction Service

**Responsibility**: Convert conversational input to structured citizen profile JSON

**Technology**: OpenAI GPT-4 or Anthropic Claude API with structured output

**Inputs**:
- Conversation history (array of user messages)
- Target language
- Existing partial profile (for incremental extraction)

**Outputs**:
- Structured JSON profile (see Data Model section)
- Confidence scores per field
- List of missing required fields

**Implementation**:
```python
class ProfileExtractor:
    def extract(self, conversation: List[str], language: str) -> ProfileExtractionResult:
        prompt = self._build_extraction_prompt(conversation, language)
        response = openai.ChatCompletion.create(
            model="gpt-4",
            messages=[
                {"role": "system", "content": EXTRACTION_SYSTEM_PROMPT},
                {"role": "user", "content": prompt}
            ],
            functions=[PROFILE_SCHEMA],
            function_call={"name": "extract_profile"}
        )
        return self._parse_response(response)
```

**Prompt Structure**:
```
System: You are a data extraction assistant for a welfare scheme eligibility system.
Extract structured profile information from the user's conversational input.
Only extract facts explicitly stated. Do not infer or assume information.
If information is missing, mark the field as null.

User: [Conversation history]

Extract the following fields:
- age (integer)
- gender (Male/Female/Other)
- annual_income (integer, in INR)
- caste_category (General/OBC/SC/ST)
- state (string)
- district (string)
- occupation (string)
- family_size (integer)
- disability_status (boolean)
- land_ownership (decimal, in acres)

Return JSON matching the CitizenProfile schema.
```

**Key Features**:
- Incremental extraction (update existing profile with new information)
- Conflict detection (flag when new input contradicts existing data)
- Confidence scoring (mark low-confidence extractions for human review)
- Fallback to form-based input if extraction fails after 3 attempts


### 4. Policy Rule Engine

**Responsibility**: Deterministic eligibility evaluation using boolean logic

**Technology**: Custom Python rule engine with expression parser

**Inputs**:
- Citizen profile (JSON)
- List of scheme IDs to evaluate (or "all")

**Outputs**:
- Eligibility results per scheme (eligible/ineligible)
- Matched rules and failed rules per scheme
- Reason codes for ineligibility

**Implementation**:
```python
class RuleEngine:
    def evaluate_scheme(self, profile: dict, scheme: Scheme) -> EligibilityResult:
        results = []
        for rule in scheme.eligibility_rules:
            result = self._evaluate_rule(rule, profile)
            results.append(result)
        
        is_eligible = all(r.passed for r in results)
        return EligibilityResult(
            scheme_id=scheme.id,
            eligible=is_eligible,
            matched_rules=[r for r in results if r.passed],
            failed_rules=[r for r in results if not r.passed]
        )
    
    def _evaluate_rule(self, rule: Rule, profile: dict) -> RuleResult:
        # Parse rule expression and evaluate
        # Example: "age >= 60 AND income < 100000"
        return eval_expression(rule.expression, profile)
```

**Rule Expression Language**:
- Comparison operators: `==`, `!=`, `<`, `<=`, `>`, `>=`
- Logical operators: `AND`, `OR`, `NOT`
- Field references: `profile.age`, `profile.income`
- Functions: `IN(value, list)`, `BETWEEN(value, min, max)`

**Example Rule**:
```json
{
  "rule_id": "old_age_pension_eligibility",
  "expression": "age >= 60 AND income < 100000 AND state IN ['Karnataka', 'Tamil Nadu']",
  "description": "Applicant must be 60+ years old with annual income below ₹1 lakh"
}
```

**Key Features**:
- Rule validation on scheme creation (syntax check)
- Rule versioning (track changes over time)
- Performance optimization (index frequently accessed fields)
- Batch evaluation (evaluate multiple schemes in parallel)


### 5. Scheme Knowledge Base

**Responsibility**: Store and retrieve scheme metadata, rules, and documentation

**Technology**: SQLite database with JSON columns for flexible schema

**Schema**:
```sql
CREATE TABLE schemes (
    id TEXT PRIMARY KEY,
    name_en TEXT NOT NULL,
    name_hi TEXT,
    name_regional TEXT,
    category TEXT,
    administering_dept TEXT,
    effective_date DATE,
    expiry_date DATE,
    eligibility_rules JSON NOT NULL,
    benefit_formula JSON NOT NULL,
    required_documents JSON NOT NULL,
    geographic_scope TEXT,
    is_active BOOLEAN DEFAULT TRUE,
    version INTEGER DEFAULT 1,
    created_at TIMESTAMP,
    updated_at TIMESTAMP
);

CREATE TABLE scheme_versions (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    scheme_id TEXT,
    version INTEGER,
    rules_snapshot JSON,
    changed_by TEXT,
    changed_at TIMESTAMP,
    FOREIGN KEY (scheme_id) REFERENCES schemes(id)
);
```

**Inputs**:
- Scheme CRUD operations (create, read, update, delete)
- Query filters (category, state, active status)

**Outputs**:
- Scheme objects with rules and metadata
- Scheme list for evaluation

**Key Features**:
- Full-text search on scheme names and descriptions
- Version history for audit trail
- Caching layer (Redis or in-memory) for frequently accessed schemes
- Bulk import from CSV/JSON for initial data load

### 6. Benefit Calculator

**Responsibility**: Compute benefit amounts based on scheme formulas and profile data

**Technology**: Python expression evaluator with safe math operations

**Inputs**:
- Citizen profile
- Scheme benefit formula

**Outputs**:
- Calculated benefit amount (numeric or range)
- Benefit type (monetary, in-kind, service)
- Payment frequency

**Formula Types**:
1. **Fixed Amount**: `{"type": "fixed", "amount": 1000}`
2. **Income-Based**: `{"type": "formula", "expression": "max(0, 5000 - income/100)"}`
3. **Family-Based**: `{"type": "formula", "expression": "500 * family_size"}`
4. **Conditional**: `{"type": "conditional", "rules": [{"if": "age > 80", "then": 2000}, {"else": 1500}]}`

**Implementation**:
```python
class BenefitCalculator:
    def calculate(self, profile: dict, formula: dict) -> BenefitAmount:
        if formula["type"] == "fixed":
            return BenefitAmount(amount=formula["amount"], currency="INR")
        
        elif formula["type"] == "formula":
            amount = self._eval_safe(formula["expression"], profile)
            return BenefitAmount(amount=amount, currency="INR")
        
        elif formula["type"] == "conditional":
            for rule in formula["rules"]:
                if "if" in rule and self._eval_safe(rule["if"], profile):
                    return BenefitAmount(amount=rule["then"], currency="INR")
            return BenefitAmount(amount=formula["rules"][-1]["else"], currency="INR")
```

**Key Features**:
- Safe expression evaluation (no arbitrary code execution)
- Range calculation for variable benefits
- Non-monetary benefit description (e.g., "5kg rice per month")
- Currency formatting (₹1,00,000 Indian notation)


### 7. Task Plan Generator

**Responsibility**: Create step-by-step application checklist with document requirements

**Technology**: Template-based generator with scheme-specific data

**Inputs**:
- Scheme ID
- Citizen profile (for personalized guidance)

**Outputs**:
- Task table with steps, documents, sources, timeline

**Task Table Structure**:
```json
{
  "scheme_id": "old_age_pension_karnataka",
  "scheme_name": "Karnataka Old Age Pension",
  "tasks": [
    {
      "step": 1,
      "description": "Obtain age proof document",
      "documents": ["Birth certificate", "Aadhaar card", "School leaving certificate"],
      "source": "Gram Panchayat office or online at meeseva.gov.in",
      "estimated_time": "1-2 days",
      "notes": "Any one document is sufficient"
    },
    {
      "step": 2,
      "description": "Get income certificate",
      "documents": ["Income certificate (Form 16 or Tahsildar certificate)"],
      "source": "Tahsildar office",
      "estimated_time": "7-15 days",
      "notes": "Must be issued within last 6 months"
    },
    {
      "step": 3,
      "description": "Submit application",
      "documents": ["Filled application form", "Age proof", "Income certificate", "Bank passbook copy"],
      "source": "Gram Panchayat office or online portal",
      "estimated_time": "Same day",
      "notes": "Keep acknowledgment receipt"
    }
  ],
  "total_estimated_time": "10-20 days",
  "application_fee": "₹0 (Free)",
  "helpline": "1800-XXX-XXXX"
}
```

**Implementation**:
```python
class TaskPlanGenerator:
    def generate(self, scheme_id: str, profile: dict) -> TaskTable:
        scheme = self.db.get_scheme(scheme_id)
        tasks = []
        
        for doc in scheme.required_documents:
            task = self._create_document_task(doc, profile)
            tasks.append(task)
        
        submission_task = self._create_submission_task(scheme, profile)
        tasks.append(submission_task)
        
        return TaskTable(
            scheme_id=scheme_id,
            scheme_name=scheme.name,
            tasks=tasks,
            total_estimated_time=self._calculate_total_time(tasks)
        )
```

**Key Features**:
- Personalized guidance (e.g., "You already have Aadhaar, skip this step")
- Document alternatives (list multiple acceptable documents)
- Visual document samples (images of what documents look like)
- Printable PDF generation


### 8. Explanation Service

**Responsibility**: Generate human-readable explanations for eligibility decisions

**Technology**: Template-based text generation with rule references

**Inputs**:
- Eligibility result (from rule engine)
- Scheme metadata
- User language

**Outputs**:
- Plain-language explanation
- Specific rule references
- Actionable guidance (for near-miss cases)

**Implementation**:
```python
class ExplainerService:
    def explain_eligibility(self, result: EligibilityResult, language: str) -> Explanation:
        if result.eligible:
            return self._explain_eligible(result, language)
        else:
            return self._explain_ineligible(result, language)
    
    def _explain_eligible(self, result: EligibilityResult, language: str) -> Explanation:
        matched_rules = [self._format_rule(r, language) for r in result.matched_rules]
        return Explanation(
            summary=f"You are eligible for {result.scheme_name}",
            reasons=matched_rules,
            next_steps="Click 'Generate Application Checklist' to proceed"
        )
    
    def _explain_ineligible(self, result: EligibilityResult, language: str) -> Explanation:
        failed_rules = [self._format_rule(r, language) for r in result.failed_rules]
        near_miss = self._check_near_miss(result)
        
        return Explanation(
            summary=f"You are not eligible for {result.scheme_name}",
            reasons=failed_rules,
            near_miss_guidance=near_miss
        )
    
    def _check_near_miss(self, result: EligibilityResult) -> Optional[str]:
        # Example: "You are ₹5,000 above the income limit"
        for rule in result.failed_rules:
            if rule.field == "income" and rule.operator == "<":
                diff = rule.profile_value - rule.threshold_value
                return f"You are ₹{diff:,} above the income limit of ₹{rule.threshold_value:,}"
        return None
```

**Example Explanations**:

**Eligible**:
```
You are eligible for Karnataka Old Age Pension

Reasons:
✓ Your age (65) meets the minimum requirement (60 years)
✓ Your annual income (₹45,000) is below the limit (₹1,00,000)
✓ You reside in Karnataka (scheme is state-specific)

Next Steps: Click 'Generate Application Checklist' to see required documents.
```

**Ineligible**:
```
You are not eligible for PM-KISAN Farmer Scheme

Reasons:
✗ Your land ownership (0.5 acres) is below the minimum requirement (1 acre)
✓ Your occupation (farmer) matches the requirement
✓ You reside in a rural area (required)

Guidance: You are 0.5 acres short of the land requirement. Consider applying for the Small Farmer Subsidy scheme instead.
```

**Key Features**:
- Multilingual templates (pre-translated common phrases)
- Rule citation (link to official scheme guidelines)
- Alternative scheme suggestions (for near-miss cases)
- Simplified language (5th-grade reading level)


## Data Model Design

### Citizen Profile Schema

```json
{
  "profile_id": "uuid-v4",
  "session_id": "session-uuid",
  "created_at": "2024-01-15T10:30:00Z",
  "language": "hi",
  
  "demographics": {
    "age": 65,
    "gender": "Male",
    "caste_category": "OBC",
    "religion": "Hindu"
  },
  
  "socioeconomic": {
    "annual_income": 45000,
    "occupation": "Farmer",
    "education_level": "Primary",
    "family_size": 4,
    "num_dependents": 2
  },
  
  "location": {
    "state": "Karnataka",
    "district": "Mysuru",
    "block": "Hunsur",
    "village": "Bilikere",
    "area_type": "Rural"
  },
  
  "special_status": {
    "disability_status": false,
    "disability_type": null,
    "bpl_card_holder": true,
    "farmer_status": true,
    "land_ownership_acres": 2.5
  },
  
  "family_composition": {
    "marital_status": "Married",
    "num_children": 2,
    "children_ages": [12, 15],
    "elderly_dependents": 1
  },
  
  "metadata": {
    "extraction_confidence": 0.92,
    "incomplete_fields": [],
    "last_updated": "2024-01-15T10:35:00Z"
  }
}
```

### Scheme Rule Definition Schema

```json
{
  "scheme_id": "karnataka_old_age_pension",
  "version": 2,
  "metadata": {
    "name": {
      "en": "Karnataka Old Age Pension Scheme",
      "hi": "कर्नाटक वृद्धावस्था पेंशन योजना",
      "kn": "ಕರ್ನಾಟಕ ವೃದ್ಧಾಪ್ಯ ಪಿಂಚಣಿ ಯೋಜನೆ"
    },
    "category": "pension",
    "administering_dept": "Department of Social Welfare, Karnataka",
    "effective_date": "2023-04-01",
    "expiry_date": null,
    "geographic_scope": "state",
    "target_states": ["Karnataka"]
  },
  
  "eligibility_rules": [
    {
      "rule_id": "age_requirement",
      "expression": "demographics.age >= 60",
      "description": "Applicant must be 60 years or older",
      "error_message": "You must be at least 60 years old"
    },
    {
      "rule_id": "income_requirement",
      "expression": "socioeconomic.annual_income < 100000",
      "description": "Annual household income must be below ₹1,00,000",
      "error_message": "Your annual income exceeds the limit of ₹1,00,000"
    },
    {
      "rule_id": "residence_requirement",
      "expression": "location.state == 'Karnataka'",
      "description": "Applicant must be a resident of Karnataka",
      "error_message": "This scheme is only for Karnataka residents"
    },
    {
      "rule_id": "bpl_requirement",
      "expression": "special_status.bpl_card_holder == true",
      "description": "Applicant must hold a BPL card",
      "error_message": "You must have a BPL (Below Poverty Line) card"
    }
  ],
  
  "benefit_formula": {
    "type": "conditional",
    "rules": [
      {
        "if": "demographics.age >= 80",
        "then": 2000,
        "description": "₹2,000 per month for 80+ years"
      },
      {
        "else": 1500,
        "description": "₹1,500 per month for 60-79 years"
      }
    ],
    "currency": "INR",
    "frequency": "monthly"
  },
  
  "required_documents": [
    {
      "document_id": "age_proof",
      "name": "Age Proof",
      "alternatives": ["Birth Certificate", "Aadhaar Card", "School Leaving Certificate"],
      "source": "Gram Panchayat or online at meeseva.gov.in",
      "validity_period": "Permanent",
      "notes": "Any one document is sufficient"
    },
    {
      "document_id": "income_certificate",
      "name": "Income Certificate",
      "alternatives": ["Tahsildar Income Certificate", "Form 16"],
      "source": "Tahsildar Office",
      "validity_period": "6 months",
      "notes": "Must be issued within last 6 months"
    },
    {
      "document_id": "bpl_card",
      "name": "BPL Card",
      "alternatives": ["BPL Ration Card"],
      "source": "Food and Civil Supplies Department",
      "validity_period": "As per card validity",
      "notes": "Original card required for verification"
    },
    {
      "document_id": "bank_details",
      "name": "Bank Account Details",
      "alternatives": ["Bank Passbook Copy", "Cancelled Cheque"],
      "source": "Your bank",
      "validity_period": "Current account",
      "notes": "Account must be in applicant's name"
    }
  ],
  
  "application_process": {
    "submission_method": "Online and Offline",
    "online_portal": "https://sevasindhu.karnataka.gov.in",
    "offline_location": "Gram Panchayat Office",
    "processing_time": "30-45 days",
    "application_fee": 0,
    "helpline": "1800-425-9339"
  }
}
```


### Eligibility Result Schema

```json
{
  "evaluation_id": "uuid-v4",
  "profile_id": "profile-uuid",
  "evaluated_at": "2024-01-15T10:40:00Z",
  "schemes_evaluated": 15,
  
  "results": [
    {
      "scheme_id": "karnataka_old_age_pension",
      "scheme_name": "Karnataka Old Age Pension Scheme",
      "eligible": true,
      "confidence": "high",
      
      "matched_rules": [
        {
          "rule_id": "age_requirement",
          "description": "Applicant must be 60 years or older",
          "profile_value": 65,
          "threshold": 60,
          "passed": true
        },
        {
          "rule_id": "income_requirement",
          "description": "Annual income must be below ₹1,00,000",
          "profile_value": 45000,
          "threshold": 100000,
          "passed": true
        }
      ],
      
      "failed_rules": [],
      
      "benefit": {
        "amount": 1500,
        "currency": "INR",
        "frequency": "monthly",
        "annual_total": 18000,
        "description": "₹1,500 per month (₹18,000 per year)"
      },
      
      "explanation": {
        "summary": "You are eligible for this scheme",
        "reasons": [
          "Your age (65) meets the minimum requirement (60 years)",
          "Your annual income (₹45,000) is below the limit (₹1,00,000)",
          "You reside in Karnataka (scheme is state-specific)",
          "You hold a BPL card (required)"
        ],
        "next_steps": "Generate application checklist to proceed"
      }
    },
    {
      "scheme_id": "pm_kisan",
      "scheme_name": "PM-KISAN Farmer Scheme",
      "eligible": false,
      "confidence": "high",
      
      "matched_rules": [
        {
          "rule_id": "farmer_status",
          "description": "Applicant must be a farmer",
          "profile_value": true,
          "passed": true
        }
      ],
      
      "failed_rules": [
        {
          "rule_id": "land_requirement",
          "description": "Must own at least 1 acre of agricultural land",
          "profile_value": 0.5,
          "threshold": 1.0,
          "passed": false,
          "gap": 0.5
        }
      ],
      
      "benefit": null,
      
      "explanation": {
        "summary": "You are not eligible for this scheme",
        "reasons": [
          "Your land ownership (0.5 acres) is below the minimum requirement (1 acre)"
        ],
        "near_miss_guidance": "You are 0.5 acres short. Consider the Small Farmer Subsidy scheme.",
        "alternative_schemes": ["small_farmer_subsidy"]
      }
    }
  ],
  
  "summary": {
    "total_eligible": 3,
    "total_ineligible": 12,
    "total_potential_benefit_annual": 45000,
    "top_schemes": [
      {
        "scheme_id": "karnataka_old_age_pension",
        "benefit_annual": 18000
      },
      {
        "scheme_id": "farmer_subsidy",
        "benefit_annual": 15000
      },
      {
        "scheme_id": "bpl_ration",
        "benefit_annual": 12000
      }
    ]
  }
}
```

### Task Table Schema

```json
{
  "task_table_id": "uuid-v4",
  "scheme_id": "karnataka_old_age_pension",
  "scheme_name": "Karnataka Old Age Pension Scheme",
  "profile_id": "profile-uuid",
  "generated_at": "2024-01-15T10:45:00Z",
  "language": "hi",
  
  "tasks": [
    {
      "step_number": 1,
      "title": "Gather Age Proof Document",
      "description": "Obtain any one document that proves your age",
      "documents": [
        {
          "name": "Birth Certificate",
          "source": "Gram Panchayat Office",
          "estimated_time": "1-2 days",
          "cost": "₹50",
          "already_have": false
        },
        {
          "name": "Aadhaar Card",
          "source": "Already issued",
          "estimated_time": "0 days",
          "cost": "₹0",
          "already_have": true
        }
      ],
      "notes": "Any one document is sufficient. You already have Aadhaar card.",
      "completed": false
    },
    {
      "step_number": 2,
      "title": "Obtain Income Certificate",
      "description": "Get income certificate from Tahsildar office",
      "documents": [
        {
          "name": "Income Certificate",
          "source": "Tahsildar Office, Hunsur",
          "estimated_time": "7-15 days",
          "cost": "₹20",
          "already_have": false
        }
      ],
      "notes": "Must be issued within last 6 months. Bring your BPL card and Aadhaar.",
      "completed": false
    },
    {
      "step_number": 3,
      "title": "Prepare Bank Account Details",
      "description": "Get bank passbook copy or cancelled cheque",
      "documents": [
        {
          "name": "Bank Passbook Copy",
          "source": "Your bank branch",
          "estimated_time": "Same day",
          "cost": "₹10 (photocopy)",
          "already_have": false
        }
      ],
      "notes": "Account must be in your name. Bring original passbook.",
      "completed": false
    },
    {
      "step_number": 4,
      "title": "Submit Application",
      "description": "Submit all documents at Gram Panchayat office or online",
      "documents": [
        {
          "name": "Filled Application Form",
          "source": "Download from sevasindhu.karnataka.gov.in or get at Gram Panchayat",
          "estimated_time": "30 minutes",
          "cost": "₹0",
          "already_have": false
        }
      ],
      "submission_options": [
        {
          "method": "Online",
          "location": "https://sevasindhu.karnataka.gov.in",
          "instructions": "Upload scanned documents and submit"
        },
        {
          "method": "Offline",
          "location": "Gram Panchayat Office, Bilikere",
          "instructions": "Submit physical documents with application form"
        }
      ],
      "notes": "Keep acknowledgment receipt for tracking",
      "completed": false
    }
  ],
  
  "summary": {
    "total_steps": 4,
    "estimated_total_time": "10-20 days",
    "estimated_total_cost": "₹80",
    "documents_already_have": 1,
    "documents_to_obtain": 3
  },
  
  "support": {
    "helpline": "1800-425-9339",
    "email": "welfare@karnataka.gov.in",
    "nearest_office": "Gram Panchayat Office, Bilikere, Hunsur Taluk"
  }
}
```


## Rule Engine Design

### Architecture

The rule engine is a deterministic, expression-based evaluator that processes boolean logic without any probabilistic components. It uses a simple expression parser and evaluator built on Python's `ast` module for safe evaluation.

### Rule Expression Language

**Supported Operators**:
- Comparison: `==`, `!=`, `<`, `<=`, `>`, `>=`
- Logical: `AND`, `OR`, `NOT`
- Membership: `IN`, `NOT IN`
- Range: `BETWEEN`

**Field Access**:
- Dot notation: `demographics.age`, `location.state`
- Nested access: `family_composition.children_ages[0]`

**Functions**:
- `IN(value, [list])`: Check if value is in list
- `BETWEEN(value, min, max)`: Check if value is in range
- `LEN(array)`: Get array length
- `ANY(array, condition)`: Check if any element matches condition
- `ALL(array, condition)`: Check if all elements match condition

### Implementation

```python
import ast
import operator
from typing import Any, Dict

class RuleEngine:
    """Deterministic rule evaluation engine"""
    
    OPERATORS = {
        ast.Eq: operator.eq,
        ast.NotEq: operator.ne,
        ast.Lt: operator.lt,
        ast.LtE: operator.le,
        ast.Gt: operator.gt,
        ast.GtE: operator.ge,
        ast.And: operator.and_,
        ast.Or: operator.or_,
        ast.Not: operator.not_,
    }
    
    def evaluate_scheme(self, profile: Dict, scheme: Dict) -> Dict:
        """Evaluate all rules for a scheme"""
        results = []
        
        for rule in scheme["eligibility_rules"]:
            result = self._evaluate_rule(rule, profile)
            results.append(result)
        
        is_eligible = all(r["passed"] for r in results)
        
        return {
            "scheme_id": scheme["scheme_id"],
            "eligible": is_eligible,
            "matched_rules": [r for r in results if r["passed"]],
            "failed_rules": [r for r in results if not r["passed"]]
        }
    
    def _evaluate_rule(self, rule: Dict, profile: Dict) -> Dict:
        """Evaluate a single rule expression"""
        expression = rule["expression"]
        
        try:
            # Parse expression into AST
            tree = ast.parse(expression, mode='eval')
            
            # Evaluate AST with profile data
            result = self._eval_node(tree.body, profile)
            
            return {
                "rule_id": rule["rule_id"],
                "description": rule["description"],
                "expression": expression,
                "passed": bool(result),
                "profile_value": self._extract_profile_value(expression, profile),
                "error": None
            }
        
        except Exception as e:
            return {
                "rule_id": rule["rule_id"],
                "description": rule["description"],
                "expression": expression,
                "passed": False,
                "error": str(e)
            }
    
    def _eval_node(self, node: ast.AST, profile: Dict) -> Any:
        """Recursively evaluate AST node"""
        
        if isinstance(node, ast.Compare):
            left = self._eval_node(node.left, profile)
            comparisons = []
            
            for op, comparator in zip(node.ops, node.comparators):
                right = self._eval_node(comparator, profile)
                op_func = self.OPERATORS[type(op)]
                comparisons.append(op_func(left, right))
                left = right
            
            return all(comparisons)
        
        elif isinstance(node, ast.BoolOp):
            op_func = self.OPERATORS[type(node.op)]
            values = [self._eval_node(v, profile) for v in node.values]
            
            if isinstance(node.op, ast.And):
                return all(values)
            elif isinstance(node.op, ast.Or):
                return any(values)
        
        elif isinstance(node, ast.UnaryOp):
            operand = self._eval_node(node.operand, profile)
            op_func = self.OPERATORS[type(node.op)]
            return op_func(operand)
        
        elif isinstance(node, ast.Attribute):
            # Handle dot notation: demographics.age
            return self._get_nested_value(profile, node)
        
        elif isinstance(node, ast.Constant):
            return node.value
        
        elif isinstance(node, ast.List):
            return [self._eval_node(el, profile) for el in node.elts]
        
        elif isinstance(node, ast.Call):
            # Handle function calls: IN, BETWEEN, etc.
            return self._eval_function(node, profile)
        
        else:
            raise ValueError(f"Unsupported node type: {type(node)}")
    
    def _get_nested_value(self, profile: Dict, node: ast.Attribute) -> Any:
        """Extract nested value from profile using dot notation"""
        parts = []
        current = node
        
        while isinstance(current, ast.Attribute):
            parts.append(current.attr)
            current = current.value
        
        if isinstance(current, ast.Name):
            parts.append(current.id)
        
        parts.reverse()
        
        # Navigate through nested dict
        value = profile
        for part in parts:
            if isinstance(value, dict) and part in value:
                value = value[part]
            else:
                return None
        
        return value
    
    def _eval_function(self, node: ast.Call, profile: Dict) -> Any:
        """Evaluate function calls"""
        func_name = node.func.id if isinstance(node.func, ast.Name) else None
        
        if func_name == "IN":
            value = self._eval_node(node.args[0], profile)
            list_values = self._eval_node(node.args[1], profile)
            return value in list_values
        
        elif func_name == "BETWEEN":
            value = self._eval_node(node.args[0], profile)
            min_val = self._eval_node(node.args[1], profile)
            max_val = self._eval_node(node.args[2], profile)
            return min_val <= value <= max_val
        
        elif func_name == "LEN":
            array = self._eval_node(node.args[0], profile)
            return len(array) if array else 0
        
        else:
            raise ValueError(f"Unsupported function: {func_name}")
    
    def _extract_profile_value(self, expression: str, profile: Dict) -> Any:
        """Extract the profile value being compared in the expression"""
        # Simple extraction for reporting purposes
        # This is used to show "Your age (65) vs requirement (60)"
        try:
            tree = ast.parse(expression, mode='eval')
            if isinstance(tree.body, ast.Compare):
                left = tree.body.left
                if isinstance(left, ast.Attribute):
                    return self._get_nested_value(profile, left)
        except:
            pass
        return None
```

### Example Rule Evaluation

**Scheme Rule**:
```json
{
  "rule_id": "age_and_income",
  "expression": "demographics.age >= 60 AND socioeconomic.annual_income < 100000",
  "description": "Must be 60+ years old with income below ₹1 lakh"
}
```

**Profile**:
```json
{
  "demographics": {"age": 65},
  "socioeconomic": {"annual_income": 45000}
}
```

**Evaluation**:
```python
engine = RuleEngine()
result = engine._evaluate_rule(rule, profile)

# Result:
{
  "rule_id": "age_and_income",
  "description": "Must be 60+ years old with income below ₹1 lakh",
  "expression": "demographics.age >= 60 AND socioeconomic.annual_income < 100000",
  "passed": True,
  "profile_value": 65,  # First field in expression
  "error": None
}
```

### Performance Optimization

1. **Rule Caching**: Parse rule expressions once and cache AST
2. **Parallel Evaluation**: Evaluate independent schemes in parallel using ThreadPoolExecutor
3. **Early Exit**: Stop evaluating rules once a scheme is determined ineligible (if rules are ordered by selectivity)
4. **Index Optimization**: Index frequently queried profile fields (age, income, state)

### Security Considerations

- **No Code Execution**: Only safe AST evaluation, no `eval()` or `exec()`
- **Whitelist Functions**: Only predefined functions (IN, BETWEEN) allowed
- **Input Validation**: Validate rule syntax before storing in database
- **Timeout Protection**: Set maximum evaluation time per rule (100ms)


## AI Usage Design

### Where LLM IS Used

1. **Profile Extraction from Conversation**
   - Convert natural language to structured JSON
   - Extract demographic, socioeconomic, and location data
   - Identify missing fields and generate clarifying questions
   - Detect contradictions in user input

2. **Question Generation**
   - Generate contextual follow-up questions
   - Adapt question phrasing to user's language and literacy level
   - Prioritize questions based on scheme requirements

3. **Document Explanation**
   - Simplify complex scheme documentation
   - Translate technical terms to plain language
   - Generate examples for document requirements

4. **Translation Assistance**
   - Translate scheme names and descriptions
   - Adapt explanations to regional languages
   - Handle transliteration for terms without direct translation

### Where LLM IS FORBIDDEN

1. **Eligibility Decisions**
   - LLM MUST NOT determine if a citizen is eligible
   - LLM MUST NOT interpret eligibility rules
   - LLM MUST NOT make judgment calls on ambiguous cases

2. **Benefit Calculations**
   - LLM MUST NOT calculate benefit amounts
   - LLM MUST NOT estimate potential benefits
   - LLM MUST NOT modify benefit formulas

3. **Legal Interpretation**
   - LLM MUST NOT interpret scheme guidelines
   - LLM MUST NOT provide legal advice
   - LLM MUST NOT guarantee application approval

4. **Data Validation**
   - LLM MUST NOT validate document authenticity
   - LLM MUST NOT verify citizen identity
   - LLM MUST NOT approve or reject applications

### Prompt Structure for Profile Extraction

**System Prompt**:
```
You are a data extraction assistant for a welfare scheme eligibility system in India.

Your ONLY job is to extract structured profile information from conversational input.

CRITICAL RULES:
1. Extract ONLY facts explicitly stated by the user
2. Do NOT infer, assume, or guess information
3. Do NOT make eligibility decisions
4. Do NOT provide advice or recommendations
5. If information is missing, mark the field as null
6. If information is ambiguous, flag it for clarification

Extract data into the following structure:
- demographics: age, gender, caste_category, religion
- socioeconomic: annual_income, occupation, education_level, family_size
- location: state, district, block, village, area_type
- special_status: disability_status, bpl_card_holder, farmer_status, land_ownership
- family_composition: marital_status, num_children, children_ages

Return JSON matching the CitizenProfile schema.
If any field is uncertain, set "confidence" to "low" for that field.
```

**User Prompt Template**:
```
Conversation history:
{conversation_messages}

Current partial profile:
{existing_profile_json}

Extract updated profile information from the conversation.
Identify any missing required fields: {required_fields}

Return:
1. Updated profile JSON
2. List of missing fields
3. Suggested clarifying questions (if needed)
```

**Example Interaction**:

User: "मैं 65 साल का किसान हूं, मेरे पास 2 एकड़ जमीन है"
(Translation: "I am a 65-year-old farmer, I have 2 acres of land")

LLM Response:
```json
{
  "profile": {
    "demographics": {
      "age": 65,
      "gender": null,
      "caste_category": null
    },
    "socioeconomic": {
      "occupation": "Farmer",
      "annual_income": null,
      "family_size": null
    },
    "location": {
      "state": null,
      "district": null
    },
    "special_status": {
      "farmer_status": true,
      "land_ownership_acres": 2.0
    }
  },
  "missing_fields": ["gender", "annual_income", "state", "district", "caste_category"],
  "clarifying_questions": [
    "आपकी वार्षिक आय कितनी है? (What is your annual income?)",
    "आप किस राज्य में रहते हैं? (Which state do you live in?)"
  ],
  "confidence": {
    "age": "high",
    "occupation": "high",
    "land_ownership_acres": "high"
  }
}
```

### LLM Configuration

**Model Selection**:
- Primary: OpenAI GPT-4 (for structured output via function calling)
- Fallback: Anthropic Claude 3 (for reliability)
- Local option: Llama 3 70B (for offline/privacy-sensitive deployments)

**Parameters**:
```python
{
    "model": "gpt-4",
    "temperature": 0.1,  # Low temperature for factual extraction
    "max_tokens": 1000,
    "top_p": 0.95,
    "frequency_penalty": 0.0,
    "presence_penalty": 0.0,
    "functions": [PROFILE_EXTRACTION_SCHEMA],
    "function_call": {"name": "extract_profile"}
}
```

**Retry Logic**:
```python
def extract_with_retry(conversation: List[str], max_retries: int = 3) -> ProfileExtractionResult:
    for attempt in range(max_retries):
        try:
            result = llm_client.extract(conversation)
            
            # Validate result
            if validate_profile_schema(result):
                return result
            else:
                logger.warning(f"Invalid schema on attempt {attempt + 1}")
        
        except Exception as e:
            logger.error(f"Extraction failed on attempt {attempt + 1}: {e}")
            
            if attempt == max_retries - 1:
                # Final fallback: return empty profile and trigger form-based input
                return ProfileExtractionResult(
                    profile={},
                    missing_fields=ALL_REQUIRED_FIELDS,
                    fallback_to_form=True
                )
    
    return None
```

### Guardrails

1. **Output Validation**: Validate LLM output against JSON schema before using
2. **Confidence Thresholds**: Flag low-confidence extractions for human review
3. **Contradiction Detection**: Check for logical inconsistencies (e.g., age < 18 but married)
4. **PII Redaction**: Redact Aadhaar numbers, phone numbers from LLM prompts
5. **Rate Limiting**: Limit LLM calls to prevent abuse (max 10 per session)


## Knowledge Base Strategy

### Scheme Data Storage

**Database**: SQLite for MVP (PostgreSQL for production)

**Schema Design**:
```sql
-- Main schemes table
CREATE TABLE schemes (
    id TEXT PRIMARY KEY,
    name_en TEXT NOT NULL,
    name_hi TEXT,
    name_regional TEXT,
    category TEXT NOT NULL,
    administering_dept TEXT,
    effective_date DATE NOT NULL,
    expiry_date DATE,
    eligibility_rules JSON NOT NULL,
    benefit_formula JSON NOT NULL,
    required_documents JSON NOT NULL,
    application_process JSON,
    geographic_scope TEXT DEFAULT 'national',
    target_states JSON,
    is_active BOOLEAN DEFAULT TRUE,
    version INTEGER DEFAULT 1,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by TEXT,
    updated_by TEXT
);

-- Version history for audit trail
CREATE TABLE scheme_versions (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    scheme_id TEXT NOT NULL,
    version INTEGER NOT NULL,
    rules_snapshot JSON NOT NULL,
    change_description TEXT,
    changed_by TEXT NOT NULL,
    changed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (scheme_id) REFERENCES schemes(id)
);

-- Scheme categories for filtering
CREATE TABLE scheme_categories (
    id TEXT PRIMARY KEY,
    name_en TEXT NOT NULL,
    name_hi TEXT,
    description TEXT
);

-- Evaluation logs for analytics
CREATE TABLE evaluation_logs (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    session_id TEXT NOT NULL,
    profile_hash TEXT NOT NULL,
    schemes_evaluated INTEGER,
    eligible_schemes INTEGER,
    evaluated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    evaluation_time_ms INTEGER
);

-- Indexes for performance
CREATE INDEX idx_schemes_category ON schemes(category);
CREATE INDEX idx_schemes_state ON schemes(target_states);
CREATE INDEX idx_schemes_active ON schemes(is_active);
CREATE INDEX idx_evaluation_logs_session ON evaluation_logs(session_id);
```

### Scheme Data Updates

**Update Workflow**:
1. Admin submits scheme update via admin interface
2. System validates rule syntax and schema
3. System creates new version entry in `scheme_versions`
4. System updates main `schemes` table with new version number
5. System invalidates cache for updated scheme
6. System logs change with admin user ID and timestamp

**Versioning Strategy**:
- Semantic versioning: `major.minor.patch`
- Major: Breaking changes to eligibility rules
- Minor: New documents or benefit formula changes
- Patch: Typo fixes, translation updates

**Example Version Update**:
```python
def update_scheme(scheme_id: str, updates: dict, admin_user: str) -> bool:
    # Get current scheme
    current_scheme = db.get_scheme(scheme_id)
    
    # Create version snapshot
    version_snapshot = {
        "scheme_id": scheme_id,
        "version": current_scheme["version"],
        "rules_snapshot": current_scheme["eligibility_rules"],
        "changed_by": admin_user,
        "changed_at": datetime.now()
    }
    db.insert_scheme_version(version_snapshot)
    
    # Update scheme with new version
    new_version = current_scheme["version"] + 1
    updates["version"] = new_version
    updates["updated_at"] = datetime.now()
    updates["updated_by"] = admin_user
    
    db.update_scheme(scheme_id, updates)
    
    # Invalidate cache
    cache.delete(f"scheme:{scheme_id}")
    
    return True
```

### Data Sources

**Initial Data Collection**:
1. Government scheme portals (myscheme.gov.in, state welfare websites)
2. Official scheme guidelines (PDF documents)
3. Manual data entry by domain experts
4. Crowdsourced updates from NGO partners

**Data Quality Assurance**:
- Manual review of all scheme entries
- Cross-verification with official sources
- Periodic audits (quarterly)
- User feedback mechanism for reporting errors

### Caching Strategy

**Multi-Level Cache**:

1. **In-Memory Cache** (Redis):
   - Cache frequently accessed schemes (top 50)
   - TTL: 1 hour
   - Invalidate on scheme update

2. **Local File Cache** (for offline mode):
   - Export schemes to JSON files
   - Update daily or on-demand
   - Store in application directory

3. **Browser Cache** (for web clients):
   - Cache scheme list and metadata
   - Use service workers for offline access
   - Update on app version change

**Cache Implementation**:
```python
import redis
import json
from functools import wraps

redis_client = redis.Redis(host='localhost', port=6379, db=0)

def cached_scheme(ttl: int = 3600):
    def decorator(func):
        @wraps(func)
        def wrapper(scheme_id: str):
            cache_key = f"scheme:{scheme_id}"
            
            # Try cache first
            cached = redis_client.get(cache_key)
            if cached:
                return json.loads(cached)
            
            # Cache miss - fetch from DB
            result = func(scheme_id)
            
            # Store in cache
            redis_client.setex(
                cache_key,
                ttl,
                json.dumps(result)
            )
            
            return result
        return wrapper
    return decorator

@cached_scheme(ttl=3600)
def get_scheme(scheme_id: str) -> dict:
    return db.query("SELECT * FROM schemes WHERE id = ?", [scheme_id])
```

### Offline Data Sync

**Sync Process**:
1. On app startup, check last sync timestamp
2. If > 24 hours old, fetch scheme updates from server
3. Download updated schemes as JSON bundle
4. Store in local SQLite database
5. Update last sync timestamp

**Offline Bundle Format**:
```json
{
  "bundle_version": "2024-01-15",
  "schemes_count": 50,
  "last_updated": "2024-01-15T00:00:00Z",
  "schemes": [
    {
      "scheme_id": "karnataka_old_age_pension",
      "version": 2,
      "data": { /* full scheme object */ }
    }
  ]
}
```


## API Endpoints

### Session Management

**POST /api/session/start**
```
Request:
{
  "language": "hi",
  "user_type": "citizen"  // or "kiosk_operator"
}

Response:
{
  "session_id": "uuid-v4",
  "token": "jwt-token",
  "expires_at": "2024-01-15T12:00:00Z"
}
```

**GET /api/session/{session_id}**
```
Response:
{
  "session_id": "uuid-v4",
  "profile": { /* partial or complete profile */ },
  "conversation_history": [ /* messages */ ],
  "created_at": "2024-01-15T10:00:00Z",
  "last_activity": "2024-01-15T10:30:00Z"
}
```

### Conversation & Profile Extraction

**POST /api/conversation/message**
```
Request:
{
  "session_id": "uuid-v4",
  "message": "मैं 65 साल का किसान हूं",
  "language": "hi"
}

Response:
{
  "extracted_profile": {
    "demographics": {"age": 65},
    "socioeconomic": {"occupation": "Farmer"}
  },
  "missing_fields": ["income", "state", "district"],
  "clarifying_question": "आपकी वार्षिक आय कितनी है?",
  "profile_completeness": 0.35
}
```

**POST /api/profile/update**
```
Request:
{
  "session_id": "uuid-v4",
  "profile_updates": {
    "socioeconomic": {
      "annual_income": 45000
    }
  }
}

Response:
{
  "updated_profile": { /* full profile */ },
  "profile_completeness": 0.65,
  "ready_for_evaluation": false
}
```

### Eligibility Evaluation

**POST /api/eligibility/evaluate**
```
Request:
{
  "session_id": "uuid-v4",
  "profile": { /* complete profile */ },
  "scheme_filters": {
    "category": "pension",
    "state": "Karnataka"
  }
}

Response:
{
  "evaluation_id": "uuid-v4",
  "schemes_evaluated": 15,
  "results": [
    {
      "scheme_id": "karnataka_old_age_pension",
      "scheme_name": "Karnataka Old Age Pension",
      "eligible": true,
      "benefit": {
        "amount": 1500,
        "currency": "INR",
        "frequency": "monthly"
      },
      "explanation": {
        "summary": "You are eligible",
        "reasons": [ /* matched rules */ ]
      }
    }
  ],
  "summary": {
    "total_eligible": 3,
    "total_potential_benefit_annual": 45000
  }
}
```

**GET /api/eligibility/{evaluation_id}**
```
Response:
{
  "evaluation_id": "uuid-v4",
  "results": [ /* eligibility results */ ],
  "evaluated_at": "2024-01-15T10:40:00Z"
}
```

### Task Table Generation

**POST /api/task-table/generate**
```
Request:
{
  "session_id": "uuid-v4",
  "scheme_id": "karnataka_old_age_pension",
  "profile": { /* citizen profile */ },
  "language": "hi"
}

Response:
{
  "task_table_id": "uuid-v4",
  "scheme_name": "Karnataka Old Age Pension",
  "tasks": [
    {
      "step_number": 1,
      "title": "Gather Age Proof",
      "documents": [ /* document details */ ]
    }
  ],
  "summary": {
    "total_steps": 4,
    "estimated_total_time": "10-20 days",
    "estimated_total_cost": "₹80"
  }
}
```

**GET /api/task-table/{task_table_id}/pdf**
```
Response: PDF file (application/pdf)
```

### Scheme Management

**GET /api/schemes/list**
```
Request Query Params:
?category=pension&state=Karnataka&active=true

Response:
{
  "schemes": [
    {
      "scheme_id": "karnataka_old_age_pension",
      "name": "Karnataka Old Age Pension",
      "category": "pension",
      "benefit_range": "₹1,500 - ₹2,000 per month"
    }
  ],
  "total": 15,
  "page": 1,
  "per_page": 20
}
```

**GET /api/schemes/{scheme_id}**
```
Response:
{
  "scheme_id": "karnataka_old_age_pension",
  "name": "Karnataka Old Age Pension",
  "eligibility_rules": [ /* rules */ ],
  "benefit_formula": { /* formula */ },
  "required_documents": [ /* documents */ ]
}
```

### Admin Endpoints (Authenticated)

**POST /api/admin/scheme/create**
```
Request:
{
  "scheme_id": "new_scheme_id",
  "name_en": "New Scheme Name",
  "category": "subsidy",
  "eligibility_rules": [ /* rules */ ],
  "benefit_formula": { /* formula */ },
  "required_documents": [ /* documents */ ]
}

Response:
{
  "scheme_id": "new_scheme_id",
  "version": 1,
  "created_at": "2024-01-15T11:00:00Z"
}
```

**PUT /api/admin/scheme/{scheme_id}**
```
Request:
{
  "eligibility_rules": [ /* updated rules */ ],
  "change_description": "Updated income threshold"
}

Response:
{
  "scheme_id": "scheme_id",
  "version": 2,
  "updated_at": "2024-01-15T11:05:00Z"
}
```

**GET /api/admin/analytics/usage**
```
Response:
{
  "total_sessions": 1250,
  "total_evaluations": 3500,
  "top_schemes": [
    {
      "scheme_id": "karnataka_old_age_pension",
      "evaluations": 450,
      "eligibility_rate": 0.65
    }
  ],
  "date_range": "2024-01-01 to 2024-01-15"
}
```

### What-If Analysis

**POST /api/eligibility/what-if**
```
Request:
{
  "session_id": "uuid-v4",
  "base_profile": { /* current profile */ },
  "modifications": {
    "socioeconomic.annual_income": 150000
  }
}

Response:
{
  "comparison": {
    "before": {
      "eligible_schemes": 3,
      "total_benefit_annual": 45000,
      "schemes": [ /* scheme list */ ]
    },
    "after": {
      "eligible_schemes": 1,
      "total_benefit_annual": 15000,
      "schemes": [ /* scheme list */ ]
    },
    "changes": {
      "schemes_lost": ["karnataka_old_age_pension"],
      "schemes_gained": [],
      "benefit_change": -30000
    }
  }
}
```

### Error Responses

All endpoints return standard error format:
```json
{
  "error": {
    "code": "INVALID_PROFILE",
    "message": "Profile is missing required fields",
    "details": {
      "missing_fields": ["age", "state"]
    }
  }
}
```

**Error Codes**:
- `INVALID_SESSION`: Session not found or expired
- `INVALID_PROFILE`: Profile validation failed
- `INCOMPLETE_PROFILE`: Profile missing required fields
- `SCHEME_NOT_FOUND`: Scheme ID does not exist
- `EVALUATION_FAILED`: Rule engine error
- `LLM_SERVICE_ERROR`: LLM extraction failed
- `RATE_LIMIT_EXCEEDED`: Too many requests


## Failure Handling

### Incomplete User Answers

**Problem**: User provides partial information or skips questions

**Handling Strategy**:
1. **Progressive Disclosure**: Ask only essential questions first
2. **Smart Defaults**: Use reasonable defaults for non-critical fields
3. **Partial Evaluation**: Evaluate schemes that don't require missing fields
4. **Prioritized Questions**: Ask questions based on scheme requirements

**Implementation**:
```python
def handle_incomplete_profile(profile: dict, schemes: List[dict]) -> dict:
    # Identify which schemes can be evaluated with current profile
    evaluable_schemes = []
    missing_fields_by_scheme = {}
    
    for scheme in schemes:
        required_fields = extract_required_fields(scheme.eligibility_rules)
        missing = [f for f in required_fields if not has_value(profile, f)]
        
        if not missing:
            evaluable_schemes.append(scheme)
        else:
            missing_fields_by_scheme[scheme.id] = missing
    
    # Evaluate schemes with complete data
    results = rule_engine.evaluate_schemes(profile, evaluable_schemes)
    
    # Suggest next question based on most impactful missing field
    next_question = prioritize_question(missing_fields_by_scheme)
    
    return {
        "partial_results": results,
        "schemes_evaluated": len(evaluable_schemes),
        "schemes_pending": len(schemes) - len(evaluable_schemes),
        "suggested_question": next_question,
        "can_proceed": len(evaluable_schemes) > 0
    }
```

### Conflicting Data

**Problem**: User provides contradictory information (e.g., "I'm 25 years old" then "I retired 10 years ago")

**Handling Strategy**:
1. **Conflict Detection**: Flag logical inconsistencies
2. **Clarification Request**: Ask user to resolve conflict
3. **Timestamp Tracking**: Use most recent information
4. **Confidence Scoring**: Lower confidence for conflicting fields

**Implementation**:
```python
def detect_conflicts(old_profile: dict, new_profile: dict) -> List[Conflict]:
    conflicts = []
    
    # Age vs retirement conflict
    if new_profile.get("age") < 50 and new_profile.get("occupation") == "Retired":
        conflicts.append(Conflict(
            field="occupation",
            reason="Age (25) is too young for retirement",
            suggestion="Please confirm your occupation"
        ))
    
    # Income vs BPL card conflict
    if new_profile.get("annual_income") > 100000 and new_profile.get("bpl_card_holder"):
        conflicts.append(Conflict(
            field="bpl_card_holder",
            reason="Income (₹1,50,000) exceeds BPL threshold",
            suggestion="Please confirm if you have a BPL card"
        ))
    
    # Direct contradiction
    if old_profile.get("age") and new_profile.get("age"):
        if abs(old_profile["age"] - new_profile["age"]) > 1:
            conflicts.append(Conflict(
                field="age",
                reason=f"Previously stated age was {old_profile['age']}, now {new_profile['age']}",
                suggestion="Please confirm your correct age"
            ))
    
    return conflicts
```

**User Experience**:
```
System: "You mentioned you are 25 years old, but also said you are retired. 
         Retirement typically happens after age 60. Can you clarify your current occupation?"

User: "Sorry, I meant I am a daily wage laborer, not retired"

System: "Thank you for clarifying. I've updated your occupation to daily wage laborer."
```

### Ambiguous Eligibility

**Problem**: Scheme rules are unclear or subject to interpretation

**Handling Strategy**:
1. **Flag for Human Review**: Mark ambiguous cases
2. **Conservative Evaluation**: When in doubt, mark as "Needs Verification"
3. **Provide Context**: Show user the ambiguous rule and suggest contacting scheme office
4. **Document Ambiguity**: Log ambiguous cases for scheme rule improvement

**Implementation**:
```python
def evaluate_with_ambiguity_detection(profile: dict, scheme: dict) -> EligibilityResult:
    result = rule_engine.evaluate_scheme(profile, scheme)
    
    # Check for ambiguous conditions
    ambiguities = []
    
    for rule in scheme.eligibility_rules:
        # Example: "reasonable income" is ambiguous
        if "reasonable" in rule.expression or "adequate" in rule.expression:
            ambiguities.append(AmbiguousRule(
                rule_id=rule.rule_id,
                reason="Rule contains subjective term",
                recommendation="Contact scheme office for clarification"
            ))
        
        # Example: Missing profile data for critical field
        required_field = extract_field_from_rule(rule.expression)
        if not has_value(profile, required_field):
            ambiguities.append(AmbiguousRule(
                rule_id=rule.rule_id,
                reason=f"Missing data for {required_field}",
                recommendation="Provide this information for accurate evaluation"
            ))
    
    if ambiguities:
        result.status = "NEEDS_VERIFICATION"
        result.ambiguities = ambiguities
        result.disclaimer = "This evaluation is preliminary. Please verify with scheme office."
    
    return result
```

**User Experience**:
```
Scheme: Karnataka Farmer Subsidy
Status: ⚠️ Needs Verification

Preliminary Assessment: Likely Eligible

Ambiguous Criteria:
• Rule: "Farmer must have adequate land for cultivation"
  Issue: "Adequate" is not precisely defined
  Your Data: 2.5 acres
  Recommendation: Contact Karnataka Agriculture Department to confirm if 2.5 acres qualifies

Next Steps:
1. Contact: Karnataka Agriculture Department, Helpline: 1800-XXX-XXXX
2. Ask: "Does 2.5 acres qualify as adequate land for the Farmer Subsidy scheme?"
3. If confirmed, proceed with application
```

### LLM Service Failures

**Problem**: OpenAI/Anthropic API is down or rate-limited

**Handling Strategy**:
1. **Retry with Exponential Backoff**: Retry failed requests
2. **Fallback to Alternative LLM**: Switch to backup provider
3. **Form-Based Input**: Fall back to structured form if LLM unavailable
4. **Cached Responses**: Use cached extraction for similar inputs

**Implementation**:
```python
class LLMServiceWithFallback:
    def __init__(self):
        self.primary = OpenAIClient()
        self.fallback = AnthropicClient()
        self.form_fallback = FormBasedExtractor()
    
    def extract_profile(self, conversation: List[str]) -> ProfileExtractionResult:
        # Try primary LLM
        try:
            return self._extract_with_retry(self.primary, conversation, max_retries=3)
        except Exception as e:
            logger.warning(f"Primary LLM failed: {e}")
        
        # Try fallback LLM
        try:
            return self._extract_with_retry(self.fallback, conversation, max_retries=2)
        except Exception as e:
            logger.error(f"Fallback LLM failed: {e}")
        
        # Final fallback: form-based input
        return ProfileExtractionResult(
            profile={},
            missing_fields=ALL_REQUIRED_FIELDS,
            fallback_to_form=True,
            message="We're experiencing technical difficulties. Please use the form below."
        )
    
    def _extract_with_retry(self, client, conversation, max_retries):
        for attempt in range(max_retries):
            try:
                return client.extract(conversation)
            except RateLimitError:
                wait_time = 2 ** attempt  # Exponential backoff
                time.sleep(wait_time)
            except Exception as e:
                if attempt == max_retries - 1:
                    raise
        return None
```

### Database Failures

**Problem**: SQLite database is corrupted or inaccessible

**Handling Strategy**:
1. **Read-Only Mode**: Continue with cached data
2. **Backup Restoration**: Restore from latest backup
3. **Graceful Degradation**: Disable write operations, allow read-only access

**Implementation**:
```python
class DatabaseWithFailover:
    def __init__(self):
        self.primary_db = "sahayak.db"
        self.backup_db = "sahayak_backup.db"
        self.read_only_mode = False
    
    def get_scheme(self, scheme_id: str) -> dict:
        try:
            return self._query_primary(scheme_id)
        except Exception as e:
            logger.error(f"Primary DB failed: {e}")
            return self._query_backup(scheme_id)
    
    def update_scheme(self, scheme_id: str, updates: dict) -> bool:
        if self.read_only_mode:
            raise ReadOnlyModeError("Database is in read-only mode")
        
        try:
            return self._update_primary(scheme_id, updates)
        except Exception as e:
            logger.error(f"Write failed: {e}")
            self.read_only_mode = True
            raise
```

### Network Failures (Offline Mode)

**Problem**: No internet connectivity

**Handling Strategy**:
1. **Local Scheme Cache**: Use locally cached schemes
2. **Offline Evaluation**: Run rule engine locally
3. **Queue Sync**: Queue profile data for sync when online
4. **Offline Indicator**: Show clear offline mode indicator

**Implementation**:
```python
class OfflineModeHandler:
    def __init__(self):
        self.cache_dir = "./offline_cache"
        self.sync_queue = []
    
    def is_online(self) -> bool:
        try:
            requests.get("https://api.sahayak.gov.in/health", timeout=2)
            return True
        except:
            return False
    
    def evaluate_offline(self, profile: dict) -> EligibilityResult:
        # Load cached schemes
        cached_schemes = self._load_cached_schemes()
        
        # Evaluate locally
        results = rule_engine.evaluate_schemes(profile, cached_schemes)
        
        # Queue for sync
        self.sync_queue.append({
            "profile_hash": hash_profile(profile),
            "results": results,
            "timestamp": datetime.now()
        })
        
        return EligibilityResult(
            results=results,
            offline_mode=True,
            cache_age=self._get_cache_age(),
            disclaimer="Evaluated using cached data. Results may not reflect latest scheme updates."
        )
    
    def sync_when_online(self):
        if self.is_online():
            for item in self.sync_queue:
                try:
                    api_client.log_evaluation(item)
                except:
                    pass  # Keep in queue for next sync
            self.sync_queue.clear()
```


## Deployment Plan

### Hackathon MVP Stack

**Technology Choices**:
- **Backend**: FastAPI (Python 3.11+)
- **Database**: SQLite (single file, no setup required)
- **LLM**: OpenAI GPT-4 API (or Anthropic Claude)
- **Frontend**: React + Vite (or simple HTML/JS)
- **Hosting**: Render.com or Railway.app (free tier)
- **Cache**: In-memory dict (upgrade to Redis later)

**Why This Stack**:
- FastAPI: Fast development, automatic API docs, async support
- SQLite: Zero configuration, portable, sufficient for MVP
- OpenAI API: Reliable, good structured output support
- Render/Railway: One-click deploy, free tier, no DevOps needed

### Project Structure

```
sahayak/
├── backend/
│   ├── app/
│   │   ├── __init__.py
│   │   ├── main.py                 # FastAPI app entry point
│   │   ├── config.py               # Configuration
│   │   ├── models.py               # Pydantic models
│   │   ├── database.py             # SQLite connection
│   │   ├── api/
│   │   │   ├── __init__.py
│   │   │   ├── session.py          # Session endpoints
│   │   │   ├── conversation.py     # Conversation endpoints
│   │   │   ├── eligibility.py      # Eligibility endpoints
│   │   │   ├── task_table.py       # Task table endpoints
│   │   │   └── admin.py            # Admin endpoints
│   │   ├── services/
│   │   │   ├── __init__.py
│   │   │   ├── profile_extractor.py
│   │   │   ├── rule_engine.py
│   │   │   ├── benefit_calculator.py
│   │   │   ├── task_generator.py
│   │   │   └── explainer.py
│   │   └── utils/
│   │       ├── __init__.py
│   │       ├── validation.py
│   │       └── translation.py
│   ├── data/
│   │   ├── sahayak.db              # SQLite database
│   │   ├── schemes.json            # Initial scheme data
│   │   └── translations.json       # Translation strings
│   ├── tests/
│   │   ├── test_rule_engine.py
│   │   ├── test_profile_extractor.py
│   │   └── test_api.py
│   ├── requirements.txt
│   └── README.md
├── frontend/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── components/
│   │   │   ├── ConversationInterface.jsx
│   │   │   ├── EligibilityResults.jsx
│   │   │   └── TaskTable.jsx
│   │   └── api/
│   │       └── client.js
│   ├── public/
│   ├── package.json
│   └── vite.config.js
├── scripts/
│   ├── seed_schemes.py             # Load initial scheme data
│   └── export_offline_bundle.py    # Generate offline cache
├── docker-compose.yml              # For local development
└── README.md
```

### Deployment Steps

**1. Local Development Setup**:
```bash
# Backend
cd backend
python -m venv venv
source venv/bin/activate  # or venv\Scripts\activate on Windows
pip install -r requirements.txt

# Initialize database
python scripts/seed_schemes.py

# Run server
uvicorn app.main:app --reload --port 8000

# Frontend
cd frontend
npm install
npm run dev
```

**2. Environment Variables**:
```bash
# .env file
OPENAI_API_KEY=sk-...
DATABASE_URL=sqlite:///./data/sahayak.db
SECRET_KEY=your-secret-key-here
ENVIRONMENT=development
CORS_ORIGINS=http://localhost:3000,http://localhost:5173
```

**3. Deploy to Render.com**:
```yaml
# render.yaml
services:
  - type: web
    name: sahayak-api
    env: python
    buildCommand: pip install -r requirements.txt
    startCommand: uvicorn app.main:app --host 0.0.0.0 --port $PORT
    envVars:
      - key: OPENAI_API_KEY
        sync: false
      - key: DATABASE_URL
        value: sqlite:///./data/sahayak.db
      - key: PYTHON_VERSION
        value: 3.11.0
```

**4. Frontend Deployment** (Vercel/Netlify):
```bash
# Build frontend
cd frontend
npm run build

# Deploy to Vercel
vercel --prod

# Or deploy to Netlify
netlify deploy --prod --dir=dist
```

### Database Initialization

```python
# scripts/seed_schemes.py
import sqlite3
import json

def init_database():
    conn = sqlite3.connect('data/sahayak.db')
    cursor = conn.cursor()
    
    # Create tables
    cursor.execute('''
        CREATE TABLE IF NOT EXISTS schemes (
            id TEXT PRIMARY KEY,
            name_en TEXT NOT NULL,
            name_hi TEXT,
            category TEXT NOT NULL,
            eligibility_rules JSON NOT NULL,
            benefit_formula JSON NOT NULL,
            required_documents JSON NOT NULL,
            is_active BOOLEAN DEFAULT TRUE,
            version INTEGER DEFAULT 1,
            created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
        )
    ''')
    
    # Load initial schemes
    with open('data/schemes.json', 'r') as f:
        schemes = json.load(f)
    
    for scheme in schemes:
        cursor.execute('''
            INSERT INTO schemes (id, name_en, name_hi, category, 
                                eligibility_rules, benefit_formula, required_documents)
            VALUES (?, ?, ?, ?, ?, ?, ?)
        ''', (
            scheme['scheme_id'],
            scheme['metadata']['name']['en'],
            scheme['metadata']['name']['hi'],
            scheme['metadata']['category'],
            json.dumps(scheme['eligibility_rules']),
            json.dumps(scheme['benefit_formula']),
            json.dumps(scheme['required_documents'])
        ))
    
    conn.commit()
    conn.close()
    print(f"Initialized database with {len(schemes)} schemes")

if __name__ == "__main__":
    init_database()
```

### Monitoring & Logging

**Logging Configuration**:
```python
# app/config.py
import logging

logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
    handlers=[
        logging.FileHandler('logs/sahayak.log'),
        logging.StreamHandler()
    ]
)

logger = logging.getLogger('sahayak')
```

**Key Metrics to Track**:
- API response times
- LLM extraction success rate
- Eligibility evaluation count per scheme
- Session completion rate
- Error rates by endpoint

**Simple Monitoring**:
```python
# app/middleware.py
from fastapi import Request
import time

@app.middleware("http")
async def log_requests(request: Request, call_next):
    start_time = time.time()
    
    response = await call_next(request)
    
    duration = time.time() - start_time
    logger.info(f"{request.method} {request.url.path} - {response.status_code} - {duration:.2f}s")
    
    return response
```

### Cost Estimation (MVP)

**Monthly Costs**:
- Hosting (Render.com): $0 (free tier, 750 hours/month)
- OpenAI API: ~$50-100 (assuming 1000 sessions, 3 LLM calls per session)
- Domain: $12/year
- Total: ~$50-100/month

**Scaling Costs** (1000 users/day):
- Hosting: $25/month (Render Pro)
- OpenAI API: $500-1000/month
- Redis Cache: $15/month
- Total: ~$540-1040/month


## Security & Privacy

### Data Protection Principles

1. **Minimal Data Collection**: Collect only data required for eligibility evaluation
2. **No Permanent Storage**: Delete profile data after session ends (unless user opts to save)
3. **No Aadhaar Storage**: Never store Aadhaar numbers in database
4. **Encryption at Rest**: Encrypt saved profiles using AES-256
5. **Encryption in Transit**: Use HTTPS for all API communication

### PII Handling

**Prohibited Data**:
- Aadhaar numbers (12-digit ID)
- Phone numbers (except for contact purposes, with consent)
- Bank account numbers
- Biometric data
- Exact addresses (store only village/district level)

**Data Anonymization**:
```python
def anonymize_profile_for_logging(profile: dict) -> dict:
    """Remove PII before logging"""
    anonymized = profile.copy()
    
    # Remove exact location
    if 'location' in anonymized:
        anonymized['location'] = {
            'state': profile['location']['state'],
            'district': profile['location']['district'],
            # Remove village/block
        }
    
    # Hash any identifiers
    if 'profile_id' in anonymized:
        anonymized['profile_id'] = hashlib.sha256(
            anonymized['profile_id'].encode()
        ).hexdigest()[:16]
    
    return anonymized
```

### Session Security

**JWT Token Configuration**:
```python
from jose import jwt
from datetime import datetime, timedelta

SECRET_KEY = os.getenv("SECRET_KEY")
ALGORITHM = "HS256"
ACCESS_TOKEN_EXPIRE_MINUTES = 60

def create_session_token(session_id: str) -> str:
    expire = datetime.utcnow() + timedelta(minutes=ACCESS_TOKEN_EXPIRE_MINUTES)
    
    payload = {
        "session_id": session_id,
        "exp": expire,
        "iat": datetime.utcnow()
    }
    
    return jwt.encode(payload, SECRET_KEY, algorithm=ALGORITHM)

def verify_session_token(token: str) -> str:
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        return payload["session_id"]
    except jwt.ExpiredSignatureError:
        raise HTTPException(status_code=401, detail="Session expired")
    except jwt.JWTError:
        raise HTTPException(status_code=401, detail="Invalid session")
```

### Data Retention Policy

**Session Data**:
- Active sessions: Retained for 24 hours
- Expired sessions: Deleted after 7 days
- Saved profiles (with consent): Retained for 90 days, then deleted

**Evaluation Logs**:
- Anonymized logs: Retained for 1 year (for analytics)
- Full logs with PII: Deleted after 30 days

**Scheme Data**:
- Active schemes: Retained indefinitely
- Inactive schemes: Archived, not deleted (for audit trail)

**Implementation**:
```python
# Scheduled cleanup job
def cleanup_expired_data():
    conn = sqlite3.connect('data/sahayak.db')
    cursor = conn.cursor()
    
    # Delete expired sessions
    cursor.execute('''
        DELETE FROM sessions 
        WHERE last_activity < datetime('now', '-7 days')
    ''')
    
    # Delete old saved profiles
    cursor.execute('''
        DELETE FROM saved_profiles 
        WHERE created_at < datetime('now', '-90 days')
    ''')
    
    # Anonymize old evaluation logs
    cursor.execute('''
        UPDATE evaluation_logs 
        SET profile_hash = substr(profile_hash, 1, 16)
        WHERE evaluated_at < datetime('now', '-30 days')
    ''')
    
    conn.commit()
    conn.close()

# Run daily via cron or scheduler
```

### API Security

**Rate Limiting**:
```python
from slowapi import Limiter, _rate_limit_exceeded_handler
from slowapi.util import get_remote_address

limiter = Limiter(key_func=get_remote_address)
app.state.limiter = limiter
app.add_exception_handler(RateLimitExceeded, _rate_limit_exceeded_handler)

@app.post("/api/conversation/message")
@limiter.limit("10/minute")
async def submit_message(request: Request, message: MessageRequest):
    # Handle message
    pass
```

**Input Validation**:
```python
from pydantic import BaseModel, validator, Field

class ProfileUpdate(BaseModel):
    age: int = Field(ge=0, le=120)
    annual_income: int = Field(ge=0, le=100000000)
    family_size: int = Field(ge=1, le=50)
    
    @validator('age')
    def validate_age(cls, v):
        if v < 0 or v > 120:
            raise ValueError('Age must be between 0 and 120')
        return v
    
    @validator('annual_income')
    def validate_income(cls, v):
        if v < 0:
            raise ValueError('Income cannot be negative')
        return v
```

**CORS Configuration**:
```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=os.getenv("CORS_ORIGINS", "").split(","),
    allow_credentials=True,
    allow_methods=["GET", "POST", "PUT", "DELETE"],
    allow_headers=["*"],
)
```

### Compliance & Disclaimers

**User Consent**:
```
Before using Sahayak, users must agree to:

1. Data Usage: Your information will be used only for eligibility evaluation
2. No Guarantees: Eligibility results are preliminary and subject to official verification
3. Data Retention: Your data will be deleted after session ends (unless you choose to save)
4. Third-Party Services: We use AI services (OpenAI) for profile extraction
5. No Legal Advice: This system provides guidance only, not legal advice
```

**Disclaimer Display**:
```
⚠️ Important Disclaimer

Sahayak provides preliminary eligibility guidance only. 

• Final eligibility is determined by government authorities
• Benefit amounts are estimates based on scheme guidelines
• Application approval is not guaranteed
• Always verify information with official scheme offices

This is not legal advice. For official information, contact:
[Scheme Department] at [Helpline Number]
```

### Audit Trail

**What to Log**:
- Session creation and termination
- Profile updates (without PII)
- Eligibility evaluations (anonymized)
- Scheme rule changes (full audit)
- Admin actions (full audit)

**What NOT to Log**:
- Raw conversation text (contains PII)
- Aadhaar numbers
- Bank account details
- Exact addresses

**Audit Log Format**:
```json
{
  "timestamp": "2024-01-15T10:30:00Z",
  "event_type": "ELIGIBILITY_EVALUATION",
  "session_id_hash": "abc123...",
  "profile_hash": "def456...",
  "schemes_evaluated": 15,
  "eligible_schemes": 3,
  "user_agent": "Mozilla/5.0...",
  "ip_address_hash": "ghi789..."
}
```


## Future Scalability

### Multi-State Expansion

**Current State**: MVP supports 1-2 states (e.g., Karnataka, Tamil Nadu)

**Expansion Strategy**:

1. **State-Specific Scheme Modules**:
```python
# State-specific scheme loaders
class SchemeRegistry:
    def __init__(self):
        self.schemes_by_state = {}
    
    def load_state_schemes(self, state_code: str):
        """Load schemes for a specific state"""
        schemes = self._fetch_schemes_from_db(state_code)
        self.schemes_by_state[state_code] = schemes
    
    def get_applicable_schemes(self, profile: dict) -> List[dict]:
        """Get schemes applicable to user's state"""
        state = profile.get('location', {}).get('state')
        
        # National schemes (apply to all states)
        national_schemes = self.schemes_by_state.get('NATIONAL', [])
        
        # State-specific schemes
        state_schemes = self.schemes_by_state.get(state, [])
        
        return national_schemes + state_schemes
```

2. **Federated Scheme Database**:
- Central database for national schemes
- State-level databases for state-specific schemes
- Sync mechanism to pull state schemes on-demand

3. **State-Specific Rule Variations**:
```json
{
  "scheme_id": "old_age_pension",
  "base_rules": [ /* common rules */ ],
  "state_variations": {
    "Karnataka": {
      "age_threshold": 60,
      "income_limit": 100000,
      "benefit_amount": 1500
    },
    "Tamil Nadu": {
      "age_threshold": 60,
      "income_limit": 120000,
      "benefit_amount": 1000
    }
  }
}
```

### Language Expansion

**Current State**: 10 Indian languages

**Expansion Strategy**:

1. **Translation Pipeline**:
```python
class TranslationService:
    def __init__(self):
        self.translations = self._load_translations()
        self.llm_translator = LLMTranslator()  # For dynamic content
    
    def translate(self, text: str, target_lang: str) -> str:
        # Try static translations first
        if text in self.translations.get(target_lang, {}):
            return self.translations[target_lang][text]
        
        # Fall back to LLM translation for dynamic content
        return self.llm_translator.translate(text, target_lang)
```

2. **Crowdsourced Translations**:
- Community portal for translation contributions
- Review process for quality assurance
- Version control for translation updates

3. **Regional Dialect Support**:
- Detect dialect from user input
- Adapt responses to match dialect
- Store dialect preferences per region

### Performance Optimization

**Current State**: Handles 50 concurrent sessions

**Scaling Strategy**:

1. **Database Migration** (SQLite → PostgreSQL):
```python
# Use SQLAlchemy for database abstraction
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker

# Easy migration path
if os.getenv('ENVIRONMENT') == 'production':
    DATABASE_URL = os.getenv('POSTGRES_URL')
else:
    DATABASE_URL = 'sqlite:///./data/sahayak.db'

engine = create_engine(DATABASE_URL)
SessionLocal = sessionmaker(bind=engine)
```

2. **Caching Layer** (Redis):
```python
import redis
from functools import lru_cache

redis_client = redis.Redis(host='localhost', port=6379)

@lru_cache(maxsize=1000)
def get_scheme_cached(scheme_id: str) -> dict:
    # Check Redis first
    cached = redis_client.get(f"scheme:{scheme_id}")
    if cached:
        return json.loads(cached)
    
    # Fetch from DB and cache
    scheme = db.get_scheme(scheme_id)
    redis_client.setex(
        f"scheme:{scheme_id}",
        3600,  # 1 hour TTL
        json.dumps(scheme)
    )
    return scheme
```

3. **Horizontal Scaling**:
- Stateless API design (session data in database, not memory)
- Load balancer (Nginx or cloud load balancer)
- Multiple API server instances
- Shared Redis cache across instances

4. **Async Processing**:
```python
from fastapi import BackgroundTasks

@app.post("/api/eligibility/evaluate")
async def evaluate_eligibility(
    request: EligibilityRequest,
    background_tasks: BackgroundTasks
):
    # Immediate response
    evaluation_id = generate_evaluation_id()
    
    # Process in background
    background_tasks.add_task(
        process_evaluation,
        evaluation_id,
        request.profile
    )
    
    return {
        "evaluation_id": evaluation_id,
        "status": "processing"
    }
```

### Feature Additions

**Phase 2 Features**:

1. **Application Tracking**:
- Track application status after submission
- Notifications for status updates
- Integration with government portals (if APIs available)

2. **Document Upload & Verification**:
- Upload scanned documents
- Basic document validation (format, size)
- OCR for extracting data from documents

3. **Scheme Recommendations**:
- ML model to recommend schemes based on similar profiles
- "Users like you also applied for..." suggestions

4. **Multi-User Profiles**:
- Family profiles (evaluate eligibility for all family members)
- Household-level benefit optimization

5. **Mobile App**:
- Native Android app for offline-first experience
- Voice input in regional languages
- SMS-based fallback for feature phones

### Data Analytics & Insights

**Analytics Dashboard** (for government officers):

1. **Usage Metrics**:
- Total sessions per day/week/month
- Most queried schemes
- Geographic distribution of users
- Language preferences

2. **Eligibility Insights**:
- Eligibility rates per scheme
- Common reasons for ineligibility
- Near-miss cases (users close to eligibility threshold)

3. **Scheme Effectiveness**:
- Application completion rates
- Time to complete application
- Document availability gaps

**Implementation**:
```python
class AnalyticsService:
    def get_scheme_analytics(self, scheme_id: str, date_range: tuple) -> dict:
        conn = sqlite3.connect('data/sahayak.db')
        cursor = conn.cursor()
        
        cursor.execute('''
            SELECT 
                COUNT(*) as total_evaluations,
                SUM(CASE WHEN eligible = 1 THEN 1 ELSE 0 END) as eligible_count,
                AVG(evaluation_time_ms) as avg_evaluation_time
            FROM evaluation_logs
            WHERE scheme_id = ? 
            AND evaluated_at BETWEEN ? AND ?
        ''', (scheme_id, date_range[0], date_range[1]))
        
        result = cursor.fetchone()
        
        return {
            "total_evaluations": result[0],
            "eligible_count": result[1],
            "eligibility_rate": result[1] / result[0] if result[0] > 0 else 0,
            "avg_evaluation_time_ms": result[2]
        }
```

### Integration Opportunities

**Government Portal Integration**:
- API integration with myscheme.gov.in
- Direct application submission (if APIs available)
- Real-time scheme data sync

**NGO Partner Integration**:
- Bulk profile upload for NGO workers
- Batch evaluation API
- Progress tracking dashboard

**Banking Integration**:
- Verify bank account details
- Direct benefit transfer (DBT) setup assistance

**Aadhaar Integration** (with consent):
- Aadhaar-based authentication
- Auto-fill profile data from Aadhaar
- eKYC for document verification

### Cost Optimization at Scale

**LLM Cost Reduction**:
1. **Prompt Caching**: Cache similar conversation patterns
2. **Smaller Models**: Use GPT-3.5 for simple extractions
3. **Local Models**: Deploy Llama 3 for privacy-sensitive deployments
4. **Batch Processing**: Batch multiple extractions in single API call

**Infrastructure Cost Reduction**:
1. **Auto-scaling**: Scale down during off-peak hours
2. **Spot Instances**: Use spot instances for non-critical workloads
3. **CDN**: Use CDN for static assets
4. **Database Optimization**: Index optimization, query caching

**Estimated Costs at Scale** (10,000 users/day):
- Hosting: $200/month (cloud VPS)
- LLM API: $2,000-3,000/month
- Redis Cache: $50/month
- CDN: $20/month
- Total: ~$2,270-3,270/month (~₹2.3-3.3 per user)


## Correctness Properties

### What Are Correctness Properties?

A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.

In Sahayak, correctness properties ensure that the system behaves correctly across all possible inputs, not just specific test cases. These properties are implemented as property-based tests that generate random inputs and verify universal invariants.

### Property Reflection

After analyzing all acceptance criteria, I identified the following testable properties. I've eliminated redundancy by:
- Combining properties that test the same underlying behavior
- Removing properties that are subsumed by more comprehensive properties
- Focusing on properties that provide unique validation value

### Core System Properties

**Property 1: Profile Extraction Schema Validity**

*For any* conversational input, when the Profile_Extractor processes it, the output SHALL be valid JSON matching the CitizenProfile schema with all required fields present (age, gender, income, caste_category, disability_status, family_size, location, occupation).

**Validates: Requirements 1.2, 1.5**

**Property 2: Profile Extraction Determinism**

*For any* conversational input, extracting the profile multiple times with the same LLM parameters SHALL produce structurally equivalent results (same fields extracted, though values may vary slightly due to LLM non-determinism).

**Validates: Requirements 1.2**

**Property 3: Missing Field Detection**

*For any* profile with incomplete data, the system SHALL identify all missing required fields and generate appropriate clarifying questions.

**Validates: Requirements 1.3**

**Property 4: Contradiction Detection**

*For any* profile containing logical contradictions (e.g., age < 18 AND occupation = "Retired"), the Profile_Extractor SHALL flag the contradiction and request clarification.

**Validates: Requirements 1.4**

**Property 5: Rule Engine Determinism**

*For any* citizen profile and scheme, evaluating eligibility multiple times SHALL produce identical results (eligible/ineligible status and matched/failed rules).

**Validates: Requirements 2.1**

**Property 6: Complete Scheme Evaluation**

*For any* profile evaluation request, the Policy_Rule_Engine SHALL evaluate all active schemes in the database, and the number of schemes in the result SHALL equal the number of active schemes.

**Validates: Requirements 2.2**

**Property 7: Eligibility Result Completeness**

*For any* scheme evaluation result, the result SHALL contain eligibility status (boolean), matched rules (array), and failed rules (array), and if ineligible, failed rules SHALL be non-empty.

**Validates: Requirements 2.3, 2.4**

**Property 8: Evaluation Performance**

*For any* profile with up to 50 fields evaluated against 100 schemes, the Policy_Rule_Engine SHALL complete evaluation within 2000 milliseconds.

**Validates: Requirements 2.5**

**Property 9: Benefit Calculation Validity**

*For any* eligible scheme with a benefit formula, the Benefit_Calculator SHALL produce a numeric benefit amount or a descriptive string for non-monetary benefits, and the result SHALL not be null or empty.

**Validates: Requirements 3.1**

**Property 10: Benefit Amount Formatting**

*For any* calculated monetary benefit amount, the formatted output SHALL match Indian currency notation (₹X,XX,XXX) with proper comma placement.

**Validates: Requirements 3.4**

**Property 11: Variable Benefit Range**

*For any* benefit formula with variable factors (income-based, family-size-based), the Benefit_Calculator SHALL return both minimum and maximum values when the formula produces a range.

**Validates: Requirements 3.3**

**Property 12: Task Table Structure Completeness**

*For any* valid scheme ID, the Task_Table_Generator SHALL produce a task table containing: required documents (array), document sources (strings), submission location (string), estimated timeline (string), and fees (numeric or "Free").

**Validates: Requirements 4.1, 4.2**

**Property 13: Document Annotation Accuracy**

*For any* document marked as "commonly_available" in the scheme data, the generated task table SHALL include the annotation "Usually already have" for that document.

**Validates: Requirements 4.3**

**Property 14: Government Office Details**

*For any* document requiring government office issuance, the task table SHALL include office name and typical processing time for that document.

**Validates: Requirements 4.4**

**Property 15: Language Consistency**

*For any* session with a selected language, all system responses (eligibility results, explanations, task tables) SHALL be in that language, with no mixing of languages within a single response.

**Validates: Requirements 5.2, 5.5**

**Property 16: Translation Completeness**

*For any* scheme in any supported language, the scheme name, eligibility criteria descriptions, and task instructions SHALL be translated to that language (or transliterated with explanation if no translation exists).

**Validates: Requirements 5.3**

**Property 17: Explanation Presence**

*For any* eligibility result (eligible or ineligible), the Explainer SHALL generate a non-empty explanation string that references at least one rule.

**Validates: Requirements 6.1, 6.5**

**Property 18: Eligible Explanation Content**

*For any* eligible scheme result, the explanation SHALL list all matched rules that contributed to eligibility.

**Validates: Requirements 6.2**

**Property 19: Ineligible Explanation Content**

*For any* ineligible scheme result, the explanation SHALL list all failed rules and, for numeric thresholds, SHALL include the gap amount (e.g., "₹5,000 above income limit").

**Validates: Requirements 6.3, 6.4**

**Property 20: Scheme Update Versioning**

*For any* scheme update operation, the system SHALL create a new version entry in scheme_versions table with incremented version number, and the audit log SHALL contain the change with user ID and timestamp.

**Validates: Requirements 8.4**

**Property 21: Soft Deletion Preservation**

*For any* scheme marked as inactive, the scheme data SHALL remain in the database with is_active=false, and historical version data SHALL be preserved.

**Validates: Requirements 8.5**

**Property 22: Session Data Deletion**

*For any* session that ends without explicit save consent, the profile data SHALL be deleted from the database within the session cleanup period.

**Validates: Requirements 9.1, 9.2**

**Property 23: Data Access Logging**

*For any* profile data access operation (read, update, delete), the system SHALL create an audit log entry with timestamp, user/session ID, and operation type.

**Validates: Requirements 9.5, 15.1**

**Property 24: What-If Comparison Completeness**

*For any* what-if analysis request with profile modifications, the response SHALL include before eligibility results, after eligibility results, schemes gained (array), schemes lost (array), and net benefit change (numeric).

**Validates: Requirements 10.2, 10.3, 10.4**

**Property 25: Document Description Presence**

*For any* document in a task table, the document SHALL have a non-empty plain-language description field.

**Validates: Requirements 11.1**

**Property 26: Document Alternatives Listing**

*For any* document with multiple acceptable formats in the scheme data, the task table SHALL list all alternative document types.

**Validates: Requirements 11.3**

**Property 27: Document Validity Information**

*For any* document with a validity period in the scheme data, the task table SHALL include the validity requirement (e.g., "Must be issued within last 6 months").

**Validates: Requirements 11.4**

**Property 28: Document Source Contact Info**

*For any* document in a task table, the document SHALL include source office name and contact information (address, phone, or URL).

**Validates: Requirements 11.5**

**Property 29: Session ID Uniqueness**

*For any* two session creation requests, the generated session IDs SHALL be unique (no collisions).

**Validates: Requirements 12.1**

**Property 30: Session State Persistence**

*For any* active session, retrieving the session by ID SHALL return the current conversation history and profile state without data loss.

**Validates: Requirements 12.2, 12.3**

**Property 31: Invalid JSON Handling**

*For any* profile extraction that produces invalid JSON, the system SHALL catch the error, log it, and return a fallback response requesting the user to rephrase, without crashing.

**Validates: Requirements 13.2**

**Property 32: Invalid Rule Handling**

*For any* scheme with a rule containing syntax errors, the Policy_Rule_Engine SHALL skip that scheme, log a warning, and continue evaluating other schemes without crashing.

**Validates: Requirements 13.3**

**Property 33: Benefit Calculation Fallback**

*For any* benefit calculation that fails due to missing profile data, the system SHALL return a fallback message ("Contact scheme office for calculation") instead of null or error.

**Validates: Requirements 13.4**

**Property 34: Profile Validation**

*For any* profile submitted for evaluation, all fields SHALL be validated against expected data types (age: integer, income: integer, state: string) and ranges (age: 0-120, income: >= 0), and invalid profiles SHALL be rejected before evaluation.

**Validates: Requirements 13.5**

**Property 35: Profile Extraction Performance**

*For any* conversational input up to 500 words, the Profile_Extractor SHALL return structured profile within 5000 milliseconds.

**Validates: Requirements 14.1**

**Property 36: Rule Engine Performance**

*For any* profile evaluated against 100 schemes, the Policy_Rule_Engine SHALL complete evaluation within 2000 milliseconds.

**Validates: Requirements 14.2**

**Property 37: Task Generation Performance**

*For any* valid scheme ID, the Task_Table_Generator SHALL generate the task table within 1000 milliseconds.

**Validates: Requirements 14.4**

**Property 38: Evaluation Logging Completeness**

*For any* eligibility evaluation, the system SHALL create a log entry containing: timestamp, profile hash (anonymized), schemes evaluated count, eligible schemes count, and evaluation time.

**Validates: Requirements 15.1**

**Property 39: Scheme Change Audit Logging**

*For any* scheme rule update, the system SHALL create an audit log entry containing: scheme ID, version number, user ID, timestamp, and change description.

**Validates: Requirements 15.2**

**Property 40: PII Redaction in Logs**

*For any* log entry, the log SHALL NOT contain plain text PII (Aadhaar numbers, phone numbers, exact addresses), and any identifiers SHALL be hashed or anonymized.

**Validates: Requirements 15.4**


## Error Handling

### Error Categories

**1. User Input Errors**
- Invalid profile data (age = -5, income = "abc")
- Incomplete required fields
- Contradictory information
- Unsupported language

**Handling**: Validate input, return clear error messages, suggest corrections

**2. External Service Errors**
- LLM API unavailable (OpenAI/Anthropic down)
- LLM rate limit exceeded
- LLM returns invalid JSON
- Network timeout

**Handling**: Retry with exponential backoff, fallback to alternative LLM, fallback to form-based input

**3. Data Errors**
- Scheme not found
- Invalid scheme rules (syntax errors)
- Missing required scheme fields
- Database connection failure

**Handling**: Skip invalid schemes, log warnings, use cached data, graceful degradation

**4. System Errors**
- Out of memory
- Database corruption
- Cache failure
- Unexpected exceptions

**Handling**: Log errors, return generic error message, alert administrators, attempt recovery

### Error Response Format

All API endpoints return consistent error format:

```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable error message",
    "details": {
      "field": "specific_field",
      "reason": "detailed reason"
    },
    "suggestion": "What user should do next",
    "timestamp": "2024-01-15T10:30:00Z",
    "request_id": "uuid-v4"
  }
}
```

### Error Codes

- `INVALID_SESSION`: Session not found or expired
- `INVALID_PROFILE`: Profile validation failed
- `INCOMPLETE_PROFILE`: Missing required fields
- `CONTRADICTORY_DATA`: Logical contradictions detected
- `SCHEME_NOT_FOUND`: Scheme ID does not exist
- `EVALUATION_FAILED`: Rule engine error
- `LLM_SERVICE_ERROR`: LLM extraction failed
- `RATE_LIMIT_EXCEEDED`: Too many requests
- `DATABASE_ERROR`: Database operation failed
- `INTERNAL_ERROR`: Unexpected system error

### Retry Logic

```python
def retry_with_backoff(func, max_retries=3, base_delay=1):
    """Retry function with exponential backoff"""
    for attempt in range(max_retries):
        try:
            return func()
        except RetryableError as e:
            if attempt == max_retries - 1:
                raise
            delay = base_delay * (2 ** attempt)
            logger.warning(f"Attempt {attempt + 1} failed, retrying in {delay}s: {e}")
            time.sleep(delay)
    return None
```

### Circuit Breaker Pattern

```python
class CircuitBreaker:
    """Prevent cascading failures"""
    def __init__(self, failure_threshold=5, timeout=60):
        self.failure_count = 0
        self.failure_threshold = failure_threshold
        self.timeout = timeout
        self.last_failure_time = None
        self.state = "CLOSED"  # CLOSED, OPEN, HALF_OPEN
    
    def call(self, func):
        if self.state == "OPEN":
            if time.time() - self.last_failure_time > self.timeout:
                self.state = "HALF_OPEN"
            else:
                raise CircuitBreakerOpenError("Service unavailable")
        
        try:
            result = func()
            if self.state == "HALF_OPEN":
                self.state = "CLOSED"
                self.failure_count = 0
            return result
        except Exception as e:
            self.failure_count += 1
            self.last_failure_time = time.time()
            
            if self.failure_count >= self.failure_threshold:
                self.state = "OPEN"
            
            raise
```


## Testing Strategy

### Dual Testing Approach

Sahayak uses both unit tests and property-based tests for comprehensive coverage:

**Unit Tests**: Verify specific examples, edge cases, and error conditions
**Property Tests**: Verify universal properties across all inputs

Both are complementary and necessary. Unit tests catch concrete bugs, while property tests verify general correctness.

### Unit Testing

**Focus Areas**:
- Specific examples demonstrating correct behavior
- Edge cases (empty input, boundary values, null handling)
- Error conditions (invalid input, service failures)
- Integration points between components

**Example Unit Tests**:

```python
# test_rule_engine.py
def test_age_requirement_met():
    """Test specific case where age requirement is met"""
    profile = {"demographics": {"age": 65}}
    rule = {"expression": "demographics.age >= 60"}
    
    result = rule_engine._evaluate_rule(rule, profile)
    
    assert result["passed"] == True

def test_age_requirement_not_met():
    """Test specific case where age requirement is not met"""
    profile = {"demographics": {"age": 55}}
    rule = {"expression": "demographics.age >= 60"}
    
    result = rule_engine._evaluate_rule(rule, profile)
    
    assert result["passed"] == False

def test_missing_field_handling():
    """Test edge case where profile field is missing"""
    profile = {}
    rule = {"expression": "demographics.age >= 60"}
    
    result = rule_engine._evaluate_rule(rule, profile)
    
    assert result["passed"] == False
    assert result["error"] is not None
```

**Unit Test Coverage Goals**:
- Code coverage: >80%
- Critical paths: 100%
- Error handling: 100%

### Property-Based Testing

**Framework**: Hypothesis (Python) or fast-check (JavaScript)

**Configuration**:
- Minimum 100 iterations per property test
- Each test references its design document property
- Tag format: `# Feature: sahayak-node, Property {number}: {property_text}`

**Example Property Tests**:

```python
# test_properties.py
from hypothesis import given, strategies as st
import hypothesis

# Feature: sahayak-node, Property 5: Rule Engine Determinism
@given(
    profile=st.fixed_dictionaries({
        "demographics": st.fixed_dictionaries({
            "age": st.integers(min_value=0, max_value=120)
        }),
        "socioeconomic": st.fixed_dictionaries({
            "annual_income": st.integers(min_value=0, max_value=10000000)
        })
    }),
    scheme=st.fixed_dictionaries({
        "scheme_id": st.text(min_size=1),
        "eligibility_rules": st.lists(
            st.fixed_dictionaries({
                "rule_id": st.text(min_size=1),
                "expression": st.sampled_from([
                    "demographics.age >= 60",
                    "socioeconomic.annual_income < 100000"
                ])
            }),
            min_size=1
        )
    })
)
@hypothesis.settings(max_examples=100)
def test_rule_engine_determinism(profile, scheme):
    """
    Property 5: For any citizen profile and scheme, evaluating eligibility 
    multiple times SHALL produce identical results.
    """
    result1 = rule_engine.evaluate_scheme(profile, scheme)
    result2 = rule_engine.evaluate_scheme(profile, scheme)
    
    assert result1["eligible"] == result2["eligible"]
    assert len(result1["matched_rules"]) == len(result2["matched_rules"])
    assert len(result1["failed_rules"]) == len(result2["failed_rules"])


# Feature: sahayak-node, Property 7: Eligibility Result Completeness
@given(
    profile=st.fixed_dictionaries({
        "demographics": st.fixed_dictionaries({
            "age": st.integers(min_value=0, max_value=120)
        })
    }),
    scheme=st.fixed_dictionaries({
        "scheme_id": st.text(min_size=1),
        "eligibility_rules": st.lists(
            st.fixed_dictionaries({
                "rule_id": st.text(min_size=1),
                "expression": st.text(min_size=1)
            }),
            min_size=1
        )
    })
)
@hypothesis.settings(max_examples=100)
def test_eligibility_result_completeness(profile, scheme):
    """
    Property 7: For any scheme evaluation result, the result SHALL contain 
    eligibility status, matched rules, and failed rules, and if ineligible, 
    failed rules SHALL be non-empty.
    """
    result = rule_engine.evaluate_scheme(profile, scheme)
    
    # Check required fields exist
    assert "eligible" in result
    assert "matched_rules" in result
    assert "failed_rules" in result
    assert isinstance(result["eligible"], bool)
    assert isinstance(result["matched_rules"], list)
    assert isinstance(result["failed_rules"], list)
    
    # If ineligible, must have failed rules
    if not result["eligible"]:
        assert len(result["failed_rules"]) > 0


# Feature: sahayak-node, Property 10: Benefit Amount Formatting
@given(
    amount=st.integers(min_value=1, max_value=100000000)
)
@hypothesis.settings(max_examples=100)
def test_benefit_amount_formatting(amount):
    """
    Property 10: For any calculated monetary benefit amount, the formatted 
    output SHALL match Indian currency notation (₹X,XX,XXX).
    """
    formatted = benefit_calculator.format_currency(amount)
    
    # Check starts with rupee symbol
    assert formatted.startswith("₹")
    
    # Check has commas in Indian notation
    # Indian notation: ₹1,00,000 (not ₹100,000)
    number_part = formatted[1:].replace(",", "")
    assert number_part.isdigit()
    assert int(number_part) == amount
    
    # For amounts > 999, should have commas
    if amount > 999:
        assert "," in formatted


# Feature: sahayak-node, Property 29: Session ID Uniqueness
@given(
    num_sessions=st.integers(min_value=2, max_value=100)
)
@hypothesis.settings(max_examples=100)
def test_session_id_uniqueness(num_sessions):
    """
    Property 29: For any two session creation requests, the generated 
    session IDs SHALL be unique (no collisions).
    """
    session_ids = set()
    
    for _ in range(num_sessions):
        session_id = session_manager.create_session()
        assert session_id not in session_ids
        session_ids.add(session_id)
    
    assert len(session_ids) == num_sessions


# Feature: sahayak-node, Property 34: Profile Validation
@given(
    age=st.one_of(
        st.integers(max_value=-1),  # Invalid: negative
        st.integers(min_value=121)  # Invalid: too old
    ),
    income=st.integers(max_value=-1)  # Invalid: negative
)
@hypothesis.settings(max_examples=100)
def test_profile_validation_rejects_invalid(age, income):
    """
    Property 34: For any profile with invalid field values, validation 
    SHALL reject the profile before evaluation.
    """
    profile = {
        "demographics": {"age": age},
        "socioeconomic": {"annual_income": income}
    }
    
    with pytest.raises(ValidationError):
        validator.validate_profile(profile)
```

### Integration Testing

**Test Scenarios**:
1. End-to-end conversation flow (input → extraction → evaluation → task table)
2. What-if analysis workflow
3. Offline mode operation
4. Session persistence and resumption
5. Admin scheme management workflow

**Example Integration Test**:

```python
def test_end_to_end_eligibility_flow():
    """Test complete flow from conversation to task table"""
    # 1. Start session
    session = client.post("/api/session/start", json={"language": "hi"})
    session_id = session.json()["session_id"]
    
    # 2. Submit conversation
    message = client.post("/api/conversation/message", json={
        "session_id": session_id,
        "message": "मैं 65 साल का किसान हूं, मेरी आय ₹45,000 है"
    })
    assert message.status_code == 200
    
    # 3. Evaluate eligibility
    profile = message.json()["extracted_profile"]
    evaluation = client.post("/api/eligibility/evaluate", json={
        "session_id": session_id,
        "profile": profile
    })
    assert evaluation.status_code == 200
    results = evaluation.json()["results"]
    
    # 4. Generate task table for eligible scheme
    eligible_schemes = [r for r in results if r["eligible"]]
    assert len(eligible_schemes) > 0
    
    task_table = client.post("/api/task-table/generate", json={
        "session_id": session_id,
        "scheme_id": eligible_schemes[0]["scheme_id"]
    })
    assert task_table.status_code == 200
    assert len(task_table.json()["tasks"]) > 0
```

### Performance Testing

**Load Testing**:
- Tool: Locust or Apache JMeter
- Target: 50 concurrent users
- Duration: 10 minutes
- Success criteria: 95th percentile response time < 3 seconds

**Stress Testing**:
- Gradually increase load until system breaks
- Identify bottlenecks
- Measure graceful degradation

**Example Load Test**:

```python
# locustfile.py
from locust import HttpUser, task, between

class SahayakUser(HttpUser):
    wait_time = between(1, 3)
    
    def on_start(self):
        """Start session"""
        response = self.client.post("/api/session/start", json={"language": "hi"})
        self.session_id = response.json()["session_id"]
    
    @task(3)
    def submit_message(self):
        """Submit conversation message"""
        self.client.post("/api/conversation/message", json={
            "session_id": self.session_id,
            "message": "I am 65 years old farmer"
        })
    
    @task(1)
    def evaluate_eligibility(self):
        """Evaluate eligibility"""
        profile = {
            "demographics": {"age": 65},
            "socioeconomic": {"annual_income": 45000}
        }
        self.client.post("/api/eligibility/evaluate", json={
            "session_id": self.session_id,
            "profile": profile
        })
```

### Test Data Management

**Synthetic Test Data**:
- Generate realistic profiles using Faker library
- Create diverse scheme rules covering edge cases
- Maintain test data fixtures for consistent testing

**Test Database**:
- Separate test database (sahayak_test.db)
- Reset before each test run
- Seed with known test schemes

### Continuous Integration

**CI Pipeline** (GitHub Actions):

```yaml
# .github/workflows/test.yml
name: Test Suite

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v2
      
      - name: Set up Python
        uses: actions/setup-python@v2
        with:
          python-version: '3.11'
      
      - name: Install dependencies
        run: |
          pip install -r requirements.txt
          pip install pytest hypothesis pytest-cov
      
      - name: Run unit tests
        run: pytest tests/unit --cov=app --cov-report=xml
      
      - name: Run property tests
        run: pytest tests/properties --hypothesis-profile=ci
      
      - name: Run integration tests
        run: pytest tests/integration
      
      - name: Upload coverage
        uses: codecov/codecov-action@v2
```

### Test Organization

```
tests/
├── unit/
│   ├── test_rule_engine.py
│   ├── test_profile_extractor.py
│   ├── test_benefit_calculator.py
│   └── test_task_generator.py
├── properties/
│   ├── test_rule_engine_properties.py
│   ├── test_profile_properties.py
│   └── test_api_properties.py
├── integration/
│   ├── test_end_to_end.py
│   ├── test_offline_mode.py
│   └── test_admin_workflow.py
├── performance/
│   └── locustfile.py
├── fixtures/
│   ├── test_schemes.json
│   └── test_profiles.json
└── conftest.py
```

### Testing Checklist

Before deployment, ensure:
- [ ] All unit tests pass (>80% coverage)
- [ ] All property tests pass (100 iterations each)
- [ ] Integration tests pass
- [ ] Performance tests meet targets
- [ ] Security tests pass (no PII leaks, input validation)
- [ ] Offline mode tested
- [ ] Error handling tested
- [ ] Load testing completed (50 concurrent users)

