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

Describe the API briefly and comment what is the main functionality that it exposes. Focus in the API not in any specific application that is using this API. Take into account that in the end, a WEB API is an encapsulated functionality as well as the interface to access that functionality. Remember that your API is just one part of a larger machine. It does not need to do everything. There will be other components in the system to do those things. This course focuses on creating a small API in detail - thinking too big from the start will drown you in work later. 

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] This API could exist as part of an online learning environment system where it is responsible for offering discussion forum features that can be included in other components of the learning environment. For example, a programming task (managed by a different component) can include its own discussion board managed by the discussion forum API[...]“</em>

</bloquote>

</details>

---

:pencil2: *Write your description here*

Our WatchList Web API provides its users the functionality to host a list of recommendation of movies and series. Entries can be either public or private. User can filter ones list of recommendation based on genres or request other users' lists and filter them. This functionality could be used in a larger context of a movie/series review sites like IMDb allowing users select movies to their own lists while browsing/reviewing them. The site/service would avoid user errors and simplify the entry process. Users can either add entries to their list from the catalogue of the site/service or manually. Our API acts as a interface for users to query user specific lists. The API could also be used by other services to analyze and collect the data. 

---


## Main concepts and relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

:pencil2: *Write your text here and draw the diagram*

Every user has their own list that can be accessed by other users with username search. Authentication of an user will be done prior to accessing the API. Each user has a single list that contains entries of movies/series. Each entry contains: movie name, genre, publicity selection, movie/series selection, open description. Entries could also contain links to streaming services or APIs that have the movie/serie available or listed. Private entries are not visible to other users.

![APIgraph drawio](https://github.com/user-attachments/assets/a86f999c-c885-4196-bd96-b539096c2b66)

---

## API uses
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

A client using our Web API could be a web application that provides its users a graphical interface. This interface could be used to add movies and series to user's list, and browse the lists of other users, as well as their own. This kind of client would use our API to fetch the lists of movies/series for certain user, and to add a movie/series to user's list.

A service could use our API to fetch all of the lists of movies and series in our API. These lists could be used to calculate various metrics, such as the popularity of a single movie.

## Related work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection. Provide at least one example client that uses this API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---



:pencil2: *Write your text here*

Few APIs can be found, first one is large entity which can be found on: https://developer.themoviedb.org/reference/intro/getting-started 

This API includes a lot of different endpoints, just to name a few:
https://api.themoviedb.org/3/account/{account_id}/favorite 
https://api.themoviedb.org/3/account/{account_id}/favorite/movies
https://api.themoviedb.org/3/account/{account_id}/watchlist/movies

(The documentation includes a sidebar listing all available endpoints.)


This seems to be CRUD REST, even though it doesn't have HATEOAS. There's options for creating, reading, updating and deleting. Uses standard HTTP methods, has structured response and is resource based which can be seen from the URL in different endpoints.

One example client, which utilizes this api:
https://www.nuget.org/packages/Hasseware.TheMovieDB/
Wrappers&libraries (https://developer.themoviedb.org/docs/wrappers-and-libraries)

Also there's some APIs, which share likeness but don't exactly provide the same utility as we've chosen to provide in ours. These could though have great synergy between if we want to utilize these:
https://github.com/KimFarida/MovieRecommenderAPI
https://github.com/teja0508/API-Movie-recommender-systems
https://www.omdbapi.com




---


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Diagram & text| Aleksanteri Kylmäaho| 2h |
|Writing & planning|Tomi Nikula|2h| 
|Writing & planning| Emil Kelhälä | 2h | 
|Writing| Joonas Kelloniemi | 1h | 
|||| 