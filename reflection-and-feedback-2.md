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



:pencil2: Sujith Srinivasan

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



:pencil2: For future work, the project can be improved by completing the full API workflow for the Lost and Found system. At the moment, the backend structure already includes important database models such as users, found items, claim requests, and pickup logs, but the next step should be to expose all these features properly through API endpoints. This would include allowing users to report found items, search and filter available items, submit claim requests, and allow admins to approve or reject claims.

Another important improvement would be to strengthen authentication and authorization. The current project includes user registration, login, password hashing, and JWT token generation. For future development should add  role-based access control, and proper admin permissions so that only authorized users can review claims or verify item pickups. This would make the system more secure and closer to a real production application.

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


:pencil2: During this project, I learned how a backend application is structured in practical way. I learned how FastAPI can be used to create routes, how Pydantic schemas validate request and response data, how SQLAlchemy models represent database tables, and how repositories and services help separate database logic from business logic.

One important lesson was understanding the value of clean project structure. The project separates controllers, models, schemas, repositories, services, dependencies, constants, and database configuration. This made me understand that backend development is not only about writing working endpoints, but also about organizing code so that it can be maintained and extended later.

I also learned more about authentication. Implementing user registration and login showed me why passwords should not be stored directly and why hashing is important. I also understood how JWT tokens are generated and used as a foundation for authenticated access. This helped me connect security concepts from the course with actual implementation work.

Another lesson was that database design has a big impact on the whole application. While creating models for users, found items, claim requests, and pickup logs, I understood how relationships between tables are planned. For example, a user can report found items, a claim request belongs to a found item, and a pickup log is connected to an approved claim. This gave me a clearer idea of how real application data flows from one stage to another.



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

:pencil2: This project was useful because it was based on a practical real-world problem. A system like this could be used in a university, library, office, or public place where people frequently lose and recover personal items. Because the problem was easy to understand, it was also easier to think about the database design and user workflow.

The project helped me experience how a backend grows step by step. We started from the idea of storing users and lost/found item information, then moved toward models, schemas, authentication, and database connection. The project also showed me that even a simple application idea can become complex when we start thinking about claim verification, admin approval, pickup confirmation, and user roles.

Overall, I think this project gave me a good practical understanding of backend development. It helped me connect course topics with actual implementation, especially API design, database relationships, authentication, project structure, and teamwork.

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

:pencil2: The course was useful because it focused on practical software development instead of only theory. Apart from the lecture, the practical individual assignment help me understand the concepts better. Also  Working on a real project helped me understand the importance of planning, implementation, testing, documentation, and collaboration. The course also gave me a better idea of how backend systems are developed in stages.

The course also improved my confidence in reading and working with existing code. In a group project, not every part of the code is written by one person, so it becomes important to understand the structure, follow naming conventions, and make changes carefully. This was a valuable experience for me.

---

# Use of AI

**AI is forbidden in this section**
