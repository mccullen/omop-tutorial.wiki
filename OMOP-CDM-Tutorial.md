- Use some OMOP open source software tools
- Create your own OMOP CDM playground in a database with synthetic data
- Purpose is to get you familiar with CDM and how to navigate, not how to do any sort of observational
study

## Prerequisites
- RStudio
- SQLServer or Postgres Database (others might work, not sure. I used SQL Server)
- A Basic understanding of SQL

## Setup Native Database
### Generate Synthetic Data
- Used to populate "Event" tables
### Create and Populate Native Tables

## Setup CDM Database
### Create CDM Tables
### Populate Standardized Vocabulary CDM Tables
### Populate Event Tables using Synthetic Data in the Native Tables

## OMOP CDM Tables
Okay. Now that we have our OMOP CDM playground set up, let's play. 

The OMOP models are divided into 6 categories, as you can see in this overview
of the model that is frequently presented.

!TODO

There are a few things I want to emphasize here
- Each of these tables has a pre-defined set of columns (not shown)
- The standardized vocabularies are the **ONLY** group that is populated (using 
the Athena download link). The rest are just empty tables that get populated by you during the ETL process.

We will not go into detail on all of these tables, but we will go over enough to give you
an understanding of how the CDM is designed and the most important principles you
need to understand. From there, you can reference the documentation
for more information (conventions, details, etc.)

### Standardized Clinical Data Tables
The clinical data tables consist of the person table and the primary clinical **events** they undergo. 

#### Clinical Events and Person Tables and their Relationship
There is a one to many relationship between the person table and the clinical events
tables. That is, each person can have one or many clinical events. Thus, each 
clinical event table has a person_id field linking back to the person (or some 
intermediate table that then links to the person). This is why OMOP is considered
a **person-centric** data model. Many of the tables in other groups also link
back to the person.

There is also a one to many relationship between some of the clinical events and
the visit_occurrence table. For example, a single visit can have many 
condition_occurrences (diagnoses), drug_exposures, measurements, observations,
notes, etc.

Essentially, a person can have many visits and each visit can have many conditions, 
procedures, observations, measurements, and drug exposures. 

Let's have a closer look by executing some queries. Here I am getting all the 
conditions (in order) for patient with id 728.
```sql
SELECT *
FROM cdm.CONDITION_OCCURRENCE AS co
	INNER JOIN cdm.VISIT_OCCURRENCE AS vo ON vo.visit_occurrence_id = co.visit_occurrence_id
	INNER JOIN cdm.PERSON AS p ON p.person_id = co.person_id
WHERE p.person_id = 728
ORDER BY condition_start_datetime;
```

As you can see,
I start with the condition_occurrence table, join to the
visit_occurrence when the condition occurred, and finally joined to the person. 
This establishes all the source tables I need. Then I filter WHERE the person_id
is 728 to filter out rows from other persons. Finally, I order by the condition_start_datetime
so the conditions appear in order. Note that every row as the same person_id
due to the filter I applied (in the WHERE clause). However, if you look at the
visit_occurrence_id, you will notice that not all of these conditions occurred
within the same visit. 

#### References to Clinical Event Tables
Some tables also link to the clinical event tables. For example, the 
observation table has a field called observation_event_id that references
a clinical event table. Which one? There is another field called 
obs_event_field_concept_id that references the concept table (more on the
concept table later) to tell you which one. Thus, the event_id reference fields
can reference any clinical event table, unlike the person_id reference field
(and most other reference fields) that only reference one specific table, 
negating the need for an additional field to specify which table it references. 
You may not ever use the event_id columns and they can't be used with a 
foreign key constraint since they can reference multiple different tables. 

### Standardized Vocabularies
The standardized vocabularies are the **only** tables that come populated through
the Athena download link. Probably **the most important table to understand is the concept table**. If you can understand it and its relationship to other tables, 
the rest of the CDM begins to make sense. 

### The Concept Table
To understand the concept table, let's revisit our query where we get the list of conditions for patient 728.

```sql
SELECT *
FROM cdm.CONDITION_OCCURRENCE AS co
	INNER JOIN cdm.VISIT_OCCURRENCE AS vo ON vo.visit_occurrence_id = co.visit_occurrence_id
	INNER JOIN cdm.PERSON AS p ON p.person_id = co.person_id
WHERE p.person_id = 728
ORDER BY condition_start_datetime;
```

Notice that this does not actually tell you what the conditions actually are. 
There is no field in the output that gives a text description of the condition
such as "osteoporosis" or "head injury". 

