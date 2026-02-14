# Sahayak - AWS Architecture

## Architecture Diagram

```mermaid
flowchart TB
    User["👤 Users<br/>Citizens, Kiosk Operators, NGO Workers"]
    
    subgraph Internet["🌐 Public Internet"]
        User
    end
    
    subgraph AWS["☁️ AWS Cloud"]
        Route53["Amazon Route 53<br/>DNS"]
        CloudFront["Amazon CloudFront<br/>CDN"]
        S3["Amazon S3<br/>Static Website Hosting"]
        Cognito["Amazon Cognito<br/>User Authentication"]
        APIGateway["Amazon API Gateway<br/>REST/WebSocket"]
        
        LambdaConv["Lambda: Conversation Handler"]
        LambdaProfile["Lambda: Profile Extractor"]
        LambdaRules["Lambda: Rule Engine"]
        LambdaCalc["Lambda: Benefit Calculator"]
        LambdaTask["Lambda: Task Generator"]
        LambdaAdmin["Lambda: Admin API"]
        
        DynamoDB["Amazon DynamoDB<br/>Profiles, Schemes, Rules, Sessions"]
        SNS["Amazon SNS<br/>Notifications"]
        LLM["External LLM API<br/>OpenAI/Anthropic"]
    end
    
    User -->|1. DNS Resolution| Route53
    Route53 -->|2. Route to CDN| CloudFront
    CloudFront -->|3. Serve Static Assets| S3
    S3 -.->|4. Auth Request| Cognito
    Cognito -.->|5. JWT Token| S3
    S3 -->|6. API Calls with JWT| APIGateway
    APIGateway -->|7. Authorize| Cognito
    
    APIGateway -->|8a. /chat| LambdaConv
    APIGateway -->|8b. /profile| LambdaProfile
    APIGateway -->|8c. /eligibility| LambdaRules
    APIGateway -->|8d. /calculate| LambdaCalc
    APIGateway -->|8e. /tasks| LambdaTask
    APIGateway -->|8f. /admin| LambdaAdmin
    
    LambdaConv -->|9. LLM API Call| LLM
    LambdaProfile -->|9. Structured Extraction| LLM
    
    LambdaConv -->|10. Read/Write| DynamoDB
    LambdaProfile -->|10. Write| DynamoDB
    LambdaRules -->|10. Read| DynamoDB
    LambdaCalc -->|10. Read| DynamoDB
    LambdaTask -->|10. Read| DynamoDB
    LambdaAdmin -->|10. Write| DynamoDB
    
    LambdaTask -->|11. Send Alerts| SNS
    SNS -.->|12. SMS/Email| User
    
    style User fill:#4A90E2,stroke:#2E5C8A,stroke-width:3px,color:#fff
    style Route53 fill:#FF6B6B,stroke:#C92A2A,stroke-width:2px,color:#fff
    style CloudFront fill:#FF6B6B,stroke:#C92A2A,stroke-width:2px,color:#fff
    style S3 fill:#51CF66,stroke:#2F9E44,stroke-width:2px,color:#fff
    style Cognito fill:#FAB005,stroke:#F08C00,stroke-width:2px,color:#000
    style APIGateway fill:#845EF7,stroke:#5F3DC4,stroke-width:2px,color:#fff
    style LambdaConv fill:#845EF7,stroke:#5F3DC4,stroke-width:2px,color:#fff
    style LambdaProfile fill:#845EF7,stroke:#5F3DC4,stroke-width:2px,color:#fff
    style LambdaRules fill:#845EF7,stroke:#5F3DC4,stroke-width:2px,color:#fff
    style LambdaCalc fill:#845EF7,stroke:#5F3DC4,stroke-width:2px,color:#fff
    style LambdaTask fill:#845EF7,stroke:#5F3DC4,stroke-width:2px,color:#fff
    style LambdaAdmin fill:#845EF7,stroke:#5F3DC4,stroke-width:2px,color:#fff
    style DynamoDB fill:#20C997,stroke:#087F5B,stroke-width:2px,color:#fff
    style SNS fill:#FF8787,stroke:#FA5252,stroke-width:2px,color:#fff
    style LLM fill:#868E96,stroke:#495057,stroke-width:2px,color:#fff
```

