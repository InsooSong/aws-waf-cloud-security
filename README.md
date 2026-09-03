# AWS WAF and Cloud Security

> This repository documents my study of AWS WAF and its role in cloud and application security.

The goal of this repository is to understand how AWS WAF protects web applications, how WAF controls interact with other AWS security layers, and how rules can be deployed, monitored, investigated, and tuned safely in real-world environments.

This repository also covers selected cloud security fundamentals that provide context for AWS WAF, including shared responsibility, IAM, network security, defense in depth, logging, and incident response.

---

# Objectives

- Understand fundamental cloud computing concepts.
- Understand the AWS Shared Responsibility Model.
- Learn the security responsibilities of cloud providers and customers.
- Understand IAM and the Principle of Least Privilege.
- Learn how network and application-layer security controls differ.
- Understand the architecture and core concepts of AWS WAF.
- Learn how Web ACLs, rules, rule groups, and rate-based rules work.
- Understand rule evaluation and terminating actions.
- Understand AWS WAF monitoring and logging.
- Learn how to safely introduce and tune WAF rules.
- Understand how AWS WAF supports investigation and incident response.
- Build a foundation for practical Cloud Security engineering.

---

# 1. What Is Cloud Computing?

Cloud computing provides computing resources such as:

- Compute
- Storage
- Databases
- Networking
- Applications
- Security services

through network-accessible services.

Instead of purchasing and maintaining all infrastructure directly, organizations can provision resources when they are needed and scale them according to demand.

Key characteristics of cloud computing include:

- On-demand self-service
- Broad network access
- Resource pooling
- Rapid elasticity
- Measured service

---

# 2. On-Premises vs Cloud

## On-Premises

Organizations purchase, deploy, and maintain their own infrastructure.

```text
Organization
     │
     ├── Hardware
     ├── Network
     ├── Operating System
     ├── Applications
     └── Security
```

This provides significant control but also requires significant operational responsibility.

## Cloud

Cloud providers operate much of the underlying infrastructure.

```text
Cloud Provider
      │
      ├── Physical Infrastructure
      ├── Virtualization
      └── Cloud Services

Customer
      │
      ├── Configuration
      ├── Identity
      ├── Data
      └── Applications
```

Moving to the cloud does not remove security responsibility.

Instead, responsibility is divided between the provider and the customer.

---

# 3. Cloud Deployment Models

## Public Cloud

Infrastructure is operated by a cloud service provider.

Examples:

- AWS
- Microsoft Azure
- Google Cloud

Advantages can include:

- Scalability
- Rapid provisioning
- Global availability
- Reduced infrastructure-management burden

---

## Private Cloud

Cloud infrastructure is dedicated to a specific organization.

It can provide stronger organizational control but generally requires more operational responsibility.

---

## Hybrid Cloud

Hybrid cloud combines private infrastructure with public cloud services.

```text
Private Environment
        │
        │
        ▼
Hybrid Architecture
        ▲
        │
        │
Public Cloud
```

Organizations can select different environments according to business, regulatory, security, or technical requirements.

---

# 4. Cloud Service Models

The three traditional cloud service models are:

## IaaS — Infrastructure as a Service

Provides infrastructure resources such as:

- Virtual machines
- Storage
- Networking

Example:

```text
Amazon EC2
```

Customers retain significant responsibility for operating-system and application security.

---

## PaaS — Platform as a Service

Provides a managed platform for application development and deployment.

The provider manages more of the underlying infrastructure and runtime environment.

---

## SaaS — Software as a Service

Provides a complete application to users.

Examples include:

- Email services
- Collaboration tools
- Business applications

The customer has less infrastructure responsibility but still has responsibility for areas such as:

- User access
- Data
- Account configuration
- Security settings

---

# 5. Shared Responsibility Model

Cloud security is a shared responsibility.

A simplified AWS model is:

```text
AWS
│
└── Security OF the Cloud
     │
     ├── Physical facilities
     ├── Hardware
     ├── Core networking
     └── Virtualization infrastructure


Customer
│
└── Security IN the Cloud
     │
     ├── Identities
     ├── Access permissions
     ├── Data
     ├── Security configuration
     ├── Applications
     └── Workload configuration
```

