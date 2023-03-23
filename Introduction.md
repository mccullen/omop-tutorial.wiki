- Start out by giving you info on **why** to motivate you to want to learn more
- Then steps back to provide background knowledge and context for the other tutorials

# Objectives
To learn about
- Models
- Common Data Models (CDMs)
- Observable Medical Outcomes Partnership (OMOP) and the OMOP CDM
- Observational Health Data Sciences and Informatics (OHDSI) and it's community

## Why CDMs, the OMOP CDM, and ODHSI?
Observational health databases were optomized for different purposes. Some are optomized for clinical practice while others are optomized for
administrative claims. As a result, they have different structures and use different medical vocabularies, making it difficult to analyze 
in a reliable, consistent, and efficient manner. This makes it harder to answer critical questions through secondary analytics such as
- Which treatments are most effective?
- How probable is this drug is to have an adverse effect?
- How probable is it that this patient will develop a disease?

![ODHSI Collaborators](images/collaborators.png "ODHSI Collaborators")
[source](https://www.ohdsi.org/who-we-are/collaborators/)

The ODHSI community, tools, and standards are widely used across the international healthcare industry
for structuring and analyzing data from disperate sources to improve patient care.

Here are the benefits of the OMOP CDM and ODHSI:
- **Analytic Tools**: The OMOP CDM is supported by a wide range of open source [software tools](https://www.ohdsi.org/software-tools/) developed by the ODHSI community. Among other
things, these tools are to ensure data quality and characterization, medical product safety surveillance, comparative effectiveness, quality of care, and patient-level
predictive modeling.
  - **Atlas**: Web-based interface that allows you to explore, analyze, and conduct research experiments on your OMOP CDM data sources.
    - [Demo](https://atlas-demo.ohdsi.org/#/home)
  - **HADES**: R Packages for complete observational studies for population characterization, population-level effect estimation, and patient-level prediction
  - **Data Quality Dashboard**: An interfase that provides a data quality assessment of your CDM.
    - [Demo](https://data.ohdsi.org/DataQualityDashboard/)
- **Reproducability**: You can easily reproduce the same research on any source that also implements the CDM to improve its reliabilty. 
- **Reliability**: Reliability is improved when you can reproduce and test your results on other data sets and get support from the ODHSI tools and community.
- **Data Quality**: Consistent data definitions and validation rules
- **Interoperability**: Data can be more easily shared among other users of the CDM. 
- **Standardization**: Data models are the same across CDM data sources and medical vocabularies are mapped to a standard to promote consistent guidelines and 
processes among disperate data sources. This improves data quality and interoperablity.
- **Efficiency**: The same data analysis pipeline can be run on each data source. Access to the ODHSI software tools and community and the improved data 
quality and interoperability also makes research and analysis more efficient and reliable.
- **Community**: The ODHSI community is active and transparent and willing to help.
  - Workgroups
  - Public Weekly Meetings
  - Forums
  - Microsoft Teams Channels

These benefits are all ultimately aimed at improving patient care through reliable evidence-based research and improved data quality and interoperability. 

## Models
### Model Representation
### Model Relationships and Schemas
### Model Definition
### Non-Standard Data Models and Problems

## Common Data Models (CDMs)
### CDM Benefits
### CDM Problems

## Extract, Transform, Load (ETL)
### ETL Design Considerations


## Observable Medical Outcomes Partnership (OMOP)
### The OMOP Project
### The OMOP CDM

## Observational Health Data Sciences and Informatics (OHDSI)
### Weekly Meetings
### Workgroups
### Forums
### Open Source Projects

- Learn about models
- Learn about common data models (CDMs) and why you may want to use them
- Learn about the OMOP CDM and why you may want to use it