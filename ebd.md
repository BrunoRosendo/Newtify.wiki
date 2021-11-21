# EBD: Database Specification Component

Newtify aims to bring an innovative news system to the market, whose content is fully maintained by its users. This Web Application allows users to contribute to the community, by writing news or reading them, and providing their feedback.

## A4: Conceptual Data Model

The objective of this artefact is to showcase the platform's conceptual data model which contains the UML class diagram and additional business rules, specifying the relationships that are relevant to the database.

### 1. Class diagram

![UML Class diagram representing the conceptual data model](UML.png)

          Figure 1: UML Class diagram representing the conceptual data model

### 2. Additional Business Rules
 
| Identifier | Name          | Description                                                                                   |
|------------|---------------|-----------------------------------------------------------------------------------------------|
| BR13       | Proposed Tags | The name of the proposed tags can't be the same as an existing tag or an already proposed one |
| BR14       | Accepted Tags | A proposed tag becomes a regular tag when accepted by an administrator |
| BR15       | Image Placeholders | If the user doesn't specify an image in the article's thumbnail or the user's profile then a placeholder will be used instead |

                Table 1: Table identifying Business Rules and its descriptions


---


## A5: Relational Schema, validation and schema refinement

This artefact contains the relational schema of the database, mapped from the conceptual data model. It also presents additional domains and the validation of the schema, by exposing functional dependencies and normal forms.

### 1. Relational Schema

Relation schemas are specified in the compact notation:

| Relation Reference | Relation Compact Notation                                                                                                                                                                                                   |
| ------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- 
| R01                | authenticated_user(<ins>id</ins>, name NN, email UK VALID_EMAIL, birth_date NN CK birth_date < CURRENT_TIMESTAMP, description, password NN, avatar, city, is_suspended NN DF false, reputation NN DF 0, country_code -> country NN) |
| R02                | admin(<ins>user_id</ins> -> authenticated_user)    
| R03                | suspension(<ins>id</ins>, reason NN, start DF CURRENT_TIMESTAMP, end NN CK end >= start, admin_id -> admin NN, user_id -> authenticated_user NN)                                                                                           |
| R04                | report(<ins>id</ins>, reason NN, reported_at DF CURRENT_TIMESTAMP CK reported_at <= CURRENT_TIMESTAMP, is_closed DF false, reported_id -> authenticated_user NN, reporter_id -> authenticated_user CK reported_id != reporter_id)                                           |
| R05                | country(<ins>code</ins>, name NN UK)                                                                                                                                                                                                 |
| R06                | tag(<ins>id</ins>, name NN UK)                                                                                                                                                                                                       |
| R07                | area_of_expertise(<ins>user_id</ins> -> authenticated_user, <ins>tag_id</ins> -> tag, reputation NN)                                                                                                                                          |
| R08                | favorite_tag(<ins>user_id</ins> -> authenticated_user, <ins>tag_id</ins> -> tag)                                                                                                                                                              |
| R09                | proposed_tag(<ins>id</ins>, name NN UK, proposed_at DF CURRENT_TIMESTAMP CK proposed_at <= CURRENT_TIMESTAMP, state NN DF Pending CK state in PROPOSED_TAG_STATES, user_id -> authenticated_user NN)                                                                                                              |
| R10                | message(<ins>id</ins>, body NN, sent_at DF CURRENT_TIMESTAMP CK sent_at <= CURRENT_TIMESTAMP, sender_id -> authenticated_user NN, receiver_id -> authenticated_user NN)                                                                          |
| R11                | follow(<ins>follower_id</ins> -> authenticated_user, <ins>followed_id</ins> -> authenticated_user)                                                                                                                                            |
| R12                | content(<ins>id</ins>, body NN, published_at DF CURRENT_TIMESTAMP, is_edited DF false, likes DF 0 CK likes >= 0, dislikes DF 0 CK dislikes >= 0, author_id -> authenticated_user NN)                                                                 |
| R13                | article(<ins>content_id</ins> -> content, title NN, thumbnail)                                                                                                                                                                       |
| R14                | comment(<ins>content_id</ins> -> content, article_id -> article NN, parent_comment_id -> comment)                                                                                                                                    |
| R15                | feedback(<ins>user_id</ins> -> authenticated_user, <ins>content_id</ins> -> content, is_like NN)                                                                                                                                               |
| R16                | article_tag(<ins>article_id</ins> -> article, <ins>tag_id</ins> -> tag)                                                                                                                                                                       |
| R17                | notification(<ins>id</ins>, date NN CK date <= CURRENT_TIMESTAMP, is_read DF false)
| R18               | message_notification(<ins>id</ins> -> notification, msg -> message NN)
| R19               | feedback_notification(<ins>id</ins> -> notification, fb_giver -> authenticated_user NN, rated_content -> content NN)
| R20               | comment_notification(<ins>id</ins> -> notification, new_comment -> comment NN)

Legend:
- UK = UNIQUE KEY
- NN = NOT NULL
- DF = DEFAULT
- CK = CHECK

### 2. Domains

Specification of additional domains:

