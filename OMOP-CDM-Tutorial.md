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
such as "osteoporosis" or "head injury". There is also no indication of which vocabulary
it is from or what the code is.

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

### The domain_id Field
The domain_id field is a foreign key to the domain table. This contains a pre-populated (from the Athena download) list
of the valid domains you can use for each concept. It basically just tells you which column or table this concept is referenced from.

Notice that the domain_id for every row in our result table is "Condition". This means that this concept is 
referrenced from the condition_occurrence table. Importantly, it also means that this concept is referrenced specifically
from the condition_concept_id field of that table. 

Take a look at some other fields on the condition_occurrence table. Notice that there are other columns of the form *_concept_id. 
You can think of whatever fills in the asterisk as the domain. So we could say that these fields are of the form {domain}_concept_id.
This column should therefore only reference columns within that domain. Hence, it is no surprise that we only got concepts 
in the "Condition" domain when we joined to the concept table using the **condition**_concept_id. Just note that the domain_id
is not necessarily a verbatim fill-in for the asterisk, but you should be able to figure it out. 

So what are these other {domain}_concept_id columns? In the condition_occurrence table, we also see the following
- condition_type_concept_id
- condition_status_concept_id
- condition_source_concept_id

Let's have a look at these one by one. The condition_source_concept_id is a special case that we will address later. For now,
we will just consider the first two.

Let's do the same query, but this time use the condition_type_concept_id field to join to the concept table rather than
the condition_concept_id field.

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
	INNER JOIN cdm.CONCEPT AS c ON c.concept_id = co.condition_type_concept_id
WHERE p.person_id = 728
ORDER BY condition_start_datetime;
```

The domain_id for all these is "Type Concept". This is because we referenced it from a *_type_concept_id field.
In my case, all of my rows had the concept_name "Prescription dispensed in pharmacy". And it has a vocabulary_id
of "Drug Type". This is a bit strange. It probably indicates something is off in the ETL process. In any case,
you should expect the concept_name for concepts referenced from the condition_type_concept_id field to indicate
the provanance of the condition record (EHR system, insurance claim, etc.).

Let's do it again but using condition_status_concept_id this time.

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
	INNER JOIN cdm.CONCEPT AS c ON c.concept_id = co.condition_status_concept_id
WHERE p.person_id = 728
ORDER BY condition_start_datetime;
```

You should expect these to link to concepts of the "Condition Status" domain and represent
the point during the visit the diagnosis was given (admitting diagnosis, final diagnosis, etc.). 
However, in my case, they linked to the "Metadata" domain and the concept_id is 0 and the 
concept_name is "No matching concept". This just means that this concept is not in the concept
table or our source data does not have this information so we just map to nothing. 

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

**Important Note**: The standard concept field is not guaranteed to remain the same forever. What is considered standard today could be
depreciated tomorrow if a new standard is established. So you have to periodically go to Athena and update your standardized vocabulary tables.

Now, recall the output from our original query where we joined on condition_concept_id. 
In that output, the value for standard_concept was 'S' for every row. This is **guaranteed**
to be the case for every {domain}_concept_id field. 

Now, let's return to our original query, but this time join on condition_**source**_concept_id instead of condition_concept_id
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
	INNER JOIN cdm.CONCEPT AS c ON c.concept_id = co.condition_source_concept_id
WHERE p.person_id = 728
ORDER BY condition_start_datetime;
```
The output here, in my case, looks pretty much the same as our original query using condition_concept_id. However,
this will not necessarily be the case. Any column of the form {domain}_source_concept_id will link to the 
concept that was recorded in the **native** or **source** database. If the source database happens to use a
standard concept, then the {domain}_source_concept_id and {domain}_concept_id columns will be the same and 
all the referenced concepts will be standard concepts in both cases. If, however, the source database uses
a non-standard code, then these columns will be different. The {domain}_**source**_concept_id field will reference
a **non-standard** concept (standard_concept will be NULL) while the {domain}_concept_id field will reference
the **standard** concept that the source concept **Maps to**. 

So, in short, columns that are **source_concept**_ids may or may not reference a standard concept while 
mere **concept**_id columns are **guaranteed** to reference the standard concept that the source_concept Maps to. 
If the source_concept is a standard concept, then that standard concept just maps to itself. How do you figure out
how to map non-standard concepts to the standard? We will go over this when we discuss the concept_relationship
table.

For now, you can test out this query to find some conditions where the source has a non-standard code that got
mapped to standard.
```sql
-- Get some conditions were the source used a non-standard code (condition_source_concept_id <> condition_concept_id)
SELECT
	-- The standard concept fields
	c.concept_id, c.vocabulary_id, c.concept_code, c.concept_name, c.standard_concept, -- Note standard_concept will be 'S' here for standard

	-- The non-standard source concept fields
	c2.concept_id, c2.vocabulary_id, c2.concept_code, c2.concept_name, c2.standard_concept, -- Note standard_concept will be NULL for non-standard

	-- This column will show the condition value as it appears in the native (source) database
	co.condition_source_value
