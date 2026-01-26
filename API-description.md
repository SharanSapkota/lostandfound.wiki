# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course, and some insight into the (imaginary) microservice architecture it will be a part of. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

<h3>Chapter GOALS:</h3>
<ol>
<li>Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API would be used as part of a larger architecture</li>
</ol>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this Chapter. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API description
## Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the API you are going to implement. Also describe the larger imaginary architecture that would exist around that API - while you do not need to implement these other components, they will be helpful in imagining context for your API. Your API will be a component that stores, and offers an interface to, some important data in the larger ecosystem. Think about a larger system, and then take out one key piece to examine - this will be your API.

Describe the API briefly and comment what is the main functionality that it exposes. Focus in the API not in any specific application that is using this API. Take into account that in the end, a Web API is an encapsulated functionality as well as the interface to access that functionality. Remember that your API is just one part of a larger machine. It does not need to do everything. There will be other components in the system to do those things. This course focuses on creating a small API in detail - thinking too big from the start will drown you in work later. 

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] This API could exist as part of an online learning environment system where it is responsible for offering discussion forum features that can be included in other components of the learning environment. For example, a programming task (managed by a different component) can include its own discussion board managed by the discussion forum API[...]“</em>

</bloquote>

</details>

---

:pencil2: The Lost and Found Web API provides functionality for publishing and managing lost-item and found-item reports within an organization (like university of) or community. The API exposes a structured way to store and retrieve information about reported items, including item descriptions, locations, timestamps, categories, images, and current status. Users can submit claims for items that they believe belong to them, and administrators can review and approve or reject these claims to prevent fraudulent ownership requests.

The main goal of the API is to act as a backend service that centralizes all lost and found data, and provides a consistent interface for different clients and services to interact with that data. The API supports operations such as creating reports, browsing items, searching/filtering, submitting claims, and managing approval workflows. Authentication is required for actions such as posting reports and claiming items, while read-only access to public listings may be available depending on system rules.

This API could exist as one part of a larger Lost & Found ecosystem, where other components handle tasks outside the scope of the core API. For example, a web or mobile client could provide a user-friendly interface for students and staff to post and browse reports, while an auxiliary microservice could send notifications when a claim is submitted or when an administrator makes a decision. Additional imaginary components could include a camera-based kiosk, an analytics dashboard, or integrations with email/SMS systems. The Lost and Found Web API focuses on being the authoritative data store and workflow engine for the lost and found process.

---


## Main concepts and relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Identify and define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

:pencil2: # Main Concepts

This API focuses on managing reports of missing and discovered property, and validating ownership through a claim-and-approval workflow.

---

## User
A registered person in the system. Users can create lost/found reports and submit claims. A user also has a role (**regular user** or **administrator**).

---

## Item Report
A report describing an item that is either **Lost** or **Found**.  
It contains:
- item details (**title, description, category**)
- context (**time and location**)
- optional images
- status (**open, under review, resolved/returned**)

---

## Claim
A request created by a user to claim ownership of a reported item.  
A claim contains supporting information (proof description / identifying features) and has a decision status:
- **pending**
- **approved**
- **rejected**

---

## 🛡️ Admin Review (Moderation Decision)
A review action performed by an administrator on a claim.  
It records:
- who reviewed the claim
- when it was reviewed
- the decision (**approve / reject**) and an optional reason

---

## Category
A classification for item reports (e.g., electronics, keys, clothing). Categories help users browse and filter reports.

---

## Location
A place associated with an item report (where the item was lost or found).  
It can be stored as structured data (building/room) or as free text.

---

## Attachment (Image/Media)
Optional media linked to an item report to help identify the item. Attachments store file references and metadata.

---

# Relations Among Concepts

- The system contains **0 or more Users**.
- A **User** can create **0 or more Item Reports**.
- Each **Item Report** is created by **exactly 1 User** (the reporter).
- Each **Item Report** is either **Lost** or **Found**.
- Each **Item Report** belongs to **exactly 1 Category**, and each **Category** can have **0 or more Item Reports**.
- Each **Item Report** can have **0 or 1 Location**, and a **Location** can be referenced by **0 or more Item Reports**.
- An **Item Report** can have **0 or more Attachments**, and each **Attachment** belongs to **exactly 1 Item Report**.
- A **User** can submit **0 or more Claims**.
- Each **Claim** is submitted by **exactly 1 User** and targets **exactly 1 Item Report**.
- An **Item Report** can have **0 or more Claims**, but typically only **one claim can be approved**.
- Each **Claim** can have **0 or 1 Admin Review** (pending claims have no review yet).
- Each **Admin Review** is performed by **exactly 1 Administrator (User)** and refers to **exactly 1 Claim**.
- When a **Claim** is approved, the related **Item Report** may be marked as **resolved/returned**.

![Lost and Found ER Diagram](uploads/db.png)



---

## API consumers
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least one client and one service that could use your Web API. You must explain here what is the functionality provided by the client/service, and how it uses the Web API to implement this functionality. 
</bloquote>

</details>

---

:pencil2: # API Uses (Client and Service)

This section describes example components that would use the **Lost & Found Web API**, including one human-facing client and one machine-to-machine auxiliary service.

---

## Client: Lost & Found Web Application (Human-facing)

The **Lost & Found Web Application** is the main user interface for students/staff to interact with the system.  
It allows people to report lost and found items and manage the claiming process.