---

## Architecture Explanation

### Request Flow

1. **DNS Resolution**: User requests reach Amazon Route 53, which resolves the domain to CloudFront distribution
2. **CDN Delivery**: CloudFront serves cached static assets (HTML, JS, CSS) from edge locations closest to users
3. **Static Hosting**: S3 hosts the React/Vue single-page application with multilingual UI
4. **Authentication**: Cognito User Pools handle user registration, login, and JWT token issuance
5. **API Gateway**: All backend requests route through API Gateway, which validates JWT tokens
6. **Lambda Execution**: Serverless functions handle business logic:
   - Conversation Handler: Manages chat context and LLM integration
   - Profile Extractor: Converts conversational input to structured JSON
   - Rule Engine: Evaluates deterministic eligibility rules
   - Benefit Calculator: Computes scheme benefits based on profile
   - Task Generator: Creates application checklists
   - Admin API: Manages scheme rules and configurations
7. **Data Persistence**: DynamoDB stores profiles, schemes, rules, and session data
8. **External LLM**: Lambda functions call OpenAI/Anthropic APIs for NLP tasks
9. **Notifications**: SNS sends SMS/email alerts for application status updates

### Security Boundaries

**Public Internet → AWS Edge**:
- Route 53 provides DDoS protection via AWS Shield
- CloudFront enforces HTTPS, provides WAF integration, and caches content at edge

**Edge → Frontend**:
- S3 bucket configured for static website hosting with CloudFront-only access
- No public S3 access; all requests through CloudFront

**Frontend → Application**:
- API Gateway validates JWT tokens from Cognito before invoking Lambda
- CORS policies restrict frontend origins
- Rate limiting and throttling prevent abuse

**Application → Data**:
- Lambda functions run in VPC with private subnets for DynamoDB access
- IAM roles grant least-privilege access to DynamoDB tables
- DynamoDB encryption at rest enabled

**Application → External**:
- LLM API calls use secure HTTPS with API key authentication
- Secrets stored in AWS Secrets Manager (not shown in diagram)

### Scalability Properties

**Horizontal Scaling**:
- CloudFront: Automatically scales to handle traffic spikes across global edge locations
- Lambda: Auto-scales from 0 to 1000+ concurrent executions per function
- DynamoDB: On-demand capacity mode scales read/write throughput automatically
- API Gateway: Handles 10,000+ requests per second with auto-scaling

**Performance Optimization**:
- CloudFront caching reduces origin load by 80-90%
- DynamoDB single-digit millisecond latency for rule lookups
- Lambda cold start mitigation via provisioned concurrency for critical functions
- API Gateway caching for frequently accessed scheme data

**Cost Efficiency**:
- Pay-per-use model: No idle server costs
- S3 + CloudFront: ~$0.01 per GB served
- Lambda: Free tier covers 1M requests/month
- DynamoDB: On-demand pricing scales with actual usage

**Availability**:
- Multi-AZ deployment for all services (99.99% SLA)
- CloudFront provides automatic failover across edge locations
- DynamoDB global tables enable multi-region replication (future enhancement)
- Lambda retries failed invocations automatically

**Offline Support** (Future Enhancement):
- S3 can serve Progressive Web App (PWA) with service workers
- Local caching of scheme rules in browser IndexedDB
- Background sync when connectivity restored

---

## Cost Estimate (MVP - 1000 users/day)

| Service | Usage | Monthly Cost |
|---------|-------|--------------|
| Route 53 | 1 hosted zone, 1M queries | $1 |
| CloudFront | 100 GB data transfer | $8.50 |
| S3 | 10 GB storage, 1M requests | $0.50 |
| Cognito | 1000 MAU | Free tier |
| API Gateway | 1M requests | $3.50 |
| Lambda | 1M requests, 512MB, 2s avg | $8.40 |
| DynamoDB | 1M reads, 100K writes | $1.25 |
| SNS | 10K SMS | $6.50 |
| **Total** | | **~$30/month** |

---

**Document Version**: 1.0  
**Created**: 2026-02-15
