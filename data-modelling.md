# Session Overview

These notes cover attribute types and derived values; how superkeys, candidate keys, and primary keys differ; and how to choose identifiers for a database. They also explain foreign-key relationships, deletion choices, normalization, and functional dependencies.

## Attribute types and derived values

An attribute is a property of an entity stored in a database. How you classify an attribute depends on how the system represents and uses it.

A simple attribute is treated as one value for the use case. An email address, for example, can be simple if the system handles it as a whole. A composite attribute can be split into meaningful parts: an address might have city, state, and ZIP code; a name might have first, middle, and last names.

Whether something is simple or composite depends on the use case. A person’s name could be handled as one value or broken into parts.

A single-valued attribute has one value for an entity, such as a student’s roll number. A multivalued attribute can have several values, such as a person’s phone numbers.

A derived attribute is calculated from other attributes. For example, age can be derived from date of birth (DOB). Other classifications mentioned include stored attributes, key attributes, and null or optional attributes.

### Should you store age or calculate it?
For a typical application, storing DOB and calculating age when needed avoids having to keep an age value current. If you store age directly, it becomes stale over time; keeping it correct would require updates, such as a recurring job.

But the right design depends on the requirement. If a high-traffic page must display age for thousands of people at once, precomputing age may reduce repeated calculations. If you store it, you still need a way to keep it correct. For a competitive exam, for example, age might be used as a tie-breaker after marks and negative marks. The design must account for when age is evaluated, as well as the performance needs of the results page.

Key insight: There is no universally best choice at the high-level design stage; the use case determines whether to derive or store a value.

Key takeaway: Classify attributes according to how the system uses them, and choose between storing and deriving a value based on correctness and workload.

## Superkeys, candidate keys, and primary keys

A key is an attribute or set of attributes used to uniquely identify a row. A key can be simple (one attribute) or composite (multiple attributes used together).

The terms superkey, candidate key, and primary key describe different levels of uniqueness and minimality:

- A superkey is any attribute set that uniquely identifies a row. It may include unnecessary attributes.
- A candidate key is a minimal superkey: it uniquely identifies a row, and removing any attribute would make it stop doing so.
- A primary key is the candidate key chosen as the table’s main identifier.

For example, suppose student_id and roll_number are each unique in a student table:

- `student_id` and `roll_number` are each candidate keys.
- `(student_id, date_of_birth)` is a superkey, but not a candidate key: `date_of_birth` is unnecessary for uniqueness.
- `(student_id, roll_number)` is also not a candidate key, because either attribute identifies the row on its own.

The test for a candidate key is: Does the attribute set uniquely identify rows, and is every attribute in the set necessary?

If a set already contains a unique identifier, adding more attributes does not stop it being unique; it just makes the set larger than necessary.

Every primary key is a candidate key, and every candidate key is a superkey. A table can have multiple candidate keys, but only one is selected as its primary key.

A primary key must be unique and not NULL: every row must have a value, and no two rows can share the same primary-key value. Other candidate keys may be enforced with UNIQUE constraints, but the treatment of NULL in those constraints varies by database.

Key takeaway: A primary key is the chosen minimal identifier; uniqueness alone makes a set a superkey, not necessarily a candidate key.

## Choosing a primary key and generating IDs

A primary key should uniquely identify each row and be non-null. In practice, it should also be stable and reasonably efficient to store and look up. A user-controlled value such as an email address may be unique, but it can change. If it is used as a primary key, updates may also require maintaining indexes and related references.

A common choice is a surrogate key: an identifier created for database use rather than taken from the record’s business data. For example, a system-generated ID can be used as the primary key while email remains a separate, changeable attribute. This is a design preference, not an absolute rule: a natural identifier can be appropriate if it is stable and suitable.

Primary keys are commonly indexed. Indexes need storage and maintenance, and larger keys can increase those costs. Databases often use tree structures such as B-trees or B+ trees, but implementation details vary. A primary key also does not mean query results are automatically sorted by it; results are ordered only when a query explicitly requests sorting.

Watch out: “Primary keys should never be strings” is too absolute. Consider the key’s size, stability, type, and workload. Where supported, a native UUID type is distinct from storing the UUID’s textual form as a string.

### Auto-increment IDs and UUIDs

An auto-incrementing ID assigns the next value when a row is inserted. This is straightforward when one system coordinates ID generation. If independent systems each generate IDs from their own counters, they could assign the same number to different records.

A UUID is an identifier that can be generated independently across systems, without relying on one shared incrementing sequence. UUIDs are commonly shown as hexadecimal text with hyphens; that textual form is 36 characters long. Depending on the UUID version and generator, UUID generation uses randomness or other information. Collisions are not impossible in principle, but are extraordinarily unlikely for ordinary applications.

Key insight: Auto-increment can work well in a centralized system. When independent systems need to generate IDs, they need coordination or a collision-resistant alternative such as UUIDs.

Key takeaway: Prefer a primary key that is stable and suitable for the system; choose an ID-generation method that fits how many systems create records.

## Foreign keys and table relationships

A foreign key is an attribute, or set of attributes, in one table that refers to a key in another table. The referenced table is the parent; the table holding the reference is the child. The referenced parent column is generally a primary key or otherwise unique.

For example, a customer can have many orders:

