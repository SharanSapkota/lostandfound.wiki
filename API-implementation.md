# Important information for Deadline 3


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 3** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section you must implement a RESTful API. <strong>The minimum requirements are summarized in the&nbsp;<a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. If you do not meet the minimum requirements this section WILL NOT be evaluated. Please, remember that the API should be use a Resource Oriented Architecture</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Implement a RESTful API</li>
<li>Write tests for the API</li>
</ul>
</bloquote>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 21 points)</strong>
</summary>

<bloquote>
You can get a maximum of 21 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API implementation

## List of implemented resources

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
A list of all resourcess. Each resource should include its URL, a short description and supported methods. You should mark also which is the name of the class implementing the resource (if you have implemented such resource) Consider that you do not need to implement every resource you initially planned. &nbsp; The minimum requirements are summarized in the <a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum requirements section</a> from the Project work assignment. 

</bloquote>

</details>

---

:pencil2: *List your resources here. You can use the table below for listing resources. You can also list unimplemented resources if you think they are worth mentioning*

| Resource name | Resource url | Resource description | Supported Methods | Implemented |
|:---:|:---:|:---:|:---:|:---:|
| UserList | `/api/v1/users/` | Register and list users | GET, POST | X |
| UserItem | `/api/v1/users/{user_id}/` | Get, update or delete a user | GET, PUT, DELETE | X |
| FoundItemList | `/api/v1/items/` | List all found items or report a new one | GET, POST | X |
| FoundItemItem | `/api/v1/items/{item_id}/` | Get, update or delete a found item | GET, PUT, DELETE | X |
| ClaimList | `/api/v1/items/{item_id}/claims/` | List or submit claims for an item | GET, POST | X |
| ClaimItem | `/api/v1/claims/{claim_id}/` | Get, update or resolve a claim | GET, PUT, DELETE | X |
| PickupLogList | `/api/v1/pickups/` | List all pickup logs | GET, POST | X |
| PickupLogItem | `/api/v1/pickups/{log_id}/` | Get a specific pickup log | GET | X |

---

## Basic implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the RESTful API&nbsp;</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to setup and run your server </li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup the framework.</li>
			<li>How to populate and setup the database.</li>
			<li>How to setup (e.g. modifying any configuration files) and run your RESTful API.</li>
			<li>The URL to access your API (usually <em>nameofapplication/api/version/</em>)=&gt; the path to your application. We mean the entry point, the main endpoint of your API.</li>
		</ul>
	</li>
</ol>
<em>Do not forget to include in the <a href="doc/README.md">README.md</a> file which is the path to access to your application remotely.</em>

<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). 
&nbsp;<strong>In addition should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or generated with the help of AI. Always provide a link to the original source. This includes links to the course material.</strong>
</bloquote>

</details>

---
:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

### RESTful API testing
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The code to test your RESTful API (Functional test)
		<ul>
			<li>The code of the test MUST be commented indicating what you are going to test in each test case.</li>
			<li>The test must include values that force error messages</li>
		</ul>
	</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to execute your tests.</li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>Instructions on how to run the different tests for your application.</li>
		</ul>
	</li>
</ol>
Do not forget to include in the <a href="doc/README.md">README.md</a> the instructions on how to run your tests. Discuss briefly which were the main errors that you detected thanks to the functional testing.

Remember that you MUST implement a functional testing suite. A detailed description of the input / output in the a REST client plugin.

In this section it is your responsibility that your API handles requests correctly. All of the supported methods for each resource should work. You also need to show that invalid requests are properly handled, and that the response codes are correct in each situation.
</bloquote>

</details>

---
:pencil2: *Most important part of this section is completing the implementation. Write down here a short reflection on which are the main errors you have solved thanks to the functional tests.*

*Since the API is not yet implemented, no functional tests have been run. Once the implementation is complete, we plan to test the following scenarios:

- Valid and invalid request bodies (missing fields, wrong types).
- Accessing protected routes without a token.
- Requesting resources that do not exist (expecting 404).
- Submitting duplicate claims (expecting 409).
- Admin-only actions performed by regular users (expecting 403).*
---

