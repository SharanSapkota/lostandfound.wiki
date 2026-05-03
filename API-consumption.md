# Important information for Deadline 5


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 5** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section your group must design, implement and test a client application that uses the RESTful API implemented by you. If you utilize HTML and JavaScript, it is mandatory that the HTML is contained in static files. It means that your server cannot generate HTML dynamically (using PHP,  JSP or any other block script language).  All modifications made to the webpage must be done in the client side using javascript. Of course,  you can use anchors (<a>) to load a new URL. Please, consider  the <a href="http://en.wikipedia.org/wiki/Same_origin_policy">Same Origin Policy"</a>  because it might cause problems to your client implementation. It is recommend to host the files in a local HTTP server and not directly in your file system. We will give you more instructions in Exercise 4. 

In addition, must create an auxiliary service that interacts with your API (and possibly the client). More information in Exercise 4.

</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Learn how to use APIs</li>
<li>Implement a client that uses the project API</li>
<li>Implement an auxiliary service that interacts with your API</li>
</ul>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 25 points)</strong>
</summary>

<bloquote>
You can get a maximum of 25 points after completing this section. You can check more detailed assessment criteria in the Lovelace return box for Deadline 5. 
</bloquote>

</details>

---

# RESTful Client


## Client application description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the application. You must clarify which are the goals of the application and why a user would like to use this application. <strong>You must also state what is the functionality provided by the RESTful API used by this application.</strong>


</bloquote>

</details>

---

:pencil2: The Lost and Found client is a web application that allows university
students and staff to interact with the Lost and Found system. The goal
of the application is to make it easy for users to report items they
have found on campus, browse all reported found items, and submit a
claim if they believe an item belongs to them.

Without this client, users would have to interact with the API directly
which is not practical for non-technical users. The client provides a
simple and accessible interface that covers the core workflows of the
system.

The application uses the following functionality provided by the
RESTful API:

- POST /users/login — authenticate and receive a JWT token
- GET /items/ — retrieve all reported found items
- POST /items/ — report a new found item (requires login)
- POST /items/{item_id}/claims — submit a claim for a found item
  (requires login)

---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a use case diagram of your application. For each case, specify which is the API resource/s that cover the given functionality

</bloquote>

</details>

---

:pencil2: The client supports the following use cases:

**Anonymous user (not logged in)**
- Browse all found items → GET /items/
- View individual item details → GET /items/{item_id}
- Login → POST /users/login

**Authenticated user (logged in)**
- All of the above, plus:
- Report a found item → POST /items/
- Claim a found item → POST /items/{item_id}/claims
- Logout (clears token from localStorage)

The application enforces access control on the client side — the
Report Item and Claim Item pages redirect to the login page if no
token is present in localStorage. The API also enforces the same
rules server-side using JWT authentication.

---


## Client design
### GUI layout

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw a diagram of the client layout. Students can use any software they want to do the sketching. For more professional-like design, students can use any wireframing tool available in Internet. Some of them can be found from <a href="https://zapier.com/blog/best-wireframe-tools/">https://zapier.com/blog/best-wireframe-tools/</a>. <a href="http://pencil.evolus.vn/Default.html">Pencil </a>is free, open source and easy to use. Other options are Visio and Balsamiq (you need a license). You can also create the UI using a paper and a pencil and scan the resulting drawing.
</bloquote>

</details>

---

:pencil2: The client has a persistent navigation bar at the top of every page
containing the application name and navigation links. The links shown
depend on whether the user is logged in or not.

The application has four main pages:

**Items page (default/home)**
A list of all reported found items. Each item card shows the title,
category, location found, status badge (available or claimed) and
description. If the user is logged in and the item is available, a
Claim This Item button is shown. A Report Found Item button appears
at the top for logged in users.

**Login page**
A centered form with email and password fields and a login button.
Error messages are shown inline if authentication fails.

**Report Item page**
A form with fields for title, category, location found and
description. A Submit button sends the data to the API. On success
the user is redirected back to the items list.

**Claim Item page**
A form with a single large textarea where the user describes their
proof of ownership. A Submit button sends the claim to the API.
On success a confirmation message is shown and the user is
redirected back to the items list.

---

### Screen workflow

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw the screen workflow of your client (show the possible screens that you can access from one specific screen, that is a hierarchy of screens)

</bloquote>

</details>

---

:pencil2: The screen workflow is as follows:
Items List (home)
├── Login page
│   └── on success → Items List
├── Report Item page (requires login)
│   ├── on success → Items List
│   └── cancel → Items List
└── Claim Item page (requires login, reached by clicking item)
├── on success → Items List
└── cancel → Items List
All pages are accessible from the navigation bar. The Items List
is the entry point of the application. The Claim Item page is only
reachable by clicking the Claim This Item button on a specific item
card in the Items List.

