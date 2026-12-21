# Session Overview

This set of notes covers the foundations of data modeling: how to describe data, entities, attributes, and relationships, and how those ideas map to relational tables.
It also compares spreadsheets with databases, introduces relational and non-relational systems, and explains why SQL knowledge and engineering judgment still matter when using AI-generated queries.
The final section summarizes the learning path, preparation, and participation practices.

## Data and data modeling

Data is information, whether it is already organized or not. Data modeling is the work of deciding how to structure that information, how its pieces relate, where it should be stored, and how it will be retrieved for its intended use.

A model should reflect both the data and the work you need to do with it. That includes the CRUD operations:

- Create — add data
- Read — retrieve data
- Update — change data
- Delete — remove data

Data should make sense in relation to what you are storing and what you need to do with it.

### Storage choices affect access

The way you store data can make some operations easier than others. For example, an array generally needs a contiguous block of memory, while a linked list can connect nodes stored in separate locations. Neither structure is universally best: the choice depends on the problem and the operations you need. A priority queue, for instance, may suit a task where you need to retrieve the highest-priority item.

The same principle applies to data modeling: a model should support the system’s access patterns, not merely hold information.

### Data modeling and system design

System design is a broad, qualitative topic. Its scope is deferred to later high-level design (HLD) discussions. The data-modeling sequence starts with SQL and keys, normalization, and ERD concepts—entities, relationships, and attributes—before moving to topics such as SQL internals, indexing, and efficient queries.

**Key takeaway:** A useful data model represents the data, its relationships, and the ways the system needs to access and change it.

## Entities, entity types, attributes, and relationships

An entity is an individual thing represented in a system. It can be physical, such as a phone or a potato, or virtual, such as an order recorded by an online store.

An entity type is a category for entities that share a set of properties. An attribute is a property recorded about an entity. A relationship records how entities are connected—for example, which batch a student belongs to.

A simple relational-table analogy is:

| Data-model concept | Common table analogy |
|--------------------|---------------------|
| Entity type        | Table               |
| Entity              | Row                 |
| Attribute          | Column               |

The analogy is useful for introductory modeling, though the terms are not identical in every modeling context.

### Example: students and batches

A student and a batch are different entity types. A student record might include a student ID, name, attendance, problem-solving percentage, and batch ID. A separate batch table can hold the batch ID, batch name, and other details such as the instructor.

The Batch ID in the student record connects the student to a batch. This captures the relationship rather than repeating all batch details in every student row.

### Example: grocery inventory

For a simple grocery inventory, a Products table could contain:

| Column | Purpose |
|--------|---------|
| id     | Unique identifier for each product |
| name   | Product name, such as potato or onion |
| stock  | Quantity in stock, with a unit such as kilograms |
| price  | Price, with a currency such as rupees |

Here, potato and onion are entities; Products is the entity type; and name, stock, and price are attributes. A broader name such as Products can accommodate more product types than Vegetables, though a real system might use separate tables or a category field depending on its requirements.

A business or app name such as Instamart or Blinkit would generally be a database name, not a table name. The database can contain tables for products and other entity types.

**Key insight:** Choose entity types that represent the things you are modeling, rather than naming them after a single attribute or a particular business.

**Key takeaway:** Entities are the individual things, attributes describe them, and relationships connect them to other entities.

## Spreadsheets, databases, and DBMSs

A Google Sheet or Excel spreadsheet can count as a database in the broad sense if it stores information in a meaningful, organized way for a use case. For example, a sheet with clear headers and one student per row can organize student information.

That does not make a spreadsheet equivalent to a traditional database system. Spreadsheets are useful for many small-scale tasks, but can become harder to manage as data, users, and requirements grow.

### Where spreadsheets can become difficult