## REST conformance

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain briefly how your API meets REST principles. Focus specially in presenting the 4 principles: <strong>Addressability, Uniform interface, Statelessness and Connectedness</strong>. Provide examples (e.g. how does each HTTP method work in your API). 
</bloquote>

</details>

---

:pencil2: ***Addressability**
Every resource has a unique, stable URL. Found items are always at `/api/v1/items/{item_id}`, claims at `/api/v1/claims/{claim_id}`, and pickup logs at `/api/v1/pickups/{log_id}`. There is no ambiguity about how to reach a resource.

**Uniform Interface**
HTTP methods are used as intended:
- `GET /api/v1/items/` — retrieves the list of all found items.
- `POST /api/v1/items/` — creates a new found item.
- `PUT /api/v1/claims/{claim_id}/` — updates a claim (e.g. admin approves it).
- `DELETE /api/v1/items/{item_id}/` — removes a found item.

Error responses are consistent — 400 for bad input, 401 for unauthenticated, 403 for unauthorized, 404 for not found, 422 for validation failure.

**Statelessness**
The server stores no session state. Every request must include the JWT token in the `Authorization` header. The server reads the token, validates it, and processes the request — nothing is remembered between calls.*

---

## Extras

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Details on extra features</strong>
</summary>
<bloquote>
This section lists the additional features that will be graded as part of the API but are not required. In addition to implementing the feature you are also asked to write a short description for each. Please, note that you need to **document here** those aspects if you want to be graded. Is not enough to include them in the code. 
</bloquote>

</details>

### URL Converters

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used URL converters</strong>
</summary>
<bloquote>
Write a short rationale of how URL converters are used, including your thoughts on the possible trade-offs. Go through all URL parameters in your API and describe whether they use a converter, what property is used for converting, or why it's not using a converter.
</bloquote>
</details>

---

:pencil2: *All URL parameters in our API use integer converters since our primary keys are integers in PostgreSQL.

**Parameters and their converters:**

- `{user_id}` — integer converter. Directly maps to `users.id` in the database.
- `{item_id}` — integer converter. Directly maps to `found_items.id`.
- `{claim_id}` — integer converter. Directly maps to `claim_requests.id`.
- `{log_id}` — integer converter. Directly maps to `pickup_logs.id`.

**Why integer converters?**

It offloads basic type validation to the routing layer. If someone hits `/api/v1/items/abc`, the route rejects it with a 404 before the request even reaches the controller. This keeps the controller and service layer clean.

**Trade-offs:**

The downside is that integer IDs expose information — a user can guess that `/items/3` exists if `/items/2` does. UUIDs would solve this but would require custom converters and make URLs less readable. For a university lost and found platform, this is an acceptable trade-off since the data is not sensitive enough to warrant UUID-based obfuscation.*

---

### Schema Validation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used JSON schema validation</strong>
</summary>
<bloquote>
Write a short description of your JSON schemas, including key decision making for choosing how to validate each field. 
</bloquote>
</details>

---

:pencil2: ## Schema Validation

Pydantic is used for request/response validation across all resources. Each schema is split into `Create`, `Update`, and `Response` variants to avoid over-posting and to keep response shapes explicit.

Key decisions per model:

**User**
- `email` uses `EmailStr` — rejects malformed addresses at the schema level before hitting the DB.
- `password` is write-only; excluded from all response schemas to prevent leaking hashes.
- `role` defaults to `"user"` and is not settable by the user — only assignable internally or by admin.

**FoundItem**
- `title` is required and has a `min_length=3` constraint — prevents empty or trivially short entries.
- `status` uses `Literal["available", "claimed", "returned"]` — ensures only valid transitions are accepted in update requests.
- `image_url` is `Optional[str]` — items can be reported without a photo.

**ClaimRequest**
- `proof_details` is required with `min_length=10` — forces the claimant to provide a meaningful description, not just a single word.
- `status` on update is restricted to `Literal["approved", "rejected", "cancelled"]` — pending is only set on creation, never manually.
- `admin_note` and `pickup_code` are optional and only populated during admin review.