The exact division of responsibility depends on the AWS service being used.

For example, customers have more operational responsibility when using infrastructure services than when using highly managed services.

---

# 6. Important Cloud Security Risks

Common cloud security risks include:

- Data exposure
- Account compromise
- Security misconfiguration
- Excessive privileges
- Malware and ransomware
- Web application attacks
- Vulnerable APIs
- Insider threats
- Inadequate logging
- Unmanaged cloud services

Many cloud security incidents are caused not by a failure of the cloud platform itself but by insecure configuration, excessive access, vulnerable workloads, or poor security operations.

---

# 7. Identity and Access Management

Identity and Access Management is a fundamental cloud security control.

AWS IAM answers two important questions:

```text
Who are you?
     ↓
Authentication

What are you allowed to do?
     ↓
Authorization
```

Important IAM concepts include:

## User

Represents an IAM identity with long-term credentials.

IAM users may be required in some scenarios, but workforce access should generally prefer temporary credentials and federation where appropriate.

## Group

Allows permissions to be managed for multiple IAM users.

## Policy

Defines permissions such as:

```text
Allow / Deny
Action
Resource
Condition
```

## Role

Represents an assumable identity that provides temporary credentials and is commonly used for workloads, AWS services, and federated access.

---

# 8. Principle of Least Privilege

The Principle of Least Privilege means:

> Give an identity only the permissions required to perform its task.

For example:

```text
Bad

Application
    │
    └── AdministratorAccess


Better

Application
    │
    └── Only required S3 permissions
```

Least privilege reduces the impact of credential theft, application compromise, and human error.

Permissions should also be reviewed regularly as responsibilities and workloads change.

---

# 9. Defense in Depth

Cloud environments should not depend on a single security control.

A simplified defense-in-depth architecture can look like:

```text
Internet
   │
   ▼
AWS WAF
   │
   ▼
Load Balancer / API
   │
   ▼
Security Group
   │
   ▼
Application
   │
   ▼
IAM + Data Protection
   │
   ▼
Logging & Monitoring
```

Each layer protects against different types of threats.

---

# 10. Network Security Controls

Several controls can exist at different layers.

## Security Group

AWS Security Groups provide stateful traffic filtering for supported resources.

```text
Resource
   │
Security Group
   │
Network
```

Return traffic associated with an allowed connection is automatically handled.

---

## Network ACL

Network ACLs operate at the subnet level.

They are stateless, so inbound and outbound rules are evaluated independently.

---

## AWS WAF

AWS WAF works at the web application layer and inspects HTTP/HTTPS requests.

This makes it fundamentally different from IP/port-oriented network controls.

```text
Security Group / NACL
        ↓
Network Traffic

AWS WAF
        ↓
HTTP / HTTPS Requests
```

These controls complement rather than replace one another.

---

# 11. What Is AWS WAF?

AWS WAF is a managed Web Application Firewall that inspects HTTP and HTTPS requests before they reach protected applications.

A simplified architecture is:

```text
User
  │
  ▼
AWS WAF
  │
  ▼
Protected AWS Resource
  │
  ▼
Application
```

AWS WAF evaluates web requests using rules defined in a Web ACL.

AWS WAF can be associated with supported AWS resources such as:

- Amazon CloudFront distributions
- Application Load Balancers
- Amazon API Gateway REST APIs
- AWS AppSync GraphQL APIs

It can help identify and control unwanted application-layer traffic such as:

- SQL injection patterns
- Cross-site scripting patterns
- Automated bot traffic
- Excessive request rates
- Requests from selected IP addresses
- Requests matching specific headers, URIs, or other HTTP characteristics

AWS WAF should be treated as one layer of application security rather than as a replacement for secure application development.

---

# 12. Web ACL

A **Web ACL** is the primary container used to define AWS WAF protection.

```text
Web ACL
  │
  ├── Rule 1
  ├── Rule 2
  ├── Rule Group
  ├── Rate-based Rule
  └── Default Action
```

Rules are evaluated according to their configured priority.

Important Web ACL concepts include:

- Rule priority
- Rule statements
- Rule actions
- Default action
- Rule groups
- WCU capacity

---

# 13. AWS WAF Capacity Units — WCU