FROM cdm.CONDITION_OCCURRENCE AS co
	INNER JOIN cdm.CONCEPT AS c ON c.concept_id = co.condition_concept_id
	INNER JOIN cdm.CONCEPT AS c2 ON c2.concept_id = co.condition_source_concept_id
	-- Notice this filter. This is what gets us only conditions where we have a non-standard code that map to standard
WHERE co.condition_concept_id <> co.condition_source_concept_id
```

### The vocabulary_id Field
The vocabulary_id field is a foreign key to the Vocabulary reference table. This contains a pre-populated (from the Athena download) list
of the valid vocabularies you can use for each concept. Notice this is not limited to medical vocabularies. The vocabulary just
indicates from which source the Concept has been adapted, whether it be a medical vocabulary like SNOMED or elsewhere. 

Let's have a look
```sql
SELECT * FROM cdm.VOCABULARY;
```

Notice there are not just medical vocabularies. There are all kinds of things. Some things were just things OMOP came up with like 
"Gender" from the "OMOP Generated" vocabulary_name. This is just to show that concepts are not all medical vocabularies. Even
gender is a concept (you can see it referenced in the person table, have a look yourself, you can figure it out). 

Generally, there is a vocabulary that is most popular for each domain. For instance, SNOMED is generally used for conditions
and RxNorm is generally used for drugs. However, this is not **always** the case. Try this query and see which vocabs are the
most used for each domain.
```sql
-- Show which vocab is the most used for each domain
SELECT
	domain_id, vocabulary_id, COUNT(*)
FROM cdm.concept
WHERE standard_concept = 'S'
GROUP BY domain_id, vocabulary_id
ORDER BY domain_id, COUNT(*) DESC;
```

#### The concept_code Field
The concept_code field is the code for the concept as it is represented in the
vocabulary (there is a vocabulary_id field that tells you which vocabulary
the code resides in). 

This is not necessarily unique. For example, both ICD9CM and the OXMIS voacabularies
have a code for 025.

Here is a query showing some concept_codes that appear more than once
```sql
-- Get concept_codes that appear more than once
SELECT
	concept_code, 
	COUNT(*) AS n, 
	STRING_AGG(vocabulary_id, ',') AS vocabularies
FROM cdm.concept
WHERE domain_id = 'Condition'
GROUP BY concept_code
HAVING COUNT(*) > 1;
```

### The concept_class_id Field
The concept_class_id field is a foreign key to the concept_class reference table. This contains a pre-populated (from the Athena download) list
of the valid classification groups within each vocabulary. For example, "7 char billing code" (for ICD) or "Clinical Finding" for SNOMED. 

#### The valid_start_date, valid_end_date, and invalid_reason Fields
Remember the **important note** I made in the standard_concept section that that the value of that column can change with new releases? 
In other words, the standard can be updated. The purpose of these final fields is to track these updates. 

- **valid_start_date**: The date the concept was first recorded. The default is 1-Jan-1970, meaning the start date is unknown.
- **valid_end_date**: The date the concept became invalid if it was updated by a new concept or deleted. The default is 31-Dec-2099,
meaning it is valid until it becomes depreciated.
- **invalid_reason**: If the concept was invalidated, this is the reason the concept was invalidated. It could take the following values
  - **'D'**: Deleted
  - **'U'**: Replaced with and update
  - **NULL**: The concept is still valid (valid_end_date has the default value)

## Concept Relationship
Let's return to a question we asked earlier: How do you map non-standard to standard? We now understand the benefits of standardization, but we need some way
to actually do it. This is the main purpose for the concept_relationship table, though it defines other relationships too (not just mappings to standard).

The concept_relationship table lists relationships between two concepts. It comes pre-populated from Athena, like all standardized vocabulary tables. 
Thus, it has a concept_id_1 column that is related to concept_id_2. This relationship is described by the relationship_id, which references the relationship table.
Relationships are symmetrical. For instance, the ICD9 850.0 code for concussion has a 'Maps to' relationship_id with SNOMED 62106007 and SNOMED 62106007
has a 'Maped from' relationship with ICD9 850.0. 

There are lots of valid relationships, and you can look them all up on your own in the documentation and the reference table, but we will just cover the most common. 
Quoting from the Book of ODHSI:
- **'Maps to' and 'Mapped from'**: Mapping to Standard Concepts. Standard Concepts are mapped to themselves, non-standard concepts to Standard Concepts. Most non-standard and all Standard Concepts have this relationship to a Standard Concept. The former are stored in *_SOURCE_CONCEPT_ID, and the latter in the *_CONCEPT_ID fields. Classification concepts are not mapped.
- **'Maps to value' and 'Value mapped from'**: Mapping to a concept that represents a Value to be placed into the VALUE_AS_CONCEPT_ID fields of the MEASUREMENT and OBSERVATION tables.

Let's have a look at the 'Maps to' relationship first. Say we want to get a list of all standard conditions and, for each one, we want to see the 
conditions that map to it
```sql
-- Get list of condition codes that map to each standard concept
SELECT
	cr.concept_id_2, 
	c2.vocabulary_id, 
	c2.concept_code, 
	c2.concept_name, 
	c2.standard_concept,
    -- csv list of non-std codes that map to the std code, with the exception of the std code itself (c2.concept_code) since standard concepts map to themselves
	STRING_AGG(CAST(c.vocabulary_id + '!' + c.concept_code AS VARCHAR(MAX)), ',') AS non_std_codes