**PickupLog**
- `picked_up_at` is required and typed as `datetime` — no pickup log without a timestamp.
- `verified_by_admin_id` is optional to allow self-service pickup flows in the future.
- `claim_request_id` is required and enforced as unique at both schema and DB level — one log per claim, no duplicates.

---

### Caching

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented server side caching</strong>
</summary>
<bloquote>
Explain your caching decisions here. Include an explanation for every GET method in your API, explaining what is cached (or why it is not cached), and how long is it cached (and why). If you are using manual cache clearing, also explain when it happens.
</bloquote>
</details>

---

:pencil2: Server-side caching is not implemented in the current version. Below is the reasoning per GET endpoint:

**GET /api/v1/items/**
Not cached. The list of found items changes frequently as new items are reported and statuses update. Serving stale data here would be misleading to users actively searching for their belongings.

**GET /api/v1/items/{item_id}/**
Not cached. A single item's status can change at any point (e.g. `available` → `claimed` → `returned`). Caching this risks showing an item as available after it has already been claimed.

**GET /api/v1/items/{item_id}/claims/**
Not cached. Claim lists are admin-facing and reflect live submission activity. Admins need accurate, real-time data when reviewing pending claims.

**GET /api/v1/claims/{claim_id}/**
Not cached. Claim status is highly volatile — it transitions through `pending → approved/rejected` during active admin review sessions.

**GET /api/v1/pickups/**
Pickup logs are never edited after they are created — once an item is picked up, that record is final. This makes them safe to cache, because the data won't change unexpectedly. In a future version, we could store the response for 60 seconds and only refresh it when a new pickup log is added.

**GET /api/v1/pickups/{log_id}/**
Pickup logs are never edited after they are created — once an item is picked up, that record is final. This makes them safe to cache, because the data won't change unexpectedly. In a future version, we could store the response for 60 seconds and only refresh it when a new pickup log is added.

---

### Authentication

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented authentication</strong>
</summary>
<bloquote>
Explain your authentication scheme here. Describe the authentication requirements for each resource in your API, and your reasoning for the decisions. In addition, provide a plan for how API keys will be distributed, even if the distribution is not currently implemented.
</bloquote>
</details>

---

:pencil2: 
**Per resource:**

- **GET /api/v1/items/** — Public. Anyone can browse found items without logging in.
- **POST /api/v1/items/** — Requires login. Only authenticated users can report a found item.
- **PUT, DELETE /api/v1/items/{item_id}/** — Requires login + ownership or admin role.
- **POST /api/v1/items/{item_id}/claims/** — Requires login. Only authenticated users can submit a claim.
- **PUT /api/v1/claims/{claim_id}/** — Requires admin role. Only admins can approve or reject claims.
- **GET, POST /api/v1/pickups/** — Requires admin role. Pickup logging is an admin-only action.
- **GET /api/v1/users/{user_id}/** — Requires login. Users can only view their own profile; admins can view any.

**Token distribution plan:**

Tokens are issued automatically on successful login (`POST /api/v1/auth/login`). No manual API key distribution is needed. Tokens expire after 24 hours, after which the user must log in again. In a future version, refresh tokens could be added to avoid forcing frequent re-logins.

---

# Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

ChatGpt

- Writing and structuring this documentation
---

# Resources allocation
| Task | Student | Estimated time |
|:---:|:---:|:---:|
| Database schema & migrations | Ram Sharan Sapkota | 5h |
| API implementation (users, items) | Ram Sharan Sapkota and Sujith Srinivasan | 10h |
| API implementation (claims, pickups) | Ram Sharan Sapkota and Mikko Kalliainen | 10h |
| Authentication & authorization | Ram Sharan Sapkota and Mikko Kalliainen | 6h |
| Testing suite | Ram Sharan Sapkota and Sujith Srinivasan | 8h |
| Documentation & README | Ram Sharan Sapkota and Sujith Srinivasan | 4h |
| Deployment & environment setup | All | 3h |