- **Efficiency at scale:** Many spreadsheet operations must inspect rows to find or calculate values. Performance depends on the software, data, and workload, but larger datasets and more complex operations can make retrieval slower.
- **Relationships:** Connecting records across sheets requires reliable identifiers and lookups. Databases provide more structured ways to represent relationships.
- **Data integrity:** A value can have the right format and still be invalid in context. For example, a numeric batch ID may refer to no existing batch.
- **Concurrent updates:** Collaborative spreadsheets allow simultaneous editing, but they are not a substitute for database transaction guarantees when multiple related changes must be coordinated.
- **Access control:** Sharing controls may not provide the same fine-grained permissions as database systems, such as role-based access control.
- **Redundancy:** Copying information across sheets or rows can lead to inconsistent versions if one copy changes and another does not.

A spreadsheet can calculate an average by adding values and dividing by the count; spreadsheet functions can perform this calculation. The calculation may be simple, while the harder questions are whether the inputs are valid and whether the sheet remains a suitable place to manage the data.

## Database and DBMS

A database is a collection of related data. An education platform, for example, might store student, batch, and chapter data. “Related” matters: a database holds data that belongs together in a meaningful domain.

A database management system (DBMS) is the software used to manage that data. It supports operations such as creating, retrieving, updating, and deleting records, and processes requests made through queries.

- **Database:** the related data
- **DBMS:** the software that manages it

DBMSs provide mechanisms for concerns such as concurrent updates, integrity, and access control. They help manage these concerns; they do not guarantee that every possible problem disappears.

### Example: concurrent withdrawals

Suppose an account has a balance of 10 lakhs and two withdrawals are initiated at nearly the same time: one for 9.5 lakhs and one for 2 lakhs. If both operations act on the same original balance without being coordinated, the system may allow an invalid result. Database systems need mechanisms to coordinate concurrent operations so related updates do not leave the account in an unintended state.

**Key takeaway:** Spreadsheets are useful for simpler data tasks; as relationships, scale, validation, concurrent updates, and access controls become more important, a DBMS is a better fit.

## Relational and non-relational databases

A relational database organizes data in tables, with rows representing records and columns representing fields. Tables often represent entity types, and relationships can be represented through keys.

A non-relational database does not require data to follow the relational table model. It can organize data in other ways, and relationships need not be represented in the same way as in a relational database.

Do not conflate these categories with structured and unstructured data:

- Relational vs. non-relational describes how a database organizes data; structured vs. unstructured describes the data’s organization.

A file can have a defined format without being stored in a relational database. For example, a video format can specify properties such as resolution and encoding. Also, storing a file is not necessarily the same as storing it in a database; it may be kept in file or object storage.

MongoDB was given as an example of a non-relational database that can store structured data in documents. Non-relational does not automatically mean unstructured.

An RDBMS is a database management system that manages data according to the relational model. Related concepts introduced for later study include ACID properties, permissions such as granting and revoking access, keys, and normalization.

**Key takeaway:** Relational versus non-relational is about the data model, not whether the data is structured.

## Relational-table rules and design choices

Relational tables use named columns to describe records. A column has a defined data type, and its values should conform to that type. But having the right type or format does not prove that a value is valid in context.

### Primary keys identify rows

A primary key uniquely identifies a row. For example, two students might share the same name and have similar attendance values; a student ID distinguishes their records. In practical SQL tables, uniqueness needs to be enforced—for example, with a primary-key constraint.

Other key concepts, including foreign and composite keys, were named as part of the data-modeling sequence. A student’s batch ID is an example of a value used to connect related records.

### Atomic values and multi-valued attributes

In relational design, an attribute is generally intended to hold one value of its defined type rather than a collection of independently meaningful values. The important design question is whether the pieces need to be queried or managed separately.

Suppose a student can have several phone numbers:

- Adding a fixed secondary_phone_number column may work if there is a small, predictable number of phone numbers, but many records may leave that column empty.
- Storing numbers in one comma-separated string avoids extra columns but makes it harder to search for, validate, or update an individual number.
- A separate phone-number table, with one number per row associated with the student’s ID, represents the one-to-many relationship directly.

A comma-separated list is one string value at the database type level, but it still contains multiple independently meaningful numbers. If you need to handle those numbers individually, storing them together is inconvenient.

