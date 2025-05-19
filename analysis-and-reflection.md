# Important information for final deadline


:bangbang:&nbsp;&nbsp;**This chapter should be completed by final deadline** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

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

**Emil**

During the course, we developed a good baseline functionality to our web API. This functionality would allow for easy expansion by for example repurposing the already existing resources, such as User and Watchlist, which could be used to create a functionality where multiple users could edit a watchlist. The client application could be extended by adding support for all or most of the resources offered by our API. For example, with the current implementation of our client the registration of new users has to happen through the API. Other possible ways to develop the client and the API would be to assess and improve the security of the API, which we many times found to be not that good.

**Joonas**

From a security perspective, the next iteration would include stricter input validation in some parts. Also, logging could be a nice feature to add. From a resource management and performance perspective, I think pagination could also be a good idea if the database grows a lot. Documentation is also something that could be improved, but this is a topic that’s a never-ending story when it comes to documentation.


**Aleksanteri**

There are quite a few ways the current implementation could be improved and expanded upon. Currently the client is clearly built only for demo purposes and does not support most of the functionalities. Adding support for the rest of the API (no pun intended) and giving the UI some upgrades would improve usability quite a lot. The app also lacks some vital security features and would need some improvements before opening it to the public.

**Tomi**
Additionally to the client improvements, the auxiliary service could be made and it could provide also some more value to our API. For example with calculating some TOP listings of movies that are found from multiple watchlists. This would provide also value to users that don't have friends or their own watchlists yet :)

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

**Emil**

If starting the project now, I would possibly put more time into the design part of the project, and think about hypermedia relations, so that they would be easier to integrate when writing the code. I would also possibly take a more test-driven approach when building the project, so that there would be less surprises with the code.

**Joonas**

Now that the "end product" is known, I'd like to focus more on planning the bigger picture. Also, for some reason, I'd like to try something other than Flask for building the API product. I’d also like to focus on unit tests and create an even more modular and generic structure than what we have now. It hasn’t been a problem so far, but I’d like the project structure to support parallel development so that each group member can work on their own section without breaking the functionality of others with their changes.

**Aleksanteri**

As generic as it sounds, some more designing and planning for this project would have helped in the end. Standardized testing would have been useful early on as well, not just halfway through the project. There is some lack of standardization in the code and documentation, which could have mitigated by agreeing on a style early on.

**Tomi**

Having the same thoughts as my colleagues about more planning. Of course now when having more knowledge about APIs, hypermedia, authorization etc. I would have taken more of them into consideration in the initial planning and design steps.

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

**Emil**

Writing code based on our earlier plans and specifications for our project was easy, and Flask worked for our purposes very well. I think one of the most challenging parts of the project was the database design, as we weren't sure which kind of design would work the best for our use case, and would not limit us in later parts of the project.

The choice of MongoDB as our database also posed some additional challenges, since the course material was made for a different database. When looking back, this was a valuable learning opportunity and the time used to solve problems with MongoDB helped all of us understand it better.

**Joonas**

All in all, I think we had good plans and a clear shared vision, combined with consensus, which helped us divide the to-do list effectively. This made it easier to manage the project by breaking down the objectives and tasks into smaller parts. Of course, there was a learning curve with almost everything, but nothing that couldn’t be handled or at least solved through the cooperation of all team members.

**Aleksanteri**
The implementation and documentation parts were the easiest for me, as they were pretty similar to what was done in the exercises. Database implementation was the most difficult part, but luckily some of our team members already had some experience with MongoDB which helped quite a lot. Time management was difficult for me at times, as I am doing my exchange semester concurrently with this course.

**Tomi**
Initially I had difficulties with the project structure and understanding which coding practices to use. The course material covered the basics, but I found the parts about testing and structure somewhat unclear. This might have been because our project didn't have exactly the same starting point as the course examples. Despite this, working with MongoDB and other solutions for our case were relatively easy to understand and apply. On the other hand, implementing the client side with React, CSS, and HTML was quite a leap for me, but luckily Emil was very helpful and knowledgeable in this part.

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

**Emil**

I think overall the course was good, and it taught many important things not only about developing web APIs, but also the management and DevOps-side of things, which are topics that are not discussed in many other courses. Still, these skills are important in the job market nowadays. The organization of deployment tasks in exercise 3, particularly the cPouta could be improved, but this was already acknowledged by the course staff. Although I think it's a good practice to start from the simple things first, the initial parts of the course and exercises felt a bit simple compared to the later parts. Personally I think that it could've been nice to see a more complete example of API code in the first exercise, but at the same time I understand that the students taking the course always have a varying level of proficiency.

**Joonas**

Overall, the course was of good quality. However, it might be worth considering reducing the amount of theory and adding more practical content or hands on activities to keep the material engaging. Including checkpoints or additional to-do tasks between theory sections could help maintain interest. These tasks don’t have to be long or difficult. Just something to keep the learning process interactive and rewarding.

**Aleksanteri**

I like the use of the Lovelace automatic checker system, it makes the exercises smooth to do at your own pace. The supporting material was good, although a bit long-winded at times. The theory in exercise 3 and 4 could perhaps be paced differently with some exercises in-between the heavy theory-bits. Going through a lot of varying theory at once sometimes made you lose track of what the exercise was supposed to be about. I am glad you addressed the cPouta part already, as that was likely the biggest hiccup during the exercises.

**Tomi**
I liked the approach to this course by starting with the basics and using video tutorials with clear explanations. However, I would have preferred more remote lectures or recorded videos, as they are easier to follow than reading long written materials. Maybe some of the more text-heavy content could be replaced or supplemented with videos. In certain parts of the material, I would have liked to see a single, continuous example that builds up gradually, rather than introducing a new scenario for each code example. That said, some sections did manage to follow this approach well.

---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Writing the reflection| Emil Kelhälä | 1h | 
|Writing|Aleksanteri Kylmäaho|1h| 
|Writing|Tomi Nikula|1h| 
|Writing|Joonas Kelloniemi|1h| 
|||| 
|||| 
