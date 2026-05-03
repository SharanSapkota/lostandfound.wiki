# Important information for final deadline


:bangbang:&nbsp;&nbsp;**This chapter should be completed by final deadline** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

**Each student should complete one different reflection section**

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section we would like that you reflect about the work you have done during the course.
<h3>SECTION GOALS:</h3>
<ul>
	<li>Reflect about own learning</li>
	<li>Feedback on course instruction</li>
</ul>
Reflection is individual, so each student must fill his/her own reflection section. 

</bloquote>

</details>


---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing the Analysis and Reflection section. More information in Lovelace return box for Final deadline.
</bloquote>

</details>

---

# Analysis and reflection

## Student name
---

:pencil2: Ram Sharan Sapkota

---
## Future Work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain how you would improve your RESTful API and your client application. Try to develop the ideas, and explain why each improvement is needed

</bloquote>

</details>

---

:pencil2: There are several improvements I would make to both the API and the client application.

For the API, I would add pagination to the GET /items/ endpoint because as the number of found items grows, returning all items in a single response becomes inefficient and slow. I would also add filtering and search parameters so users can search by category, location or status without fetching everything. Currently the API has no rate limiting, which makes it vulnerable to abuse — adding rate limiting per user or IP would be an important security improvement.

For authentication, I would add token refresh functionality. Currently the JWT token expires and the user has to log in again. A refresh token mechanism would improve the user experience significantly.

For the client application, I would add an admin dashboard where admins can see all pending claims and approve or reject them directly from the UI. Currently there is no way for admins to manage claims through the client — they would have to use the API directly. I would also add image upload support so users can attach a photo when reporting a found item or submitting a claim, which would make the verification process much more reliable.

---

## Lessons learnt
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Discuss in this section the things that you would have done differently if you started the project after this course ends.

</bloquote>

</details>

---

:pencil2: If I started the project again after this course I would do several things differently.

First, I would set up the deployment environment from day one instead of leaving it to the last deadline. We spent a lot of time debugging deployment issues that could have been caught earlier if we had been deploying continuously throughout the project.

Second, I would be more careful with Alembic migrations. I made the mistake of running autogenerate multiple times without cleaning up old migration files, which caused conflicts when trying to apply migrations to the production database.

Third, I would use GitHub branches and pull requests properly from the beginning. We mostly committed directly to main which sometimes caused conflicts and made it harder to track who changed what.

Finally, I would write Pydantic schemas for every endpoint from the start. In our pickup controller we used Any as the payload type which bypasses FastAPI's automatic validation — this was a shortcut that created technical debt.

---

## Comments about the project
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Comment where you encountered the main difficulties while doing your project work. Discuss about the easiest/most difficult parts of the project. Provide convincing statements.

</bloquote>

</details>

---

:pencil2: The easiest part of the project was designing the API structure and implementing the business logic. Since I had prior experience with REST API design, defining the endpoints, HTTP methods and status codes felt natural. FastAPI also made implementation straightforward because its dependency injection system and automatic validation reduced a lot of boilerplate code.

The most difficult part was deployment. Connecting Alembic to the Render PostgreSQL database caused several errors. The first issue was that the migration file was trying to drop the found_items table before dropping claim_requests, which violated the foreign key constraint. The second issue was that I had accidentally generated two conflicting migration files by running autogenerate twice. Resolving these required connecting directly to the database via psql and dropping all tables manually before running the migration again.

Another difficulty was understanding how Gunicorn and Uvicorn work together in production. I had not worked with Python deployment before and had to learn the difference between a process manager and an ASGI server and why both are needed.

---

## Comments about the course
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Make sincere comments about the course. How this course could be improved? What should be changed? What should not be changed?


</bloquote>

</details>

---

:pencil2: Overall the course was well structured. The deadline-based approach worked well because each deadline built on the previous one, which gave a clear sense of progress throughout the semester. The topics covered — API design, documentation, hypermedia, and deployment — gave a complete picture of what it takes to build and ship a real web API.

What I think should not be changed is the practical nature of the course. Building an actual working API from scratch is much more valuable than studying theory alone. The requirement to deploy the API to a live server was especially useful because it exposed real problems that do not appear in local development.

What I would improve is the guidance on deployment. The deployment deadline came quite late in the course and the instructions left a lot of room for interpretation. More concrete examples of a working deployment setup — for example a reference Dockerfile and Nginx configuration — would have saved a lot of time. Additionally, a brief introduction to database migrations with Alembic earlier in the course would have helped, since it turned out to be one of the most confusing parts of the project.

---

# Use of AI

**AI is forbidden in this section**