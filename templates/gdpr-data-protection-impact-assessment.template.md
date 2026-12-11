# GDPR Data Protection Impact Assessment — template

**Template status:** Draft; repository-created working aid, not an official EDPB or supervisory-authority form  
**Legal basis:** GDPR Articles 35–36; see [SRC-020](../sources/records/SRC-020-gdpr-dpia-articles-35-36.md)  
**Design reference:** EDPB DPIA template and explainer (2026); see [SRC-021](../sources/records/SRC-021-edpb-dpia-template-2026.md)  
**Purpose:** Help a controller screen for, document, review, and update a DPIA for a defined personal-data processing operation, including an AI-enabled operation.

> **Applicability:** A DPIA is required before processing when the processing is likely to result in a high risk to the rights and freedoms of natural persons. This is not a general AI system risk assessment and is not required for every AI use case. The controller remains responsible for determining the trigger and outcome. Check the current EDPB and competent national supervisory-authority guidance, lists, and forms before use.

## 1. Record control and decision route

| Field | Entry |
|---|---|
| DPIA ID / version | |
| Linked use-case intake / project record | |
| Processing operation / system and version | |
| Controller(s) and contact | |
| Joint controllers / processors and roles | |
| DPIA owner / contributors | |
| DPO consulted / advice and date, if designated | |
| Date opened / assessment date / status | |
| Applicable law, jurisdiction, and authority checked | |
| Prior DPIA / review trigger | |

### 1.1 DPIA screening

Complete this section before the main assessment. If the controller determines that a DPIA is not required, record the rationale, facts, authority lists/guidance checked, reviewer, and date in Section 7; do not fill the remaining assessment sections unless useful for another purpose.

| Screening question | Yes / No / Unclear | Facts, source, rationale, owner |
|---|---|---|
| Does the operation involve personal-data processing within the GDPR’s territorial and material scope? | | |
| Is the controller likely to create high risk to people’s rights and freedoms, considering the nature, scope, context, purposes, and use of new technologies? | | |
| Does any Article 35(3) case appear to apply (systematic and extensive evaluation with significant decisions; large-scale sensitive/criminal-offence data; or large-scale systematic monitoring of publicly accessible areas)? | | |
| Does a relevant supervisory-authority Article 35(4) list include this operation? | | |
| Has the relevant authority published an Article 35(5) list of operations for which no DPIA is required, and does it apply here? | | |
| Could the narrow Article 35(10) exception apply? Record its statutory conditions and evidence if considered. | | |
| Screening result | ☐ DPIA required ☐ DPIA not required on recorded facts ☐ Unclear — obtain advice | |

**Screening decision owner / date:**  
**Reassessment trigger:**  

## 2. Describe the processing operation

Describe the actual processing, not only the AI product or model. Attach or link existing records instead of repeating them.

| Topic | Description / source |
|---|---|
| Purpose(s), expected benefits, and intended outcomes | |
| Data subjects and affected groups, including vulnerable groups where relevant | |
| Personal-data categories, including special-category or criminal-offence data | |
| Data sources, collection, input, labels, inferred data, and output | |
| Processing operations and data flows, including AI components and service providers | |
| Model/system role, automation, profiling, and how outputs affect people | |
| Recipients, processors, sub-processors, and access roles | |
| Processing scale, population, geography, duration, and frequency | |
| Storage, retention, deletion, and training/reuse arrangements | |
| International transfers, if any | |
| Existing technical and organisational safeguards | |
| Relevant linked privacy, security, architecture, procurement, and AI-governance records | |

**Processing boundary and exclusions:**  
**Information gaps / assumptions and owner:**  

## 3. Necessity and proportionality

Assess whether the operation is necessary and proportionate for each stated purpose. Identify alternatives and explain why the selected approach is appropriate.