FROM cdm.CONCEPT_RELATIONSHIP AS cr
    INNER JOIN cdm.CONCEPT AS c ON c.concept_id = cr.concept_id_1
    INNER JOIN cdm.CONCEPT AS c2 ON c2.concept_id = cr.concept_id_2
WHERE cr.relationship_id = 'Maps to' AND c2.domain_id = 'Condition'
GROUP BY cr.concept_id_2, c2.vocabulary_id, c2.concept_code, c2.concept_name, c2.standard_concept
ORDER BY cr.concept_id_2;
```

It is possible for a non-standard concept to map to multiple standard concepts. Consider ICD9CM code 070.43 "Hepatitis E with hepatic coma". 
This maps to both SNOMED 235867002 "Acute hepatitis E" and SNOMED 72836002 "Hepatic Coma." The reason for this is that the ICD9CM code
captures two standard concepts in one code. See the query below.

```sql
-- Get the standard concepts that ICD9CM 070.43 maps to. Notice that it maps to TWO standard SNOMED codes
SELECT 
	c2.vocabulary_id, c2.concept_code, c2.concept_name, c2.standard_concept, 
	cr.relationship_id, 
	c3.vocabulary_id, c3.concept_code, c3.concept_name, c3.standard_concept
FROM cdm.CONCEPT_RELATIONSHIP AS cr
INNER JOIN cdm.CONCEPT AS c2 ON c2.concept_id = cr.concept_id_1
INNER JOIN cdm.CONCEPT AS c3 ON c3.concept_id = cr.concept_id_2
WHERE cr.concept_id_1 = (
	-- First, we are just getting the concept_id for ICD9CM 070.43
	-- We use this to filter the concept_relationships to only that concept
	SELECT c.concept_id 
	FROM cdm.CONCEPT AS c
	WHERE c.concept_code = '070.43' AND c.vocabulary_id = 'ICD9CM'
) AND cr.relationship_id = 'Maps to';
```

Now let's look at the Maps to value relationship. This is used because **some** concepts are not merely a **property**, 
but also a **categorical value**. A categorical value is basically just a non-numeric value such as 

```sql
SELECT TOP 100
	cr.concept_id_1, c.concept_name, c.domain_id, cr.concept_id_2, c2.concept_name, c.domain_id, 
	(
		SELECT 
			STRING_AGG(CAST(CAST(cr2.concept_id_2 AS VARCHAR) + '#' + c3.concept_name AS VARCHAR(MAX)), ',') 
		FROM cdm.CONCEPT_RELATIONSHIP AS cr2
		INNER JOIN cdm.CONCEPT AS c3 ON c3.concept_id = cr2.concept_id_2
		WHERE cr2.concept_id_1 = cr.concept_id_1 AND cr2.relationship_id = 'Maps to'
	)
FROM cdm.CONCEPT_RELATIONSHIP AS cr
INNER JOIN cdm.CONCEPT AS c ON c.concept_id = cr.concept_id_1
INNER JOIN cdm.CONCEPT AS c2 ON c2.concept_id = cr.concept_id_2
WHERE cr.relationship_id = 'Maps to value';
```