### Functionality Provided
Users can:
- Register / log in to the system
- Create **Lost Item** and **Found Item** reports
- Browse and search available item listings
- Submit a **Claim** for an item they believe belongs to them
- View the status of their claims (pending / approved / rejected)

### How it Uses the Web API
The client communicates with the API to:
- **Authenticate users** (registration and login)
- **Create and view item reports**
- **Search and filter items** using API queries
- **Submit claim requests** linked to a specific report
- **Display claim decisions** made by an administrator

---

## Service: Automatic Archival / Cleanup Service (Machine-to-machine)

The **Automatic Archival / Cleanup Service** is an auxiliary microservice that runs in the background without a UI.  
Its goal is to keep the system clean by automatically managing old reports that have been open for too long.

### Functionality Provided
The service performs scheduled maintenance such as:
- Checking item reports that have been **open for more than 30 days**
- Automatically marking old reports as **archived** or **expired**
- Optionally removing or hiding old reports from the default listing

### How it Uses the Web API
The service uses the API to:
- Periodically fetch reports and filter them based on creation date and status
- Update old reports by changing their status to **archived/expired**
- Ensure that outdated reports do not remain active forever

---

 **Summary:**  
- The **Web Client** is used directly by humans to create reports and submit claims.  
- The **Archival/Cleanup Service** runs automatically to maintain data quality over time.
API Uses (Client and Service)

This section describes example components that would use the **Lost & Found Web API**, including one human-facing client and one machine-to-machine auxiliary service.

---

## Client: Lost & Found Web Application (Human-facing)

The **Lost & Found Web Application** is the main interface for students/staff to interact with the system.  
It provides a simple UI that lets users report items, search listings, and claim belongings.

### Functionality Provided
Users can:
- Register / log in to the system
- Create **Lost Item** and **Found Item** reports
- Browse and search for items (by keyword, category, or location)
- Submit a **Claim** for an item they believe is theirs
- Track the status of their reports and claims (pending / approved / rejected)

### How it Uses the Web API
The client communicates with the API to:
- **Authenticate users** (register + login)
- **Create item reports** (lost/found)
- **Fetch lists of reports** for browsing and searching
- **Submit claim requests** linked to an item report
- **Display status updates** when an admin approves or rejects a claim

---

### How it Uses the Web API
The service uses the API to:
- Detect newly created claims or status updates (via polling or scheduled checks)
- Retrieve the relevant user + item details
- Optionally store a notification log for debugging and monitoring

---

 **Summary:**  
- The **Web Client** is built for humans to create reports and submit claims.  



## Related work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Provide a link to the API documentation. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection with examples from the API. 

Finally, provide at least one example client that uses this API explaining a bit what it is doing and how it is using the API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---



:pencil2: *# 🔎 Related Work

## Example API: Deliverback Lost & Found API
Documentation link:  
https://deliverback.com/developers/docs/  

Deliverback provides a Lost & Found API aimed at businesses (e.g., hotels, airports) to manage lost property. The API supports storing item reports with descriptions and photos, organizing items, tracking the item lifecycle, and supporting item recovery workflows. It also includes authentication using an API key and exposes structured endpoints for item management.  

## Functionality Provided
The Deliverback API can be used to:
- Register lost/found items with details and images
- Categorize and search items
- Track item status through a recovery process
- Support return workflows (e.g., handling item requests and updates)

## API Classification
This API can be classified as a **CRUD-style REST API**, because it is resource-based and uses standard HTTP operations to manage data entities such as lost items. Clients interact with the system by performing create/read/update actions on these resources instead of calling RPC-style functions.

## Example Client Using This API
A typical client using this API is an **admin dashboard** for staff at a hotel or organization. The dashboard retrieves item reports from the API to display lost/found listings, and staff members can update item status when items are returned or resolved. This allows the organization to manage the full lost-and-found process through API calls while providing a user-friendly interface for employees.


---

# Use of AI

---

:pencil: # Use of AI Tools

AI tools were used during the planning and documentation phase of this project to support understanding and organization of ideas.

ChatGPT was used to:
- Help structure the project plan and wiki sections
- Assist in designing the database schema and relationships to avoid future reworks and refining the system design.
- Review and refine explanations written by the students

All design decisions, project ideas, and technical choices were made by the students.  
The AI tool was used only as a support tool for brainstorming, learning, and improving documentation quality, not for automatic code generation or completing the project independently.

---


# Resources allocation

| **Task** | **Student** | **Estimated time** |
|:------:|:----------:|:------------------:|
| Project setup (repos + wiki + Django env + CI basics) | Ram Sharan Sapkota | 8h |
| Database design + ER diagram (DBML) + model planning | Sujith Srinivasan | 10h |
| Django REST Framework setup + project structure | Ram Sharan Sapkota | 12h |
| User authentication (register/login, JWT/session, permissions, roles) | Ram Sharan Sapkota | 18h |
| Item Reports API (Lost/Found CRUD, filtering/search, validation) | Sujith Srinivasan | 22h |
| Claims API (submit claim, prevent duplicates, claim status flow) | Sujith Srinivasan | 18h |
| Admin workflow (approve/reject claims, update item status, audit info) | Ram Sharan Sapkota | 16h |
| Attachments/images support (upload, storage, linking to reports) | Sujith Srinivasan | 14h |
| Auxiliary service (auto-archive after 30 days: scheduled job + logs) | Sujith Srinivasan | 16h |
| Client UI (basic pages + API integration + admin views) | Ram Sharan Sapkota | 20h |
| Testing (unit + API tests) + documentation + final report polishing | Both | 24h |
