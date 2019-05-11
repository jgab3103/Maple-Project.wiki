## Maple - A UI for Data Science

Don't want to read? In that case, just check out the <a href="#">demo</a>!

**Maple** is a web application to manage metadata and analytics for Data Science organisations. It sets out to elegantly solve the problem of tracking data assets and data asset use, to provide a better,  experience for data scienctists and more transparent data governance. 

As a UI solution, **Maple** is fairly opinionated: it provides a means a managing metadata, master data, users and roles, research, and request tracking, managing research. It also provides a way to manage data element lineage. As an architecture however,to be platform agnostic, easy to integrate into existing solutions, and ready to scale, can be easily integrated into organisations of different technical maturity

**Maple** has evolved out the last few roles I have had in organisations, in needing a fast solution to manage the management and movement of information in organisations. Finding myself at different, analytics in a simple way. Balance of senior management needing transparency, and a good experience for data scientists, safety for governance. I needed a far more pragmatic decision that other metadata managements, and also intuitive tools. Many organisations will touch aspects of data assets in ad-hoc ways, and it becomes critical to build tools that can exist in differing IT, scale easily, and are easy to use. 

There are two applications underpinning the project, as well as an R analytics server. The first is the main application itself (just called **Maple**). A high level overview of its features include: 
 
* A metadata repository to track data assets
* Track data element to understand issues of data integrity
* Track uses and roles of those assets
* Track use of data assets in projects
* Track the movement of data 
* API First set up, authentication and tracking, scaleability
* Integration of data science

The second, **Maple-Data-API**, is far simpler, just a web layer to manage which together form a nice group of web services. 

The decision to use the python Django framework, align to cultures that are moving to Data Sciennce shops. There is a nice synergy that starts to emerge using simple. any kind of SQL backend (the demo version has SQLITE), and Materialize css. Maple is really suited to orgnisations government, which have messy multiple settings. I have found in these settings that provision an internal server, 

This is coupled with a concious decisino. For this applicaiton, I have made a concious decision to  way from JavasSript. The reality is that for Data Science heavy orgnisations, Javascript is a pain and it is far cleaner. I have found that this application also allows you to manage data science teams pragmatic, in Data Science organizations, users of R and Python, different cultures tend to emerge when you are building web, and this is one of the benefits. You get really nice cross polination,  scientist types on the stack is also really good way for testing. If you are running Maple in production I would suggest expertise in database and Authentication, and expertise with Docker. 




Maple aims to be opinionated at UI, and movement and naming of data assets, but flexible in terms of the underlying implementation. It is possible to take this approach for small, and this project came out of working in many organisations, and needding to create a quick solution for the movement of information, and differing part so Tech. It is essentially a UI solution of what information should look like across the organisation. 

Maple is simplicity and flexibility, modular web application. It makes an effort to avoid javascript heavy implementation, and takes organisational structure into account through its design. 
