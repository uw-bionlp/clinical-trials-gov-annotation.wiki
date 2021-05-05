***Clinical Trials Gov Annotation Guidelines v1***


*Author: Nic Dobbins (ndobb@uw.edu)*


Welcome to the clinical-trials-gov annotation wiki! This is the central annotation guideline page, and is a work-in-progress. The purpose of this annotation is to produce gold-standard human-annotated training and test data for training machine learning models to derive clinical criteria from free-text documents. The corpus here is documents parsed from https://clinicaltrials.gov, limited to documents from 2018 and onwards.

Example:
![image](https://user-images.githubusercontent.com/10424962/94321951-e818ff00-ff45-11ea-977b-386f74e40c34.png)

# Table of Contents
### **[Home](../wiki)**

### Annotation Reference
**[Entities](../wiki/entity)**
- Demographics & Family
  - [Age](../wiki/age)
  - [Ethnicity](../wiki/ethnicity)
  - [Family-Member](../wiki/family-member)  
  - [Language](../wiki/language)
  - [Life-Stage-And-Gender](../wiki/life-stage-and-gender)
- Biomedical
  - [Allergy](../wiki/allergy)
  - [Birth](../wiki/birth)
  - [Condition](../wiki/condition)
  - [Death](../wiki/death)
  - [Drug](../wiki/drug)
  - [Encounter](../wiki/encounter)
  - [Immunization](../wiki/immunization)
  - [Observation](../wiki/observation)
  - [Organism](../wiki/organism)
  - [Procedure](../wiki/procedure)
  - [Provider](../wiki/provider)
- Boolean, Negations, & Conjunctives
  - [And](../wiki/and)
  - [Assertion](../wiki/assertion)
  - [Exception](../wiki/exception)
  - [Negation](../wiki/negation)
  - [Or](../wiki/or)
- Temporal & Numerical
  - [Equality-Comparison](../wiki/eq-comparison)
  - [Temporal-Connection](../wiki/temporal-connection)
- Other
  - [Acuteness](../wiki/acuteness)
  - [Contraindication](../wiki/contraindication)
  - [Coreference](../wiki/coreference)
  - [Criteria-Count](../wiki/criteria-count)
  - [Indication](../wiki/indication)
  - [Location](../wiki/location)
  - [Modifier](../wiki/modifier)
  - [Other](../wiki/other)
  - [Polarity](../wiki/polarity)
  - [Risk](../wiki/risk)
  - [Severity](../wiki/severity)
  - [Stability](../wiki/stability)
  - [Study](../wiki/study)

**[Relations](../wiki/relation)**
- [Abbrev-Of](../wiki/abbrev-Of)
- [Caused-By](../wiki/caused-by)
- [Example-Of](../wiki/example-of)
- [Equivalent-To](../wiki/equivalent-to)
- [Found-By](../wiki/found-by)
- [If-Then](../wiki/if-then)
- [Insurance](../wiki/insurance)
- [Treatment-For](../wiki/treatment-for)
- [Using](../wiki/using)

**[Relations](../wiki/relation)**
- [Abbrev-Of](../wiki/abbrev-Of)
- [Caused-By](../wiki/caused-by)
- [Example-Of](../wiki/example-of)
- [Equivalent-To](../wiki/equivalent-to)
- [Found-By](../wiki/found-by)
- [If-Then](../wiki/if-then)
- [Treatment-For](../wiki/treatment-for)
- [Using](../wiki/using)

---

### What to do with...?
- [Conditions or Procedures without specific names](../wiki/events-without-names)
- [Past vs Present vs Future](../wiki/Past-vs-Present-vs-Future)
- [Symptoms](../wiki/symptoms)
- [Commas that mean Or](../wiki/commas-that-mean-or)
- [Declarative statements](../wiki/declarative-statements)
- [Consent status](../wiki/consent-status)
- [Names](../wiki/names)