| Question | Assessment, evidence, and rationale |
|---|---|
| Is each purpose specified, explicit, and legitimate? | |
| Is each data category and processing operation necessary for that purpose? | |
| Can the purpose be achieved with less data, less intrusive means, or less automation? | |
| Are the data accurate, relevant, and limited to what is needed? How are errors and outdated data handled? | |
| Are retention periods and deletion rules justified? | |
| Are people informed clearly, and how can they exercise applicable rights? | |
| Are lawful basis and any special-category/criminal-data condition identified separately? | |
| Are privacy by design/default and security measures built into the operation? | |
| Are any restrictions, exceptions, or incompatible-purpose concerns identified? | |

**Alternatives considered and reasons rejected:**  
**Proportionality conclusion / unresolved issue:**  

## 4. Risks to people’s rights and freedoms

Assess plausible harms to individuals, not only organizational or model-performance risks. Consider likelihood and severity, the number and characteristics of people affected, and context. Tailor the prompts; do not treat them as an exhaustive list.

| Risk ID | Person/group affected | Harm scenario and cause | Rights/freedoms affected | Inherent likelihood / severity | Existing measures | Further action, owner, due date | Residual likelihood / severity and rationale |
|---|---|---|---|---|---|---|---|
| R-01 | | | | | | | |

Possible impacts to consider where relevant: loss of control over personal data, discrimination or exclusion, inaccurate or unfair decisions, inability to exercise rights or access services, confidentiality breach, surveillance or chilling effects, physical/financial/reputational harm, or loss of autonomy.

## 5. Measures, consultation, and residual risk

| Measure / safeguard | Risk(s) addressed | Effectiveness evidence or test | Owner / due date | Status |
|---|---|---|---|---|
| | | | | |

**Data Protection Officer advice:**  
**Views of data subjects or representatives obtained where appropriate:**  
**Processor or specialist input:**  
**Open disagreement / unresolved risk:**  

### Article 36 prior consultation check

Article 36 requires the controller to consult the supervisory authority before processing where the DPIA indicates that the processing would result in high risk in the absence of measures taken by the controller to mitigate the risk. Record whether this trigger is met, the advice received, and the required next action. Do not start processing where prior consultation is required until the applicable process has been followed.

| Check | Result and rationale |
|---|---|
| Article 36 trigger considered against the DPIA and proposed measures | |
| Supervisory authority consulted before processing, if required | |
| Authority advice / resulting changes / decision | |

## 6. Link to a Fundamental Rights Impact Assessment

Complete when an EU AI Act Article 27 FRIA is also in scope. Article 27(4) permits the deployer to cross-reference relevant DPIA sections or include relevant parts where an Article 27 obligation is already met through the GDPR DPIA. This does not make the DPIA a substitute for the FRIA or satisfy unrelated Article 27 elements automatically.

| DPIA section / evidence | Related FRIA element | Reused by cross-reference or copied excerpt? | FRIA reviewer confirms fit and limits |
|---|---|---|---|
| | | | |

**Separate FRIA record:** [EU AI Act FRIA template](eu-ai-act-fundamental-rights-impact-assessment.template.md)  
**Other applicable impact assessments / records:**  

## 7. Conclusion, approval, and review

| Item | Entry |
|---|---|
| DPIA trigger conclusion and rationale (or not-required screening decision) | |
| Main risks and safeguards | |
| Residual risk and whether Article 36 consultation is required | |
| Processing may proceed only after which conditions/actions? | |
| Decision owner / date | |
| DPO advice considered and response | |
| Open actions, owners, and dates | |
| Review date / event triggers | |

Review and update when the nature, scope, context, purposes, data, systems, recipients, safeguards, affected groups, risk, or relevant legal/authority guidance changes. Article 35(11) requires review at least when the risk represented by processing changes.

## 8. Evidence index

| Evidence ID | Artifact/source, version/date | Location | What it supports | Limits / verification |
|---|---|---|---|---|
| E-01 | | | | |

## Use limitation

This repository-created template is an aid to documenting a controller’s DPIA process. It is not a legal opinion, a general AI risk assessment, or proof of GDPR compliance. Confirm whether the EDPB or competent national supervisory authority has published or adopted a current template or procedure, and obtain qualified advice where needed.
