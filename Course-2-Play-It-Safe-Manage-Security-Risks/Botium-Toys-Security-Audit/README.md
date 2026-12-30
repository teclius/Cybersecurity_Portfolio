# Botium Toys: Security Audit and Risk Assessment

**Programme:** Google Cybersecurity Professional Certificate  
**Course:** Play It Safe: Manage Security Risks  
**Portfolio activity:** Conduct a Security Audit  
**Project type:** Coursera case study  
**Status:** Completed learning activity; documented as a portfolio case study

## Project Overview

This case study documents the Botium Toys security audit activity using the course-provided scope, goals and risk assessment report, control categories reference, and completed controls and compliance checklist.

The audit reviews the organisation's assets, security controls, risk exposure, and selected compliance practices. The course report assigns Botium Toys an overall risk score of **8/10**, described as fairly high.

## Audit Scope and Goals

The course report defines the scope as the entire Botium Toys security programme, including employee equipment and devices, the internal network, and company systems. The goal is to assess existing assets and complete the controls and compliance checklists to identify controls and best practices that should be implemented to improve the organisation's security posture.

## Assets Identified in the Course Materials

- On-premises equipment for office business needs
- Employee equipment, including desktops, laptops, smartphones, remote workstations, and accessories
- Storefront products and adjoining warehouse inventory
- Accounting, telecommunications, database, security, e-commerce, and inventory management systems
- Internet access and the internal network
- Data retention and storage
- Legacy systems requiring human monitoring

## Risk Assessment

The supplied course report identifies inadequate asset management and gaps in controls and compliance practices. It gives the organisation an overall risk score of **8/10**.

The report rates the potential impact from loss of an asset as medium because the IT department does not know which assets would be at risk. It rates the risk associated with assets and possible regulatory fines as high because required controls and compliance best practices are not fully in place.

## Controls and Compliance Assessment

The completed checklist records:
- **Controls:** 7 marked Yes and 7 marked No.
- **PCI DSS checklist:** 0 Yes and 4 No.
- **GDPR checklist:** 2 Yes and 2 No.
- **SOC type 1/type 2 checklist:** 2 Yes and 2 No.

The responses are transcribed from the completed checklist supplied for this activity. See [controls assessment](controls-assessment.md) and [compliance assessment](compliance-assessment.md).

## Main Security Gaps Identified

- Inadequate asset management and classification
- Broad employee access to internally stored data, potentially including cardholder data and customer PII/SPII
- No encryption for identified customer credit-card information
- Least privilege and separation of duties not implemented
- No intrusion detection system (IDS)
- No disaster recovery plan or backups of critical data
- Weak password requirements and no central password management system
- No regular maintenance schedule or clearly defined intervention methods for legacy systems

## Recommendations

1. Implement least privilege and separation of duties.
2. Encrypt customer cardholder information and other sensitive data.
3. Establish and document disaster recovery procedures.
4. Create regular backups of critical business data and test recovery procedures.
5. Install an intrusion detection system (IDS).
6. Strengthen password requirements and introduce centralised password management.
7. Identify, classify, and maintain an inventory of company assets.
8. Establish a documented maintenance schedule for legacy systems.
9. Strengthen data protection practices to support PCI DSS, GDPR, and SOC-related requirements.

See [recommendations](recommendations.md) for the full list.

## Learning Outcomes

- Security audit fundamentals
- Risk identification and assessment
- Asset management concepts
- Security control categories and types
- Compliance checklist review
- Risk mitigation recommendations
- Security documentation

## Scope and Accuracy Note

This is a learning case study based on the materials supplied in the Coursera activity. It is not an independent audit of a real organisation. Recommendations are proposed actions; this project does not claim that they were implemented. No live network testing, IDS deployment, encryption configuration, or compliance certification is claimed.
