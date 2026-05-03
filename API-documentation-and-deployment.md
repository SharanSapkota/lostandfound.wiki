# Important information for Deadline 4


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 4** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this chapter, the students&nbsp;<strong>are going to make the API available for others to use. To that end, they are going to write documentation and deploy the API in a network infrastucture to make it available for others to sue</strong>

<h3>SECTION GOALS: </h3>
<ul>
<li>Write API documentation</li>
<li>Deploy an API in an infrastucture (either Docker or server)</li>
</ul>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 19 points)</strong>
</summary>

<bloquote>
You can get a maximum of 19 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API documentation

## API Documentation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<p>Use any of the tools presented in Exercise 3 to document the API. 

For all resources you must cover:
<ul>
<li>The possible HTTP methods exposed by this resource</li>
<li>The headers in the request and responses</li>
<li>The media type utilized (in the response Content-Type header). If you are utilizing your own media-type you must describe it in the section Own media type implementation.</li>
<li>The format of the HTTP request body (just for PUT/POST), providing a clear example. If necessary, comment the example.</li>
<li>The format of the HTTP response body, providing a clear example. If necessary, comment the example.</li>
<li>The error conditions, status code and format of the error response, providing a clear example.</li>
<li><em>If you are using an hypermedia type you must provide the profile utilized, including:</em> 
<ul>
<li>Link relations. Include methods and format of the requests if they are defined in the media type. Use as much as possible IANA defined relations.</li>
<li>Semantic descriptors. If you utilize a descriptor used in some other profile (e.g. <a href="http://schema.org/docs/schemas.html">schema.org</a>) provide the link. </li>
<li>If you are extending other profiles, do not forget to link to the extended profile.</li></ul></li>
</ul>

</bloquote>

</details>

---


:pencil2: <em>https://lostandfound-hgc5.onrender.com/docs</em>


---

# Web API deployment

**NOTE: This section might have some changes along the course, please stay tunned to possible modifications. They will be discussed in Discord / Lovelace**


## Deployment architecture
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide an architecture diagram of the system ready for production deployment, including all the different components as well as their connections. 


</bloquote>

</details>

---

:pencil2: *Add your diagram here*

![Architecture diagram](./uploads/architecture.png)

---

### Tools description

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
List all components you are using and a description of the role and functionality that this component has in the system. Explain why this component is necessary for and list alternatives. 

</bloquote>

</details>

---

:pencil2: *Add your text here*

## Python 3.13
**Role:** Core programming language for the entire backend application.
**Functionality:** Runs the application logic, handles request/response processing, and manages all dependencies.
**Why necessary:** The entire codebase is written in Python. FastAPI and Pydantic are Python-native frameworks.
**Alternatives:** Node.js, Go, Java Spring Boot.

---

## FastAPI
**Role:** Web framework and application layer.
**Functionality:** Handles HTTP routing, request validation, dependency injection, and automatic OpenAPI documentation generation at `/docs`.
**Why necessary:** FastAPI is built for async Python APIs. It integrates natively with Pydantic for validation and generates the OpenAPI spec automatically.
**Alternatives:** Flask, Django REST Framework, Litestar.

---

## Pydantic
**Role:** Data validation and serialization.
**Functionality:** Validates incoming request bodies and serializes outgoing responses using Python type hints. All request/response schemas are defined as Pydantic models.
**Why necessary:** FastAPI depends on Pydantic for schema validation. It ensures data integrity at the API boundary.
**Alternatives:** Marshmallow, attrs, dataclasses.

---

## Gunicorn
**Role:** WSGI/ASGI process manager and application server.
**Functionality:** Manages multiple worker processes, handles process lifecycle, restarts crashed workers, and binds the application to a network port.
**Why necessary:** A production application needs a proper process manager. Uvicorn alone is a single-process server not suitable for production. Gunicorn adds multi-worker support and stability.
**Alternatives:** uWSGI, Hypercorn, Daphne.

---

