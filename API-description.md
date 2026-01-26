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

:pencil2: The Lost and Found Web API provides a RESTful interface for storing and managing lost-item and found-item reports in a community (e.g., a university campus). It exposes addressable resources for items and claims, allowing authenticated users to create reports (lost/found), browse and search listings, and submit a claim for an item they believe is theirs. The API also supports an approval workflow where administrators can review claims and mark items as returned or keep them available.

This API is intended to be one component in a larger Lost & Found system. Around it could exist a human-facing web/mobile client for posting and browsing items, an admin moderation UI for reviewing claims, and an auxiliary microservice for notifications (email/SMS) or automatic matching between lost and found reports. The API’s responsibility is to act as the authoritative data store and workflow interface for lost items, found items, and claims—while other components handle presentation, messaging, and optional automation.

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

:pencil2: Main Concepts

This API focuses on managing reports of missing and discovered property, and validating ownership through a claim and approval workflow.

Concepts
User

A registered person in the system. Users can create lost/found reports and submit claims. A user also has a role (regular user or administrator).

Item Report

A report describing an item that is either Lost or Found. It contains item details (title, description, category), context (time and location), optional images, and a status (open, under review, resolved/returned).

Claim

A request created by a user to claim ownership of a reported item. Claims contain supporting information (proof description / identifying features) and have a decision status (pending, approved, rejected).

Admin Review (Moderation Decision)

A review action performed by an administrator on a claim. It records who reviewed it, when, and whether it was approved or rejected (optionally with a reason).

Category

A classification for item reports (e.g., electronics, keys, clothing). Categories help users browse and filter reports.

Location

A place associated with an item report (where the item was lost or found). It can be structured (building/room) or stored as free text.

Attachment (Image/Media)

Optional images or other media linked to an item report to help identify the item. Attachments store file references and metadata.

Relations Among Concepts

The system contains 0 or more Users.

A User can create 0 or more Item Reports.

Each Item Report is created by exactly 1 User (the reporter).

Each Item Report is of exactly one type: Lost or Found.

Each Item Report belongs to exactly 1 Category, and each Category may have 0 or more Item Reports.

Each Item Report is associated with 0 or 1 Location, and a Location can be referenced by 0 or more Item Reports.

An Item Report can have 0 or more Attachments, and each Attachment belongs to exactly 1 Item Report.

A User can submit 0 or more Claims.

Each Claim is submitted by exactly 1 User and targets exactly 1 Item Report.

An Item Report can have 0 or more Claims, but typically only one claim can be approved.

Each Claim can have 0 or 1 Admin Review (pending claims have no review yet).

Each Admin Review is performed by exactly 1 Administrator (User) and refers to exactly 1 Claim.

When a Claim is approved, the related Item Report may be marked as resolved/returned.

classDiagram
  class User {
    role: user|admin
  }

  class ItemReport {
    type: lost|found
    status: open|review|resolved
  }

  class Claim {
    status: pending|approved|rejected
  }

  class AdminReview {
    decision: approve|reject
  }

  class Category
  class Location
  class Attachment

  User "1" --> "0..*" ItemReport : creates
  Category "1" --> "0..*" ItemReport : classifies
  Location "0..1" --> "0..*" ItemReport : referencedBy
  ItemReport "1" --> "0..*" Attachment : has
  User "1" --> "0..*" Claim : submits
  Claim "0..*" --> "1" ItemReport : targets
  Claim "1" --> "0..1" AdminReview : reviewedBy
  User "1 (admin)" --> "0..*" AdminReview : performs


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

:pencil2: *Write your text here*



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



:pencil2: *Write your text here*

---

# Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

---


# Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|||| 
|||| 
|||| 
|||| 
|||| 