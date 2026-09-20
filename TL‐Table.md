How to create the PK AND FK
Version 1 :

A framework like this could reasonably break down into something like:

labs: region, scope, accreditation status
certifications: CB Scheme, IECEE, CNAS, A2LA etc.
audits:audit date, type, auditor, result
findings:observion, NCR, Critital NCR
corrective_actions: linked to findings, status, closure date
risk_scores: computed score
capacity: equipment, test categories,
personnel:qualified staff, competency records
performance_metrics:TAT, complaint rate, etc
