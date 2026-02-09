# Important information for Deadline 2


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 2** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section students must design and implement the database structure (mainly the data model).

In this section you must implement:
<ul>
<li>The database table structure.</li>
<li>The data models (ORM)</li>
<li>Data models access methods (if needed)</li>
<li>Populating the database using the models you have created</li>
<ul>
</bloquote>
<strong>In this section you should aim for a high quality small implementation instead of implementing a lot of features containing bugs and lack of proper documentation.</strong>
<h3>SECTION GOALS:</h3>
<ol>
<li>Understand database basics</li>
<li>Understand how to use ORM to create database schema and populate a database</li>
<li>Setup and configure database</li>
<li>Implement database backend</li>
</ol>
</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# Database design and implementation

## Database design
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe your database. The documentation must include:
<ul>
<li>A name and a short description of each database model. Describe in one or two sentences what the model represents.</li>
<li>An enumeration of the attributes (columns) of each model. Each attribute must include:
	<ul>
		<li>Its type and restrictions (values that can take)</li>
		<li>A short description of the attribute whenever the name is not explicit enough. E.g. If you are describing the users of a "forum", it is not necessary to explain the attributes "name", "surname" or "address" </li>because their meanings are obvious.
		<li>Characteristics of this attribute (e.g. if it is unique, if it contains default values)</li>
	</ul>
</li>
<li>Connection with other models (primary keys and foreign keys)</li>
<li>Other keys</li>
</ul>
You can use the table skeleton provided below

For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: <a href="https://www.dbdesigner.net/">https://dbdesigner.net/</a>, <a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool">https://www.lucidchart.com/pages/tour/ER_diagram_tool</a>, <a href="https://dbdiffo.com/">https://dbdiffo.com/</a>

</bloquote>

</details>

---

:pencil2: *The table can have the following structure*

### User Table

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|Integer|>0|Primary identifier of the user|Primary Key, Auto increment|—|
|email|String|Must be unique|User email address used for login|Unique, Indexed|—|
|firstName|String|Not null|User first name|Required|—|
|lastName|String|Not null|User last name|Required|—|
|password_hash|String|Not null|Hashed password stored in database|Required|—|
|phone|String|Optional|User phone number|Nullable|—|
|is_active|Boolean|True or False|Indicates if the account is active|Default = True|—|
|role|String|user/admin|Role of the user in the system|Default = user|—|
|created_at|DateTime|—|Timestamp when record was created|Default value|—|
|updated_at|DateTime|—|Timestamp when record was last updated|Auto updated|—|

---

### FoundItem Table

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|Integer|>0|Primary identifier of the item|Primary Key|—|
|title|String|Not null|Short name of the found item|Required|—|
|description|String|Optional|Additional information about the item|Nullable|—|
|category|String|Optional|Category of the item|Nullable|—|
|location_found|String|Optional|Location where the item was found|Nullable|—|
|date_found|DateTime|Optional|Date when item was found|Nullable|—|
|image_url|String|Optional|URL or path to item image|Nullable|—|
|status|String|Predefined values|Current status of the item|Default = available|—|
|reported_by|Integer|Must exist in users.id|User who reported the item|Foreign Key|users.id|
|created_at|DateTime|—|Timestamp when record was created|Default value|—|
|updated_at|DateTime|—|Timestamp when record was last updated|Auto updated|—|

---

### ClaimRequest Table

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|Integer|>0|Primary identifier of the claim|Primary Key|—|
|item_id|Integer|Must exist in found_items.id|Item being claimed|Foreign Key|found_items.id|
|claimant_id|Integer|Must exist in users.id|User making the claim|Foreign Key|users.id|
|proof_details|String|Not null|Text proof of ownership|Required|—|
|proof_image_url|String|Optional|Image proof of ownership|Nullable|—|
|status|String|Predefined values|Current claim status|Default = pending|—|
|admin_id|Integer|Must exist in users.id|Admin reviewing the claim|Foreign Key|users.id|
|admin_note|String|Optional|Notes from admin|Nullable|—|
|pickup_code|String|Optional|Code used to verify pickup|Nullable|—|
|approved_at|DateTime|Optional|Timestamp of approval|Nullable|—|
|created_at|DateTime|—|Timestamp when record was created|Default value|—|
|updated_at|DateTime|—|Timestamp when record was last updated|Auto updated|—|

---