## Uvicorn
**Role:** ASGI worker.
**Functionality:** Runs inside each Gunicorn worker and handles the actual async request processing. Enables FastAPI's async capabilities.
**Why necessary:** FastAPI is an ASGI framework and requires an ASGI-compatible server. Uvicorn is the standard ASGI implementation for FastAPI.
**Alternatives:** Daphne, Hypercorn.

---

## Docker
**Role:** Containerization and environment isolation.
**Functionality:** Packages the application and all its dependencies into a portable container image. Ensures the application runs identically across development and production environments.
**Why necessary:** Eliminates environment inconsistencies and simplifies deployment to Render. Render deploys directly from the Dockerfile.
**Alternatives:** Podman, virtual machines.

---

## Render
**Role:** Cloud hosting platform and deployment environment.
**Functionality:** Hosts the Docker container, provides a public HTTPS URL, manages TLS certificates, handles process monitoring, auto-restarts on failure, and acts as a reverse proxy forwarding requests to Gunicorn.
**Why necessary:** Provides cloud deployment with minimal configuration. Handles infrastructure concerns (TLS, reverse proxy, process management) that would otherwise require manual setup with Nginx and Supervisor.
**Alternatives:** Railway, Fly.io, DigitalOcean App Platform, AWS ECS.

---

## Supabase
**Role:** External managed PostgreSQL database.
**Functionality:** Hosts the PostgreSQL database for persistent storage of users, found items, claim requests, and pickup logs. Provides a connection string that FastAPI connects to over TLS.
**Why necessary:** The application requires a relational database. Supabase provides a free managed PostgreSQL instance with no infrastructure management required.
**Alternatives:** Render PostgreSQL, PlanetScale, Neon, self-hosted PostgreSQL.

---

## JWT (JSON Web Tokens)
**Role:** Authentication mechanism.
**Functionality:** Issued to users upon login and validated on every protected endpoint. Encodes the user ID and role, allowing the API to authorize requests without database lookups on every call.
**Why necessary:** Stateless authentication is required for a REST API. JWT allows the server to verify identity without storing session state.
**Alternatives:** Session-based auth, OAuth2, API keys.

---

## Deployment

<details>
<summary>
:computer: Content that must be included in this section
</summary>

<bloquote>
You must deploy the Wep API in environment similar to the one proposed in Exercise 3 and show that is working
&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
<strong>The code repository must contain: </strong>
<ol>
	<li>Scripts needed to setup the environment and deploy the web apit&nbsp;</li>
	<li>Software needed to create and maintain the certificates </li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>List of components that must be installed</li>
			<li>How to setup the environment</li>
			<li>How to deploy the web api into the environment</li>
			<li>How to run the different tests to check that your environment is properly configure</li>
		</ul>
	</li>
</ol>
<strong> Should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or created by AI.</strong>
</bloquote>

</details>

---

:pencil: *Do not need to write anything here. Deploy your API and include all necessary files in the repository*

---

# Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

During this deliverable, Claude (Anthropic) was used to assist with the following tasks:

- Generating the architecture diagram description and component layout
- Reviewing the OpenAPI specification for inconsistencies with the Pydantic schemas
- Reviewing the Dockerfile for production best practices

---

# Resource Allocation

| Task | Student | Estimated Time |
|---|---|---|
| OpenAPI documentation writing | Ram Sharan Sapkota | 4h |
| OpenAPI validation and fixes | Sujith Srinivasan | 2h |
| Dockerfile and Docker configuration | Ram Sharan Sapkota and Mikko Kalliainen | 2h |
| Render deployment setup | Ram Sharan Sapkota | 3h |
| Supabase database setup and connection | Sujith Srinivasan | 2h |
| Architecture diagram | Ram Sharan Sapkota and Mikko Kalliainen | 1h |
| Report writing (tools description, justifications) | Ram Sharan Sapkota | 2h |
| Report writing (deployment, architecture section) | Ram Sharan Sapkota and Sujith Srinivasan | 2h |
| Final review and submission | Ram Sharan sapkota | 2h |