# Botium Toys Internal Security Audit
## Controls and compliance checklist

**Scenario:** Fictional cybersecurity portfolio exercise  
**Scope:** The company’s security program, including employee devices, internal networks and systems, payment and customer data, and physical assets.  
**Objective:** Identify existing safeguards, compliance gaps, and actions to reduce risk.  
**Overall risk:** 8 out of 10, as rated in the supplied risk assessment.

### Controls assessment

| Control | In place? | Evidence |
|---|---|---|
| Least privilege | No | Employees have broad access to internally stored data. |
| Disaster recovery plans | No | No plan is in place. |
| Password policies | Yes | A policy exists, but its requirements are weak. |
| Separation of duties | No | It has not been implemented. |
| Firewall | Yes | Defined rules filter network traffic. |
| Intrusion detection system (IDS) | No | An IDS has not been installed. |
| Backups | No | Critical data is not backed up. |
| Antivirus software | Yes | Antivirus is installed and regularly monitored. |
| Manual monitoring, maintenance, and intervention for legacy systems | Yes | Monitoring and maintenance occur. The schedule and intervention procedures are gaps. |
| Encryption | No | The report states that cardholder data is not encrypted. |
| Password management system | No | No centralized system enforces the password policy. |
| Locks | Yes | The offices, storefront, and warehouse have sufficient locks. |
| CCTV surveillance | Yes | Up-to-date CCTV is in place. |
| Fire detection and prevention | Yes | Fire detection and prevention systems are functioning. |

### Compliance checklist

The answers reflect the exercise criteria and the facts in the scenario.

| Section | Best practice | In place? | Evidence |
|---|---|---|---|
| PCI DSS | Only authorized users can access customers’ credit card information | No | Broad employee access may expose cardholder data. |
| PCI DSS | Card data is accepted, processed, transmitted, and stored in a secure internal environment | No | The report identifies gaps in access restrictions and encryption. |
| PCI DSS | Encryption protects card transaction touchpoints and data | No | Cardholder data is not encrypted. |
| PCI DSS | Secure password management policies are adopted | No | Password requirements are weak and centrally enforced password management is absent. |
| GDPR | EU customer data is kept private and secure | No | Employees may have broad access to customer PII and SPII. |
| GDPR | A plan exists to notify EU customers within 72 hours, as stated in the worksheet | Yes | The report confirms that this plan exists. |
| GDPR | Data is classified and inventoried | No | The risk assessment identifies classification and inventory as work still needed. |
| GDPR | Privacy policies and procedures are enforced to document and maintain data | Yes | The report confirms that these policies and procedures are enforced. |
| SOC | User access policies are established | No | Least privilege and separation of duties are missing, and access is broadly granted. |
| SOC | Sensitive PII and SPII are kept confidential | No | Employees may be able to access this information without a job-related need. |
| SOC | Controls support consistent, complete, accurate, and validated data | Yes | The report confirms that data integrity controls are in place. |
| SOC | Data is available to authorized users | Yes | The report confirms availability. |

### Recommendations for the IT manager

1. Restrict access to payment and customer data by job role, apply separation of duties, and encrypt cardholder data where it is stored or transmitted.
2. Back up critical data, establish a disaster recovery plan, and test that critical systems and data can be restored.
3. Inventory and classify assets, assign owners, and document how the loss of each critical asset would affect business continuity.
4. Deploy intrusion detection, strengthen password management, and define a regular legacy maintenance schedule and clear escalation procedures.