| Domain Name | Domain Specification           |
| ----------- | ------------------------------ |
| PROPOSED_TAG_STATES  | ENUM ('Pending', 'Accepted', 'Rejected') |
| VALID_EMAIL | TEXT CHECK(VALUE LIKE '_%@_%.__%') |

### 3. Schema validation

> To validate the Relational Schema obtained from the Conceptual Model, all functional dependencies are identified and the normalization of all relation schemas is accomplished. Should it be necessary, in case the scheme is not in the Boyce–Codd Normal Form (BCNF), the relational schema is refined using normalization.  

| **Table R01** (authenticated_user) |                                                                                                                                       |
|------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| **Keys**                           | {id}, {email}                                                                                                                                 |
| **Functional Dependencies**        |                                                                                                                                               |
| FD0101                             | {id} -> {name, email, birth_date, description, password, avatar, city, country_code, is_suspended, reputation} |
| FD0102 | {email} -> {id, name, birth_date, description, password, avatar, city, country_code, is_suspended, reputation} |
| **Normal Form**                    | BCNF                                                                                                                                          |

| **Table R02** (admin)       |   |
|-----------------------------|-----------|
| **Keys**                    | {user_id} |
| **Functional Dependencies** |   none    |
| **Normal Form**             | BCNF      |


| **Table R03** (suspension)  |                                         |
|-----------------------------|-------------------------------------------------|
| **Keys**                    | {id}                                            |
| **Functional Dependencies** |                                                 |
| FD0301                      | {id} -> {reason, start, end, admin_id, user_id} |
| **Normal Form**             | BCNF                                            |


| **Table R04** (report)      |                                                            |
|-----------------------------|--------------------------------------------------------------------|
| **Keys**                    | {id}     |
| **Functional Dependencies** |                                                                    |
| FD0401                      | {id} -> {reason, reported_at, is_closed, reported_id, reporter_id} |
| **Normal Form**             | BCNF                                                               |


| **Table R05** (country)     |                  |
|-----------------------------|------------------|
| **Keys**                    | {code}, {name}   |
| **Functional Dependencies** |                  |
| FD0501                      | {code} -> {name} |
| FD0502                      | {name} -> {code} |
| **Normal Form**             | BCNF             |


| **Table R06** (tag)         |         |
|-----------------------------|----------------|
| **Keys**                    | {id}, {name}   |
| **Functional Dependencies** |                |
| FD0601                      | {id} -> {name} |
| FD0602                      | {name} -> {id} |
| **Normal Form**             | BCNF           |


| **Table R07** (area_of_expertise) |                            |
|-----------------------------------|-----------------------------------|
| **Keys**                          | {user_id, tag_id}                 |
| **Functional Dependencies**       |                                   |
| FD0701                            | {user_id, tag_id} -> {reputation} |
| **Normal Form**                   | BCNF                              |

| **Table R08** (favorite_tag) |            |
|--------------------------------|-------------------|
| **Keys**                       | {user_id, tag_id} |
| **Functional Dependencies**    |     none          |
| **Normal Form**                | BCNF              |

| **Table R09** (proposed_tag) |                                      |
|------------------------------|---------------------------------------------|
| **Keys**                     |     {id}                                    |
| **Functional Dependencies**  |                                             |
| FD0901                       | {id} -> {name, proposed_at, state, user_id} |
| **Normal Form**              | BCNF                                        |


| **Table R10** (message)     |                                             |
|-----------------------------|----------------------------------------------------|
| **Keys**                    | {id}     |
| **Functional Dependencies** |                                                    |
| FD1001                      | {id} -> {body, sent_at, sender_id, receiver_id} |
| **Normal Form**             | BCNF                                               |

| **Table R11** (follow)      |                     |
|-----------------------------|----------------------------|
| **Keys**                    | {follower_id, followed_id} |
| **Functional Dependencies** | none                       |
| **Normal Form**             | BCNF                       |


| **Table R12** (content)     | content                                                             |
|-----------------------------|---------------------------------------------------------------------|
| **Keys**                    | {id}                                                                |
| **Functional Dependencies** |                                                                     |
| FD1201                      | {id} -> {body, published_at, is_edited, likes, dislikes, author_id} |
| **Normal Form**             | BCNF                                                                |

| **Table R13** (article)     |                             |
|-----------------------------|------------------------------------|
| **Keys**                    | {content_id}                       |
| **Functional Dependencies** |                                    |
| FD1301                      | {content_id} -> {title, thumbnail} |
| **Normal Form**             | BCNF                               |


| **Table R14** (comment)     |                                          |
|-----------------------------|-------------------------------------------------|
| **Keys**                    | {content_id}                                    |
| **Functional Dependencies** |                                                 |
| FD1401                      | {content_id} -> {article_id, parent_comment_id} |
| **Normal Form**             | BCNF                                            |

| **Table R15** (feedback)    |                |
|-----------------------------|-----------------------|
| **Keys**                    | {user_id, content_id} |
| **Functional Dependencies** |                       |
| FD1501                      | {user_id, content_id} -> {is_like} |
| **Normal Form**             | BCNF                  |