AWS WAF uses **Web ACL Capacity Units (WCU)** to represent the computational resources required to process rules.

Different rule statements and transformations have different WCU requirements.

```text
Simple Rule
    ↓
Lower WCU Requirement

More Complex Statement
    ↓
Higher WCU Requirement
```

Current AWS WAF Web ACLs can use up to **5,000 WCUs**.

The first 1,500 WCUs are included in the base Web ACL pricing, while higher capacity can affect pricing.

WCU should therefore be considered during WAF architecture and rule design.

---

# 14. Rules

An AWS WAF rule consists conceptually of:

```text
Statement
    ↓
Does the request match?

Action
    ↓
What should AWS WAF do?
```

Statements can inspect characteristics such as:

- IP addresses
- URI paths
- HTTP headers
- Query parameters
- Request body
- Geographic origin
- String patterns
- Regular expressions
- SQL injection patterns
- XSS patterns

---

# 15. Rule Groups

A Rule Group is a reusable collection of rules.

```text
Rule Group
   │
   ├── Rule A
   ├── Rule B
   └── Rule C
```

Rule groups can be reused across Web ACLs.

Common types include:

## Custom Rule Groups

Rules created and maintained by the organization.

## AWS Managed Rules

Rule groups maintained by AWS.

Examples include rule groups designed for:

- Common application threats
- SQL database attacks
- Known malicious inputs
- IP reputation
- Operating-system-specific threats

## Marketplace Managed Rule Groups

Rule groups maintained by third-party security vendors.

Managed rules provide a useful security baseline, but they still require testing and tuning for the protected application.

---

# 16. Rate-Based Rules

Rate-based rules count and rate limit requests when traffic for an aggregation instance exceeds a configured threshold.

A simplified flow is:

```text
Requests
   │
   ▼
Aggregation Key
   │
   ▼
Request Counter
   │
   ▼
Rate Limit
   │
   ├── Below → Continue
   │
   └── Above → Apply Rule Action
```

Possible aggregation criteria include:

- Source IP
- Forwarded IP
- HTTP characteristics
- Custom aggregation keys

AWS WAF supports configurable evaluation windows of:

- 1 minute
- 2 minutes
- 5 minutes
- 10 minutes

The default is 5 minutes.

Rate-based rules can help mitigate:

- Excessive API requests
- Brute-force attempts
- Credential-stuffing traffic
- Certain application-layer denial-of-service patterns

Thresholds should be based on observed application traffic rather than arbitrary values.

Rate-based rules are designed for traffic control and abuse mitigation rather than precise request-quota enforcement.

---

# 17. Rule Actions

Common AWS WAF rule actions include:

## Allow

Allows the matching request.

## Block

Blocks the matching request.

## Count

Records the match without blocking the request.

This is especially useful when evaluating and tuning new rules.

## CAPTCHA

Requires CAPTCHA verification under the configured conditions.

## Challenge

Uses a challenge mechanism to help distinguish valid clients from certain automated traffic.

## Evaluation Behavior

| Action | Evaluation Behavior |
| ------ | ------------------- |
| Allow | Terminating |
| Block | Terminating |
| Count | Non-terminating |
| CAPTCHA | Depends on token state |
| Challenge | Depends on token state |

Understanding whether an action terminates rule evaluation is important when designing rule priorities.

---

# 18. Rule Evaluation and Priority

Rule priority is an important part of AWS WAF design.

AWS WAF evaluates rules from the **lowest numeric priority value to the highest**.

For example:

```text
Priority 0
Known trusted traffic
      ↓
Priority 10
Managed Rule Group
      ↓
Priority 20
Custom SQLi Rule
      ↓
Priority 30
Rate-based Rule
      ↓
Default Action
```

The order matters because terminating actions such as Allow and Block can determine the final disposition of a request before later rules are evaluated.

Rule design should therefore consider both:

```text
What does the rule detect?
```

and:

```text
When is the rule evaluated?
```

---

# 19. Safe Rule Deployment

New WAF rules should generally not be introduced directly into production as blocking rules without validation.

A safer workflow is:

```text
Create Rule
    ↓
Count
    ↓
Observe Traffic
    ↓
Analyze Logs
    ↓
Identify False Positives
    ↓
Tune Rule
    ↓
Block
```