The same trade-off applies when an expense can belong to several categories. Creating a column for every possible category can leave many cells empty; packing the categories into one field can make individual categories harder to query or update.

There may be several workable designs. Choose based on how the data will be queried, updated, and maintained.

### Row and column order

Relational data is understood through column names, not an assumed position. Query output follows the selected columns in the query’s select list. `SELECT *` commonly presents columns in the table’s defined order, but applications should not rely on positions when a stable output layout matters.

Row order is not guaranteed unless you explicitly sort the results. Use an `ORDER BY` clause whenever the output order matters.

**Key takeaway:** Use keys to identify and connect records, choose fields that fit how values will be used, and specify sorting explicitly when order matters.

## SQL, AI-generated queries, and engineering ownership

AI tools can help write SQL, but engineers still need enough SQL and data knowledge to judge whether a query is correct and appropriate for its context. Query results depend on the data and schema, including data quality, conditions, and relevant indexes. Generated queries and their outputs still need review—especially when large datasets make correctness and performance consequential.

Review an AI-generated query for:

- **Correctness:** Does it return the intended result?
- **Fit for the use case:** Does it match the requirements and context?
- **Data assumptions:** Does it make sense for the actual schema and data?
- **Potential impact:** Could an error affect many users, block a feature, or harm revenue?

For example, a faulty query deployed as part of a payment app feature during a high-traffic period could have serious consequences.

AI can write the query; you still need to understand and review it.

This is a question of ownership. An agent cannot be held accountable for a mistake that reaches production. The engineer using the agent must stand behind the decision, review the result, and consider whether the instructions, context, or tools were inadequate if the result is wrong. “AI did it” is not an acceptable explanation for a production problem.

Agents can also miss relevant information in retrieved context or fail to handle large amounts of information reliably. Their outputs need monitoring; evaluations (“evals”) were noted as part of that work, though the details were not developed here.

**Key takeaway:** You do not have to write every query by hand, but you remain responsible for validating and owning the queries you use.

## Learning path and participation

### Preparation and scope

Hands-on practice is planned in MySQL using a rental-store sample dataset. This module will discuss database choices and concepts but will not include hands-on MongoDB work. Practical work on HLD concepts is expected in the later capstone project module.

The core data-modeling and HLD material is the focus here, not every database feature. For example, MySQL supports a native JSON data type; PostgreSQL supports JSON/JSONB and can support vector search through extensions such as pgvector. These features may be relevant to particular projects, but they are outside the immediate focus of the module.

### Questions and feedback

Cohorts can include learners with very different levels of experience. A question that seems basic to one person may be important to another. Ask at natural pauses—for example, when the group is asked whether a topic is clear—rather than interrupting an explanation.

Use Zoom’s thumbs-up reaction when asked to confirm that the audio or explanation is clear. If a discussion is not relevant to the whole cohort or would take too long, it can be deferred until the end.

Submit feedback at the end of each session, whether the experience went well or poorly. Feedback helps set the depth of explanation in later sessions; the topics themselves remain the same. Be candid so the feedback reflects the cohort’s experience as a whole.

**Key takeaway:** Review SQL basics, ask questions at natural pauses, and give candid feedback so the level of explanation can be adjusted.

## Quick reference

- **Data modeling:** Structure data, represent relationships, and support the operations and access patterns you need.
- **Entity:** One thing being represented. **Entity type:** A category of similar things. **Attribute:** A property of an entity.
- **Database vs. DBMS:** The database is the related data; the DBMS is the software that manages it.
- **Relational vs. non-relational:** A distinction in how data is organized—not a distinction between structured and unstructured data.
- **Primary key:** Uniquely identifies a row. Use explicit relationships to connect records.
- **Multi-valued data:** If individual values need to be queried or updated separately, consider representing them separately rather than packing them into one string.
- **Ordering:** Row order is not guaranteed without `ORDER BY`.
- **AI-generated SQL:** Check correctness, fit, data assumptions, and potential impact; you remain accountable for what you deploy.
- **Preparation:** Review basic SQL, joins, and subqueries.