However, you will notice that there is a condition_concept_id column. As you
might guess, this is a reference to the concept table. So Let's update our query
to join to the concept table using that field. I will also select the sepecific 
columns I am interested in.

```sql
SELECT
	c.concept_id, -- Unique identifier for the concept
	vo.visit_occurrence_id,
	c.concept_name, -- Text description of the condition concept
	c.concept_code, -- Vocabulary code of the condition
	c.standard_concept, -- S if the condition is standard, C if it is a classification concept, NULL if it is non-standard
	c.domain_id, -- Tells you the table or fields that can reference this concept
	c.vocabulary_id, -- The vocab this concept is from
	c.concept_class_id, -- The class or group in which this concept occurs w/i the vocab
	c.valid_start_date, -- Date the concept was first recorded
	c.valid_end_date, -- Date the concept became invalid b/c it was deleted or superseded by a new concept
	c.invalid_reason -- Reason the concept was invalidated (if it is invalid)
FROM cdm.CONDITION_OCCURRENCE AS co
	INNER JOIN cdm.VISIT_OCCURRENCE AS vo ON vo.visit_occurrence_id = co.visit_occurrence_id
	INNER JOIN cdm.PERSON AS p ON p.person_id = co.person_id
	-- Join to the concept table to get details on this condition
	INNER JOIN cdm.CONCEPT AS c ON c.concept_id = co.condition_concept_id
WHERE p.person_id = 728
ORDER BY condition_start_datetime;
```

I put a brief description of each field in the concept table in the comments, but
each merits digging a little deeper.

#### The concept_id Field
The concept_id field is a unique identifier for the concept. This is **guaranteed**
to NEVER change even as the OMOP CDM continues to evolve. concept_id 439777
is for the SNOMED 271737000 code for Anemia and it always will be. 

#### The concept_code Field
The concept_code field is the code for the concept as it is represented in the
vocabulary (there is a vocabulary_id field that tells you which vocabulary
the code resides in). 

This is not necessarily unique. For example, both ICD9CM and the OXMIS voacabularies
have a code for 025.

Here is a query showing some concept_codes that appear more than once
```sql
SELECT
	concept_code, 
	COUNT(*) AS n, 
	STRING_AGG(vocabulary_id, ',') AS vocabularies
FROM cdm.concept
WHERE domain_id = 'Condition'
GROUP BY concept_code
HAVING COUNT(*) > 1;
```

#### The Standard Concept Field
The standard concept field is used to indicate whether this concept is considered
"standard". The purpose of this field is to get the benefits of **standardization**
we discussed in the introduction, namely improving data quality and interoperability
by establishing a single reference for all codes that mean the same thing. 

There may be many valid medical codes for COVID-19 (SNOMED 840539006, ICD10CM u07.1, etc.), but there is **only one** that is considered "standard". That way there is
one common way to refer to a particular concept even though there may be many
"non-standard" ways to refer to the same thing. 

There are three possible values for this field
- **'S'**: The concept is considered "standard"
- **NULL**: The concept is non-standard
- **'C'**: The concept is a "classification concept". This means that it is an
ancestor of a standard concept, but it is not itself a standard concept and 
can not be used in the clinical event tables. You can use classification
concepts to get descendent standard concepts using the concept_ancestor table. See the documentation. 

```sql
-- Show which vocab is the most used for each domain
SELECT
	domain_id, vocabulary_id, COUNT(*)
FROM cdm.concept
WHERE standard_concept = 'S'
GROUP BY domain_id, vocabulary_id
ORDER BY domain_id, COUNT(*) DESC;
```

```sql
-- Get list of condition codes that map to each standard concept
SELECT
	cr.concept_id_2, 
	c2.vocabulary_id, 
	c2.concept_code, 
	c2.concept_name, 
	c2.standard_concept,
    -- csv list of non-std codes that map to the std code
	STRING_AGG(CAST(c.vocabulary_id + '!' + c.concept_code AS VARCHAR(MAX)), ',') AS non_std_codes
FROM cdm.CONCEPT_RELATIONSHIP AS cr
    INNER JOIN cdm.CONCEPT AS c ON c.concept_id = cr.concept_id_1
    INNER JOIN cdm.CONCEPT AS c2 ON c2.concept_id = cr.concept_id_2
WHERE cr.relationship_id = 'Maps to' AND c2.domain_id = 'Condition'
GROUP BY cr.concept_id_2, c2.vocabulary_id, c2.concept_code, c2.concept_name, c2.standard_concept
ORDER BY cr.concept_id_2;
```

----------------------

Domain tells you which column and table this concept is referenced from