This reduces the risk of blocking legitimate application traffic.

False positives are an important operational consideration in Web Application Firewall management.

---

# 20. Monitoring and Logging

AWS WAF provides multiple sources of visibility.

## CloudWatch Metrics

Useful metrics include values related to:

- Allowed requests
- Blocked requests
- Counted requests

Metrics help identify changes in traffic and security-rule activity.

## AWS WAF Logs

Full AWS WAF traffic logs provide request-level information that can support:

- Security investigations
- Attack-pattern analysis
- Rule tuning
- False-positive analysis

AWS WAF logging can send logs to:

- Amazon CloudWatch Logs
- Amazon S3
- Amazon Data Firehose

WAF logging should also consider data minimization and protection because request logs can contain sensitive headers, query strings, or other application data.

## Sampled Requests

Sampled requests can help quickly inspect traffic that matches specific WAF rules.

---

# 21. Operational Security Workflow

A practical WAF operations workflow can look like:

```text
Monitor
   ↓
Detect
   ↓
Investigate
   ↓
Tune
   ↓
Respond
   ↓
Review
```

Example:

```text
BlockedRequests increases
        ↓
Investigate WAF logs
        ↓
Identify attack source / pattern
        ↓
Review false positives
        ↓
Update rule / IP set / rate limit
        ↓
Continue monitoring
```

WAF operation is therefore a continuous security process rather than a one-time configuration task.

---

# 22. AWS WAF and DDoS Protection

AWS WAF rate-based rules can help control high-volume HTTP requests at the application layer.

However, DDoS defense should use multiple complementary security controls.

```text
DDoS Protection
AWS Shield / Shield Advanced
          +
Application-Layer Filtering
AWS WAF
          ↓
Protected Application
```

AWS Shield Standard provides baseline DDoS protection for supported AWS services.

AWS Shield Advanced provides additional detection, response, and protection capabilities for subscribed resources and can integrate with AWS WAF for application-layer protection.

AWS WAF is particularly useful for Layer 7 request inspection and filtering.

---

# 23. AWS WAF and OWASP Risks

AWS WAF can help mitigate traffic patterns associated with several common web application attacks.

Examples include:

```text
SQL Injection
       ↓
SQLi inspection / managed rules

Cross-Site Scripting
       ↓
XSS inspection

Known malicious inputs
       ↓
Managed rule groups

Automated requests
       ↓
Bot protection / rate controls
```

However:

> WAF is a compensating and preventive security control, not a replacement for fixing application vulnerabilities.

The application should still implement secure:

- Authentication
- Authorization
- Input handling
- Session management
- Cryptography
- Error handling

### Related Study