## Client implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the client application.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the application (if it exists).</li>
	<li>We recommend to include a set of scripts to run your application and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the client</li>
			<li>How to configure and run the client</li>
			<li>How to run the different tests of your client (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> addition, should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or generated by AI.</strong>
</bloquote>

</details>

---

:pencil2: The client is implemented using React and Vite. It uses no external
UI libraries — all styling is done with inline CSS. Communication
with the API is done using the native browser Fetch API.

The source code is available in the lostandfound-client repository.
Setup and run instructions are provided in the README.md of that
repository.

The application has four pages: Items, Login, ReportItem and
ClaimItem. Each page is a separate React component. State management
is handled using React useState and useEffect hooks. The JWT token
is stored in localStorage and attached as a Bearer token in the
Authorization header for all protected API requests.

The client code was implemented by the team. UI scaffold and
component structure was generated with AI assistance (Claude by
Anthropic) and then reviewed and integrated by the team.

---


# Auxiliary Service

## Service description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the service. You must clarify which are the goals of the service and how it interacts with your API (and possibly the client). The service can be autonomous entity that does some automated work on the API (data cleaning, calculating composites etc.), or it can be commanded from the client interface to perform heavier tasks that would clog the API server itself (statistics generation, recommendation algorithms etc.). 


</bloquote>

</details>

---

:pencil2: The auxiliary service is a standalone reporting tool that periodically
fetches data from the Lost and Found API and generates summary reports
about the current state of the system.

The service hits the API directly and produces two reports:

1. **Items report** — a summary of all found items currently in the
   system, including how many are available and how many have been
   claimed, broken down by category and location.

2. **Claims report** — a summary of all claim requests, including
   how many are pending, approved, rejected or cancelled.

The goal of the service is to give administrators a quick overview
of system activity without having to query individual API endpoints
manually. It runs as a separate process and does not modify any data
— it only reads from the API using GET requests.

---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a diagram that shows how the service communicates with other parts in the ecosystem.

</bloquote>

</details>

---

:pencil2: The auxiliary service communicates with the system as follows:
Auxiliary Service
├── GET /items/              → fetches all found items
│   └── generates items report (total, available, claimed, by category)
└── GET /items/{id}/claims   → fetches claims for each item
└── generates claims report (pending, approved, rejected, cancelled)
Output → printed report summary / saved to file

The service does not communicate with the client directly. It runs
independently and only interacts with the REST API. An admin
JWT token is required to access the claims endpoint.

---
## Auxiliary service implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the auxiliary service.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the service (if it exists).</li>
	<li>We recommend to include a set of scripts to run your service and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the service</li>
			<li>How to configure and run the service</li>
			<li>How to run the different tests of your service (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> Should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or generated by AI.</strong>
</bloquote>

</details>

---

:pencil2: *Do not need to write anything here. Implement your service*

---


# Use of AI

---

:pencil: Claude by Anthropic was used during this deliverable to assist with
the following tasks:

- Generating the initial React component structure for the client
  application (App.jsx, Login.jsx, Items.jsx, ReportItem.jsx,
  ClaimItem.jsx)
- Writing the README.md for the client repository

All generated code was reviewed, tested and integrated by the team.
The API connection logic, token handling and page routing were
verified to work correctly against the live API. No AI was used
for the auxiliary service implementation.

---

# Resources allocation

| **Task** | **Student** | **Estimated time** |
|:------:|:----------:|:------------------:|
| Project setup (repo + virtual env + FastAPI structure) | Ram Sharan Sapkota | 4h |
| Database design + ER diagram + SQLAlchemy models | Ram Sharan Sapkota and Sujith Srinivasan | 8h |
| Alembic migrations setup | Ram Sharan Sapkota | 4h |
| User authentication (register, login, JWT, roles, permissions) | Ram Sharan Sapkota | 12h |
| Found Items API (CRUD, validation, status flow) | Ram Sharan Sapkota and Sujith Srinivasan | 14h |
| Claims API (submit, prevent duplicates, status transitions) | Ram Sharan Sapkota | 12h |
| Pickup Logs API (admin only, log pickup, verify claim) | Ram Sharan Sapkota and Sujith Srinivasan | 8h |
| OpenAPI documentation (all endpoints, examples, error codes) | Ram Sharan Sapkota | 6h |
| Deployment (Docker, Render, PostgreSQL, migrations) | Ram Sharan Sapkota | 10h |
| Auxiliary service (reports on items and claims) | Sujith Srinivasan | 10h |
| Client UI (React, pages, API integration, token handling) | Ram Sharan Sapkota | 14h |
| Testing and bug fixing | Ram Sharan Sapkota and Sujith Srinivasan | 8h |
| Wiki documentation + final report | Ram Sharan Sapkota and Sujith Srinivasan | 10h |