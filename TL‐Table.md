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


***


<html>
<body>
<!--StartFragment--><h2> Core database tables</h2><h3>A. <code>labs</code> — Laboratory master data</h3><div>
Column | Data type | Description
-- | -- | --
lab_id | INT (PK) | Unique lab ID
lab_name | VARCHAR | Laboratory name
country | VARCHAR | Country
region | VARCHAR | Region / province
city | VARCHAR | City
lab_type | VARCHAR | CBTL / other
accreditation_status | VARCHAR | Active / Suspended / Expired
accreditation_expiry | DATE | Expiry date
contact_email | VARCHAR | Main contact
created_at | DATETIME | Record creation

</div><!--EndFragment-->
</body>
</html>