For additional notes on application security risks and mitigation strategies, see my [OWASP Top 10 2025](https://github.com/InsooSong/owasp-top-10-2025) repository.

---

# 24. Cloud Security Incident Response

Security controls should support the incident-response lifecycle.

A simplified workflow is:

```text
Detection
    ↓
Containment
    ↓
Investigation
    ↓
Recovery
    ↓
Post-Incident Review
```

AWS WAF logs can contribute evidence such as:

- Request timestamps
- Source information
- Requested resources
- Matching rules
- Applied WAF actions

These data can help security teams investigate suspicious web activity.

AWS WAF logs should be correlated with application, access, authentication, and other cloud security logs when investigating an incident.

A WAF event alone does not always provide enough context to determine whether activity represents a successful attack or a security incident.

---

# 25. Security Engineering Perspective

AWS WAF should not be viewed as an isolated firewall.

A stronger cloud security architecture combines:

```text
IAM
+
Network Security
+
AWS WAF
+
Encryption
+
Application Security
+
Logging
+
Monitoring
+
Incident Response
```

For example:

```text
Internet
   │
   ▼
CloudFront
   │
   ▼
AWS WAF
   │
   ▼
ALB / API
   │
   ▼
Application
   │
   ▼
Database
```

Security controls can then be applied across the architecture:

```text
Identity      → IAM

Network       → Security Groups / NACL

Application   → AWS WAF

Data          → Encryption / KMS

Detection     → Logs / Metrics / Alerts

Response      → Incident Response
```

This is the core idea of **Defense in Depth**.

---

# 26. Practical WAF Scenario

## Scenario

An application suddenly receives thousands of suspicious login requests.

### Step 1 — Investigate

Review:

- AWS WAF logs
- CloudWatch metrics
- Source addresses
- Target URI
- Request patterns

### Step 2 — Identify the Scope

Determine whether the traffic is:

- Legitimate traffic growth
- Credential stuffing
- Brute force
- Bot activity
- Another automated attack

### Step 3 — Apply Rate Controls

Create or tune a rate-based rule for the affected endpoint.

For example:

```text
/login
```

### Step 4 — Validate

Initially use:

```text
Count
```

instead of immediately blocking.

### Step 5 — Analyze

Check legitimate traffic and false positives.

### Step 6 — Enforce

If the rule behaves correctly:

```text
Count
 ↓
Block
```

### Step 7 — Continue Monitoring

Review the effect of the mitigation and adjust as necessary.

---

# 27. Key Takeaways

- Cloud security follows a shared responsibility model.
- Moving workloads to the cloud does not remove customer security responsibility.
- IAM and least privilege are fundamental cloud security controls.
- Temporary credentials and roles are generally preferable to unnecessary long-term credentials.
- Network controls and application-layer controls protect different parts of the architecture.
- AWS WAF protects web applications by inspecting HTTP/HTTPS requests.
- Web ACLs organize AWS WAF rules and rule groups.
- Rule priority and terminating actions affect request evaluation.
- AWS Managed Rules provide a useful baseline but still require testing and tuning.
- Rate-based rules can help control abusive application-layer traffic.
- Rate-based rules should not be treated as precise request-quota mechanisms.
- New WAF rules should be tested using Count before enforcing Block when appropriate.
- Logging and monitoring are essential for effective WAF operations.
- False-positive management is a core WAF operational skill.
- WAF logs should be correlated with other security data during investigation.
- AWS WAF should be combined with IAM, network controls, application security, encryption, monitoring, and incident response.
- Security is a continuous operational process rather than a one-time configuration.

---

# 28. Future Hands-on Labs

This repository will gradually include practical AWS WAF exercises such as:

- [ ] Create a Web ACL
- [ ] Associate a Web ACL with a protected resource
- [ ] Configure AWS Managed Rules
- [ ] Test managed rules using Count
- [ ] Create an IP Set
- [ ] Create a custom rule
- [ ] Create a rate-based rule
- [ ] Configure rule priorities
- [ ] Test legitimate and suspicious HTTP requests
- [ ] Enable AWS WAF logging
- [ ] Configure log filtering and redaction
- [ ] Analyze AWS WAF logs
- [ ] Investigate false positives
- [ ] Tune AWS WAF rules
- [ ] Create CloudWatch monitoring and alerts

Future infrastructure-as-code exercises may include:

```text
Terraform
    ↓
AWS WAF Web ACL
    ↓
Managed Rule Groups
    ↓
Rate-based Rules
    ↓
Logging
    ↓
CloudWatch / S3
```

The long-term goal is to move from:

```text
Understand
    ↓
Configure
    ↓
Test
    ↓
Monitor
    ↓
Investigate
    ↓
Tune
    ↓
Automate
```

As practical labs are completed, they will be added with separate documentation and reproducible steps.

---

# References

- [AWS WAF Developer Guide](https://docs.aws.amazon.com/waf/latest/developerguide/)
- [AWS WAF Web ACL Capacity Units](https://docs.aws.amazon.com/waf/latest/developerguide/aws-waf-capacity-units.html)
- [AWS WAF Rate-Based Rules](https://docs.aws.amazon.com/waf/latest/developerguide/waf-rule-statement-type-rate-based.html)
- [AWS WAF Rule Actions](https://docs.aws.amazon.com/waf/latest/developerguide/waf-rule-action.html)
- [AWS Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/)
- [AWS IAM Documentation](https://docs.aws.amazon.com/iam/)
- [AWS Well-Architected Framework — Security Pillar](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/)
- [OWASP Application Security Resources](https://owasp.org/)

---

# Disclaimer

This repository is intended for educational and defensive security purposes.

Security testing should only be performed against systems and environments where proper authorization has been obtained.
