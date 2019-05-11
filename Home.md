## Maple - A UI for Data Science

Don't like reading? No problem, just check out the <a href="#">demo</a>!

**Maple** is a web application to manage metadata and analytics for Data Science organisations. It sets out to elegantly solve the problem of tracking data elements and data assets, the users and roles of these data assets, and how data is used. It is a solution experience for data scientists and more transparent data governance. 

As a UI solution, **Maple** is fairly opinionated: it provides a means a managing metadata, master data, users and roles, research, and request tracking, managing research. It also provides a way to manage data element lineage. As an architecture however, is aims to be platform agnostic, easy to integrate into existing solutions, and ready to scale, can be easily integrated into organisations of different technical maturity.

**Maple** has evolved as a code base from solving problems in the last few roles I have had in organisations, which been around doing data science and managing data governance, and has been designed to provide a easy to implement solution to manage the management and movement of information in organisations. Finding myself at different, analytics in a simple way. Balance of senior management needing transparency, and a good experience for data scientists, safety for governance. I needed a far more pragmatic decision that other metadata managements, and also intuitive tools. Many organisations will touch aspects of data assets in ad-hoc ways, and it becomes critical to build tools that can exist in differing IT, scale easily, and are easy to use. 

There are two applications underpinning the project, as well as an R analytics server. The first is the main application itself (just called **Maple**). A high level overview of its features include: 
 
* A metadata repository to track data assets
* Track data element to understand issues of data integrity
* Track uses and roles of those assets
* Track use of data assets in projects
* Track the movement of data 
* Manage approval chains typical (managing ethics approvals, inter-agency approvals etc.)
* API First set up, authentication and tracking, scaleability
* Integration of data science

The second, **Maple-API**, is far simpler, just a web layer to manage which together form a nice group of web services. For those who have seen OMDB data API, you will notice similar design approach. 

The decision to use the python Django framework has been made because, not only because its so great to work with, but its a really nice fit if you working in Data heavy places. There is a nice synergy that starts to emerge using the same language for different ends across analytics. I have found that this data science teams pragmatic, in Data Science organizations, users of R and Python, address different  different cultures tend to emerge when you are building web, and this is one of the benefits. kind of SQL backend (the demo version has SQLITE), and Materialize css. Maple is really suited to orgnisations government, which have messy multiple settings. I have found in these settings that provision an internal server, You get really nice cross polination,  scientist types on the stack is also really good way for testing. 

This has been coupled coupled with a conscious decision to avoid JavaScript heavy applications. I spent alot of years working with Angular or React, these days, interactivit web.  reality is that for Data Science heavy orgnisations, Javascript is a pain and it is far cleaner. There is some under the hood managing implementation of Material CSS. This also provides a nice delineation to move to typical SPA style apps with heavy web interatictivy into R Shiny apps, cleaner way to manage the skills sets in the organisation. 

The code is robust, but still very much in beta. Will raise issues, get involved in this project let me know. 

Jamie Gabriel
<a href="#">La Data Vita</a>