| **Table R16** (article_tag) |               |
|-----------------------------|----------------------|
| **Keys**                    | {article_id, tag_id} |
| **Functional Dependencies** |      none            |
| **Normal Form**             | BCNF                 |

| **Table R17** (notification)|                      |
|-----------------------------|----------------------|
| **Keys**                    | {id} |
| **Functional Dependencies** |                      |
| FD1701                      | {id} -> {date, is_read} |
| **Normal Form**             | BCNF                 |

| **Table R18** (message_notification)|                      |
|-----------------------------|----------------------|
| **Keys**                    | {id}                 |
| **Functional Dependencies** |                      |
| FD1801                      | {id} -> {msg}        |
| **Normal Form**             | BCNF                 |

| **Table R19** (feedback_notification)|                      |
|-----------------------------|----------------------|
| **Keys**                    | {id}                 |
| **Functional Dependencies** |                      |
| FD1901                      | {id} -> {fb_giver, rated_content} |
| **Normal Form**             | BCNF                 |

| **Table R20** (comment_notification)|                      |
|-----------------------------|----------------------|
| **Keys**                    | {id}                 |
| **Functional Dependencies** |                      |
| FD2001                      | {id} -> {new_comment}     |
| **Normal Form**             | BCNF                 |


---


## A6: Indexes, triggers, transactions and database population

> Brief presentation of the artefact goals.

### 1. Database Workload
 
> A study of the predicted system load (database load).
> Estimate of tuples at each relation.

| **Relation reference** | **Relation Name** | **Order of magnitude**        | **Estimated growth** |
| ------------------ | ------------- | ------------------------- | -------- |
| R01                | Table1        | units|dozens|hundreds|etc | order per time |
| R02                | Table2        | units|dozens|hundreds|etc | dozens per month |
| R03                | Table3        | units|dozens|hundreds|etc | hundreds per day |
| R04                | Table4        | units|dozens|hundreds|etc | no growth |


### 2. Proposed Indices

#### 2.1. Performance Indices
 
> Indices proposed to improve performance of the identified queries.

| **Index**           | IDX01                                  |
| ---                 | ---                                    |
| **Relation**        | Relation where the index is applied    |
| **Attribute**       | Attribute where the index is applied   |
| **Type**            | B-tree, Hash, GiST or GIN              |
| **Cardinality**     | Attribute cardinality: low/medium/high |
| **Clustering**      | Clustering of the index                |
| **Justification**   | Justification for the proposed index   |
| `SQL code`                                                  ||

> Analysis of the impact of the performance indices on specific queries.
> Include the execution plan before and after the use of indices.

| **Query**       | SELECT01                               |
| ---             | ---                                    |
| **Description** | One sentence describing the query goal |
| `SQL code`                                              ||
| **Execution Plan without indices**                      ||
| `Execution plan`                                        ||
| **Execution Plan with indices**                         ||
| `Execution plan`                                        ||


#### 2.2. Full-text Search Indices 

> The system being developed must provide full-text search features supported by PostgreSQL. Thus, it is necessary to specify the fields where full-text search will be available and the associated setup, namely all necessary configurations, indexes definitions and other relevant details.  

| **Index**           | IDX01                                  |
| ---                 | ---                                    |
| **Relation**        | Relation where the index is applied    |
| **Attribute**       | Attribute where the index is applied   |
| **Type**            | B-tree, Hash, GiST or GIN              |
| **Clustering**      | Clustering of the index                |
| **Justification**   | Justification for the proposed index   |
| `SQL code`                                                  ||


### 3. Triggers
 
> User-defined functions and trigger procedures that add control structures to the SQL language or perform complex computations, are identified and described to be trusted by the database server. Every kind of function (SQL functions, Stored procedures, Trigger procedures) can take base types, composite types, or combinations of these as arguments (parameters). In addition, every kind of function can return a base type or a composite type. Functions can also be defined to return sets of base or composite values.  

| **Trigger**      | TRIGGER01                              |
| ---              | ---                                    |
| **Description**  | Trigger description, including reference to the business rules involved |
| `SQL code`                                             ||

### 4. Transactions
 
> Transactions needed to assure the integrity of the data.  

| SQL Reference   | Transaction Name                    |
| --------------- | ----------------------------------- |
| Justification   | Justification for the transaction.  |
| Isolation level | Isolation level of the transaction. |
| `Complete SQL Code`                                   ||


## Annex A. SQL Code

> The database scripts are included in this annex to the EBD component.
> 
> The database creation script and the population script should be presented as separate elements.
> The creation script includes the code necessary to build (and rebuild) the database.
> The population script includes an amount of tuples suitable for testing and with plausible values for the fields of the database.
>
> This code should also be included in the group's git repository and links added here.

### A.1. Database schema

### A.2. Database population


---


## Revision history

Changes made to the first submission:

***
GROUP2111, DD/MM/2021
 
* Bruno Rosendo, up201906334@fe.up.pt
* João Mesquita, up201906682@fe.up.pt
* Jorge Costa, up201706518@fe.up.pt
* Rui Alves, up201905853@fe.up.pt