### PickupLog Table

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|Integer|>0|Primary identifier of the pickup record|Primary Key|—|
|claim_request_id|Integer|Must exist in claim_requests.id|Associated claim request|Foreign Key|claim_requests.id|
|item_id|Integer|Must exist in found_items.id|Item being picked up|Foreign Key|found_items.id|
|claimant_id|Integer|Must exist in users.id|User who picked up the item|Foreign Key|users.id|
|verified_by_admin_id|Integer|Must exist in users.id|Admin verifying the pickup|Foreign Key|users.id|
|counter_number|String|Optional|Pickup counter number|Nullable|—|
|pickup_code|String|Optional|Verification code used at pickup|Nullable|—|
|picked_up_at|DateTime|Not null|Time when item was collected|Required|—|
|remarks|String|Optional|Additional notes|Nullable|—|

# Database Relationships

## Tables
- users
- found_items
- claim_requests
- pickup_logs

---

## Relationships

### 1. users → found_items
- **Relationship:** One-to-Many  
- **Foreign Key:** `found_items.reported_by` → `users.id`  
- **Meaning:**  
  A user can report multiple found items, but each found item is reported by one user.

---

### 2. found_items → claim_requests
- **Relationship:** One-to-Many  
- **Foreign Key:** `claim_requests.item_id` → `found_items.id`  
- **Meaning:**  
  A found item can have multiple claim requests, but each claim request is for one item.

---

### 3. users → claim_requests (Claimant)
- **Relationship:** One-to-Many  
- **Foreign Key:** `claim_requests.claimant_id` → `users.id`  
- **Meaning:**  
  A user can submit multiple claim requests, but each claim request belongs to one claimant.

---

### 4. users → claim_requests (Admin Verification)
- **Relationship:** One-to-Many  
- **Foreign Key:** `claim_requests.admin_id` → `users.id`  
- **Meaning:**  
  An admin (user) can review multiple claim requests.

---

### 5. claim_requests → pickup_logs
- **Relationship:** One-to-One
- **Foreign Key:** `pickup_logs.claim_request_id` → `claim_requests.id`  
- **Meaning:**  
  A claim request can result in a pickup log entry when the item is collected.

---

### 6. found_items → pickup_logs
- **Relationship:** One-to-One  
- **Foreign Key:** `pickup_logs.item_id` → `found_items.id`  
- **Meaning:**  
  A found item may appear in pickup logs when collected.

---

### 7. users → pickup_logs (Claimant)
- **Relationship:** One-to-Many  
- **Foreign Key:** `pickup_logs.claimant_id` → `users.id`  
- **Meaning:**  
  A user can pick up multiple items.

---

### 8. users → pickup_logs (Admin Verification)
- **Relationship:** One-to-Many  
- **Foreign Key:** `pickup_logs.verified_by_admin_id` → `users.id`  
- **Meaning:**  
  An admin (user) can verify multiple pickups.

---

## Entity Relationship Summary

- A **User** can:
  - Report many found items
  - Submit many claim requests
  - Verify claim requests (admin role)
  - Pick up items
  - Verify pickups (admin role)

- A **Found Item**:
  - Belongs to one reporting user
  - Can have many claim requests

- A **Claim Request**:
  - Belongs to one item
  - Belongs to one claimant
  - May be reviewed by one admin
  - May generate a pickup log

- A **Pickup Log**:
  - References one claim request
  - References one claimant
  - Verified by one admin


![Lost and Found ER Diagram](uploads/db.png)
:pencil2: *Do not forget to include a diagram presenting the relations*

---
## Database implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
<li>The ORM models and functions</li>
<li>A <var>.sql dump</var> (or similar data structure) of a database or the <var>.db file</var> (if you are using SQlite). The provided document must contain enough information to replicate your database. You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>

<li>A README.md file containing:
	<ul>
		<li>All dependencies (external libraries) and how to install them</li>
		<li>Define database (MySQL, SQLite, MariaDB, MongoDB...) and version utilized</li>
		<li>Instructions how to setup the database framework and external libraries you might have used, or a link where it is clearly explained. </li>
		<li>Instructions on how to setup and populate the database.</li>
	</ul>
</li>
<li> If you are using python a `requirements.txt` with the dependencies</li>
</ol>

</bloquote>

</details>

---

:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

# Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 
ChatGPT was used to:

- Help brainstorm all columns and attributes needed for the database tables.

---

# Resources allocation 
|                               **Task**                              |                **Student**               | **Estimated time** |
| :-----------------------------------------------------------------: | :--------------------------------------: | :----------------: |
| Requirements review (identify entities, relationships, constraints) |            Ram Sharan Sapkota            |         3h         |
|          Draft ER diagram (tables, relations, cardinality)          |            Ram Sharan Sapkota and Mikko Kalliainen            |         4h         |
|                  DBML or schema definition writing                  |            Ram Sharan Sapkota            |         2h         |
|     Model field planning (data types, indexes, validation rules)    | Ram Sharan Sapkota, Mikko Kalliainen and Sujith Srinivasan |         3h         |
|                Review, corrections, and final version               |            Ram Sharan Sapkota and Sujith Srinivasan         |         2h         |