- `Customers` stores each customer once, identified by `customer_id`.
- `Orders` stores each order, identified by `order_id`, and includes `customer_id` to say which customer placed it.
The foreign key does not have to be the child table’s primary key. Many orders can refer to the same customer, so the foreign-key value in Orders can repeat.

To add a student to an existing batch, for example, look up the batch’s identifier—perhaps by searching for batch C22—and use that identifier in the student row’s batch foreign-key field. The database can generate the student’s own primary key independently.

Watch out: A foreign key does not exist to prevent joins or cross joins. It enforces valid references between rows; it does not require the child-side values to be unique.

Key takeaway: A foreign key connects a child row to a valid parent row, and many child rows may refer to the same parent.

## Deleting related data

A foreign key protects referential integrity: a child row should not refer to a parent row that does not exist. If child rows still refer to a parent, a database will typically reject deleting that parent unless the foreign-key rule specifies what should happen.

One option is to delete dependent child rows first, then delete the parent. Another is to configure ON DELETE CASCADE, which deletes referencing child rows automatically when the parent is deleted:

FOREIGN KEY (customer_id)
REFERENCES customers(id)
ON DELETE CASCADE
Cascading deletion is a hard delete: the rows are physically removed. Use it only when removing those child records is appropriate. For example, deleting orders along with a customer may be unsuitable if the orders must remain available as business or financial records.

Other choices include:

- **Soft delete:** Keep the row but mark it as inactive or deleted, for example with an `is_active` flag. Queries can exclude inactive rows while the record remains available.
- **Retain records without retaining identity:** Remove or anonymize personal details while preserving historical transactions, possibly associating them with a placeholder or pseudonymous record.
In one customer-and-orders example, customer details could be removed while orders are retained and reassigned to a shared dummy user. This preserves order history without maintaining a separate dummy customer record for every deletion. Deletion requirements should account for what data must be removed, what must be retained, and how relationships should be handled.

Key takeaway: Decide what must be deleted and what must remain before choosing between cascading deletion, soft deletion, or retaining anonymized history.

## Normalization and data consistency

Normalization organizes related data to reduce unnecessary duplication. For example, instead of copying customer details into both an orders table and a wishlists table, you can store those details once and let other tables refer to the customer.

The main concern is not just storage space. If the same fact is copied into many places, every copy must be updated when that fact changes. Missing one update can leave contradictory values. A single authoritative copy makes it clearer which value to trust.

Key insight: Duplication can create discrepancies. The bigger cost is maintaining consistency, not simply using more storage.

This is similar to the DRY principle (“Don’t Repeat Yourself”) in software. If the same prime-number logic is copied into ten places, a bug fix must be made in every copy; a missed copy can keep behaving incorrectly. Shared data and shared code both benefit from avoiding unnecessary repetition.

Normalization also gives you a framework for deciding where new information belongs: should it be an attribute in an existing table, or should it go in a separate table connected by a foreign key? For example, an online store that initially stores contact details with each order might later add a separate users table and reference users from orders.

Normalization is guidance, not an absolute rule. Retrieving related data may require joins; in a distributed system, related data may be held in separate databases, requiring cross-database work or extra API calls. That performance consideration is separate from the consistency benefits of reducing redundant data.

Key takeaway: Normalization helps reduce inconsistent copies of facts; data organization and retrieval performance are related but separate design considerations.

## Functional dependencies

A functional dependency describes how one attribute—or a set of attributes—determines another. It is written with an arrow:

X → Y
This means that a given value of X determines one value of Y.

If student_id uniquely identifies a student, it determines that student’s name:

student_id → student_name
The reverse may not hold:

student_name ↛ student_id
Different students can share a name, so a name alone may not identify a student. But if roll numbers are unique, each roll number belongs to one student and can determine that student’s ID. If student_id, email, and roll number are each unique, each can determine the others:

student_id → email
student_id → roll_number
email → student_id
roll_number → student_id
A unique identifier determines the other attributes in its row. A filter in a query can help avoid counting duplicates in a particular result, but it does not fix conflicting copies of the same fact in the underlying data.

Key takeaway: An attribute determines another when one value of the first always corresponds to one value of the second; uniqueness is what lets an identifier determine the rest of a row.

## Quick reference

- **Simple vs. composite attribute:** One value vs. meaningful subparts; depends on the use case.
- **Single-valued vs. multivalued:** One value per entity vs. several values.
- **Derived attribute:** Calculated from other data; store it only when the use case justifies the maintenance.
- **Superkey → candidate key → primary key:** Unique set → minimal unique set → chosen minimal identifier.
- **Primary key:** Unique, non-null, and ideally stable and efficient.
- **Surrogate ID:** Database-owned identifier; can be auto-incrementing or generated another way.
- **Auto-increment:** Straightforward with coordinated generation; independent counters can collide.
- **UUID:** Useful when systems generate IDs independently; collisions are extraordinarily unlikely, not impossible.
- **Foreign key:** Child-table reference to a parent key; child values can repeat.
- **ON DELETE CASCADE:** Automatically removes dependent child rows; use only when that deletion is intended.
- **Normalization:** Reduces redundant copies to help prevent inconsistencies.
- **Functional dependency:** `X → Y` means a value of `X` determines one value of `Y`.
