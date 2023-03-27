This is a basic introduction to provide the context and necessary background
knowledge for understanding OMOP/ODHSI and common dadta models generally.
This section will focus on 
  - **What** a common data model (CDM) and related terms/concepts mean (models, ETL, etc.)
  - **Why** you may want to use a CDM
  - The OMOP CDM
  - ODHSI and it's community

# Objectives
To learn about
- Models
- Common Data Models (CDMs)
- Observable Medical Outcomes Partnership (OMOP) and the OMOP CDM
- Observational Health Data Sciences and Informatics (OHDSI) and it's community

# Table of contents

- [Objectives](#objectives)
  - [Why CDMs, the OMOP CDM, and ODHSI?](#why-cdms-the-omop-cdm-and-odhsi)
  - [Models](#models)
    - [Model Classes](#model-classes)
    - [Model Objects](#model-objects)
    - [Model Representation](#model-representation)
    - [Model Relationships, Schemas, and Reference Tables](#model-relationships-schemas-and-reference-tables)
      - [Reference Tables](#reference-tables)
    - [Model Definition](#model-definition)
    - [Non-Standard Data Models and Problems](#non-standard-data-models-and-problems)
  - [Common Data Models (CDMs) and their Benefits](#common-data-models-cdms-and-their-benefits)
    - [CDM Problems](#cdm-problems)
  - [Extract, Transform, Load (ETL)](#extract-transform-load-etl)
    - [ETL Design Considerations](#etl-design-considerations)
  - [Observable Medical Outcomes Partnership (OMOP)](#observable-medical-outcomes-partnership-omop)
    - [The OMOP CDM](#the-omop-cdm)
  - [Observational Health Data Sciences and Informatics (OHDSI)](#observational-health-data-sciences-and-informatics-ohdsi)

## Why CDMs, the OMOP CDM, and ODHSI?
Observational health databases were optomized for different purposes. Some are optomized for clinical practice while others are optomized for
administrative claims. As a result, they have different structures and use different medical vocabularies, making it difficult to analyze 
in a reliable, consistent, and efficient manner. This makes it harder to answer critical questions through secondary analytics such as
- Which treatments are most effective?
- How probable is this drug is to have an adverse effect?
- How probable is it that this patient will develop a disease?

The ODHSI community, tools, and standards are widely used across the international healthcare industry
for structuring and analyzing data from disperate sources to improve patient care.
![ODHSI Collaborators](images/collaborators.png "ODHSI Collaborators")
[source](https://www.ohdsi.org/who-we-are/collaborators/)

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
With that motivation to continue learning out of the way, I will now move on to provide some background knowledge that most tutorials will assume
you are already familiar with, starting with models. If you are already familiar with these concepts, feel free to skip these sections.

For our purposes, a **model** is a **class** or **object** consisting of **properties**. Let's unpack that with an example.

### Model Classes
Consider the **essence** of a person. What are the essential properties of a person? That is, things that every person has. We might say things like
a name, birthdate, gender, etc. Often times we include an id in database systems to serve as a unique identifier for the person. Hence, a person **model class**
is a blueprint for individual persons, defining the essential properties that are **universal** to all people. In other words, it is an **abstraction** formed by
identifying the properties common to every instance of a person. Classes are not necessarily physical things,
but can also be things like conditions or encounters. It can be anything that you define using a set of essential properties.

### Model Objects
Now, consider individual people. An individual person is not an abstraction. It consists not merely of a set of properties, but also has **values** for those
properties. These values **individuate** instances of the model class and are called **objects**. For example, Bilbo Baggins is a person object as he has a particular name,
birthdate, gender, etc. 

The model object/class distinct is sort of anagolous to Plato's world of the forms. The form "person" is the model class while the particular persons are 
instances that participate in that form.

### Model Representation
Models can be represented as tables in a database. See the image below

### Model Relationships, Schemas, and Reference Tables
Models can be related to each other. A **schema** is a set of models and their relationships.

For example, a person can have zero or many drug exposures. In our examples, the drug model is referring to a patient's drug exosure, not merely a particular drug. Hence,
we include things like the dose and the patient that recieved it and it can appear multiple times in the table if it is administered multiple times. 

We can represent this using an **entity relationship diagram**. You can learn more about that elsewhere,
but essentially the crows foot represents "many", the "o" represents zero, and the "|" represents one. So, from person to drug we would say that a person has a
"zero to many" relationship with the drug entity. And from drug to person, we would say that a drug exposure has "one and exactly one" person associated with it. 

To implement this ER diagram using tables in a database, you would just add id columns to the tables and link the **child** (drug) to the **parent** with 
a **forign key** (the person_id in the drug table). 

#### Reference Tables
A **reference table** or **lookup table** contains an enumeration of valid values for other tables to reference (via a foreign key).

The reasons you may choose to do this in a database are to
- **Save memory**: Only need to store NDC code description once no matter how many times it is referenced in the drug table
- **Improve Data Integrity**: You can constrain the valid ndc_code values in the drug table to only those in the ndc table and cause an error if someone attempts to add an invalid value


### Model Definition
Defining a model is subjective and it is a design question. You will need to answer these questions
- What properties do your models have?
  - For example, do you include birthplace on your person model?
- What are the valid values of each property?
  - For example, which medical vocabulary do you use for your drug/diagnosis models?
    - NDC or RxNorm?
    - ICD or SNOMED?

### Non-Standard Data Models and Problems
Problems arise when you do not have standard model definitions. 

Suppose you want to test drug efficacy. There are many disparate data sources. They have different models for representing patients, drugs, etc.
They also have different valid values for drug/diagnosis codes (NDC, RxNorm, SNOMED).

How do you handle inconsistencies?

Without a standard, you run into many problemns
- **Inefficient**: You data analytics pipeline will be different for each source
- **Non-Repeatable**: You can't easily repeat your study on other sources
- **Un-reliable**: Since you can't easily repeat, your results are less reliable
- **Not-Interoperable**: It is hard to aggregate and merge data when they are in different formats and use different vocabularies

## Common Data Models (CDMs) and their Benefits
But what if everyone defined their models the same way? This would have many benefits which we have already discussed. Briefly, 
- **Efficiency**: You can run the same data analytics pipeline on disperate data sources
- **Repeatability**: Anyone implementing the CDM can repeat your study.
- **Iteroperability**: You can easily share your data since it shares the same format and uses the same vocab.
- **Analytic Tools**: You can use and distribute software tools that work with the CDM
- **Data Quality**: You have consistent data definition and validation rules
- **Standardization**: You have consistent guidelines and processes for using and modeling your data

This is the idea behind the **common data model**

### CDM Problems
However, there are some problems with this. 

There is a tradeoff between being generic (CDM) to get the aforementioned benefits and being specific
- Other tools may expect data in the native format
- Native schemas may be tailored and optomized to particular needs and priorities
  - A generic CDM may not have all the tables, columns, or property values you want
  - A generic CDM may be less efficient and poorly designed for your particular needs

How do you get everyone to agree to use the CDM and drop their native schema?

## Extract, Transform, Load (ETL)
Instead of having sources drop their native format, have them convert to the CDM using the extract, transform, and load (ETL) method
- **Extract** data from the source
- **Transform** it into the CDM schema
- **Load** it into another database

Now, all sources have an additional database with common models

### ETL Design Considerations
There are many design considerations for implementing an ETL process
- How do you implement ETL?
  - Python, SQL, or other language
- How do you keep the CDM up to date as updates, inserts, and deletes occur in the native database?
  - **Delete/Update Approach**: At the end of a time interval, drop the CDM database and re-run your ETL scripts to recreate it
  - **Update/Insert (upsert) Approach**: Every time an update, insert, or delete action occurs in the native database, trigger an event which updates the CDM

## Observable Medical Outcomes Partnership (OMOP)
With that background knowledge out of the way, we can finally begin to discuss OMOP. 
OMOP was a project started in 2008 as a public-private effort between the FDA, NIH,
and Pharmaceutical Research and Manufacturs of America (PhRMA) to establish a method
of making drug safety observations from disperate data sources. When funding ended
in 2013, the effort was continued under ODHSI.

### The OMOP CDM
As you now understand, a CDM can help with handling data from disperate sources.
By developing a CDM and converting each source to it using an ETL process,
they could have a consistent, efficient, and reliable data analytics process.

Here are some of the main goals of the OMOP CDM
- Standardize models and their definitions in an optimal way
  - Use the same table names
  - Use the same property (column) names
- Standardize medical “concepts” (vocabularies/terms)
  - Use the same set of property values for various concepts
    - Medical vocabularies
    - Also other things like gender, 
- Allow for extendibility
  - If there is a concept that is not in the standard, you should be able to add it

We will go over the OMOP CDM in detail in the next tutorial and how you may go about
an ETL process to convert to it in the tutorial after that. 

## Observational Health Data Sciences and Informatics (OHDSI)
As mentioned, when funding for the OMOP project ended in 2013, owndership of the
OMOP CDM transferred over to ODHSI, which was established to continue to work initiated
under OMOP. Among other things they
- Continue to develop the OMOP CDM
- Continue to develop tools built off the CDM
- Develop tools to help with ETL process

The community is very open and transparent. You can get involved in numerous ways
 - Public Weekly Meetings
 - Workgroups
 - Forums
 - Open Source Projects
