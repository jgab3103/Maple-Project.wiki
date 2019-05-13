## Maple - A UI for Data Science

Don't like reading? No problem, just check out the <a href="#">demo</a>!

**Maple** is a web application for metadata management and tracking analytics projects for organisations concerned with data science and analytics. It sets out to elegantly and intuitively solve the problems around tracking data assets, data elements, data user and role security, and managing data requests and projects. It is intended to make a life far simpler for anyone involved in an organisation's data science, data governance, research and reporting. 

As a UI solution, **Maple** is fairly opinionated. It provides a particular to manage and present metadata, master and reference data, users and role security, research programs of work, and data requests. It is also especially well suited to managing problems of data element lineage. 

As an overall approach to data science architecture however, **Maple** sets out to be flexible, and is easy to integrate into existing solutions and designed to be simple and intuitive to interact with. Its also well suited scaling, and is flexible to integrate into organisations that might have varying degrees of analytics and technical maturity.

**Maple** started life as a bunch of Django Apps that I found to come in handy when going to roles around data science and data governance. Many of the roles I have had have been in places who have been undergoing a turburlent transition to data analytic. As such, **Maple** has a focus on the solving the basics around tracking and naming data assets, and being used to embed a culture of data science. **Maple** also aims to be pragmatic above all. It came about after not finding tools that were intuitive to manage data assets and users, and where I need the flexibility of scaleable solutions in more traditional big IT approaches. 

**Maple** consists of a two Django applications underpinning the project, and id integrated to an R analytics server. The first is the main application itself (just called **Maple**) has the following features: 
 
* A metadata repository to track data assets, data elements, data users and roles
* Functionality to manage data lineage of elements between assets
* Track uses and roles of those assets
* Track use of data assets in projects
* Track the movement of data 
* Manage approval chains typical (managing ethics approvals, inter-agency approvals etc.)
* API First set up, authentication and tracking, scaleability
* Integration of data science

A second application, **Maple-API**, is far simpler, just being a web layer to manage which together form a nice group of web services. For those who have seen OMDB data API, you will notice similar design approach. 

The decision to use python Django framework has been made because, not only because its so great to work with, but its a really nice fit if you working in Data heavy places. There is a nice synergy that starts to emerge using the same language for different ends across analytics. I have found that this data science teams pragmatic, in Data Science organizations, users of R and Python, address different  different cultures tend to emerge when you are building web, and this is one of the benefits. kind of SQL backend (the demo version has SQLITE), and Materialize css. Maple is particualrly suited to orgnisations government, which have messy multiple settings. I have found in these settings that provision an internal server, You get really nice cross polination,  scientist types on the stack is also really good way for testing. 

This has been coupled coupled with a conscious decision to avoid JavaScript heavy applications. I spent alot of years working with Angular or React, these days, interactivit web.  reality is that for Data Science heavy orgnisations, Javascript is a pain and it is far cleaner. There is some under the hood managing implementation of Material CSS. This also provides a nice delineation to move to typical SPA style apps with heavy web interatictivy into R Shiny apps, cleaner way to manage the skills sets in the organisation. 

The code is robust, but still very much in beta. Will raise issues, get involved in this project let me know. 

Jamie Gabriel
<a href="#">La Data Vita</a>

