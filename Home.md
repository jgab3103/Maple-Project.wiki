## Maple - A UI for Data Science

Don't like reading eh? No problem, just check out the <a href="http://209.97.162.235/maple/">demo</a>!

**Maple** is a web application for managing metadata, research and reporting programs of work, data requests, and is well suited for organisations involved with data science and analytics. **Maple** sets out to elegantly and intuitively solve problems that arise when tracking data assets, data elements, data users and roles, and managing data requests and data related projects. It aims to make life far simpler for anyone involved in at organisation's data science, reporting and analytics capability, or data management and governance.

As a UI solution, **Maple** is fairly opinionated. It provides a particular way to manage and present metadata, master and reference data, users and role security, research programs of work, data element lineage and data requests. 

As an overall approach to data science architecture however, **Maple** sets out to be flexible! It is easy to integrate into existing solutions, and designed to be simple and intuitive to interact with, both as a developer and user. Its also well suited scaling, and can be painlessly integrated into organisations that might have varying degrees of analytics and technical maturity, as well as existing analytics products.

**Maple** started life as a loosely related group of web apps that I found to come in handy whenever I was heading into roles dealing with any kind of organisational data science, reporting and data governance. Many of the roles I have had have been in places who have been undergoing a turbulent transition to data analytics. As such, **Maple** has a big focus on getting the basics right with minimum fuss: tracking and naming data assets, keeping things secure, and setting the seen for a data culture. **Maple** also aims to be pragmatic above all, and is a response to being able to finding tools that were intuitive to manage data assets and users, or not flexible to integrate into existing solutions and complicated or legacy IT. 

Here is a high level of view of what **Maple** can do: 
 
* A metadata repository to track data assets, data elements, data users and roles
* Track and manage data lineage of elements between assets and the relationships of elements across assets
* Track uses and roles of those assets
* Track use of data assets in projects
* Track the movement of data through, in and out of organisations
* Manage data approval chains typically found in in orgnisation (managing ethics approvals, inter-agency approvals etc.)
* API First set up, authentication and tracking, scaleability
* Integration into data science tools and languages

A second application to manage Data APIs, **Maple-API** is also provided as an application template for managing data APIs. For those who have seen OMDB data API, you will notice similar design approach. 

So why did I use the Django framework for Maple? Because its lightning fast for development and execution, highly secure and scalable, and a perfect fit with data organisations of all shapes and sizes. There is also a great synergy that starts to emerge when using Python for web applications as its such a well established language for data science. You can start to cross-pollinate between teams, share good software dev approaches to data scientists if you are building capability. 

**Maple** is also intentionally light on JavaScript and keeps things as clean as possible when it comes to styling (using out of the box materializecss). As powerful as frameworks like Angular and React are, they can lead to structural issues in managing resources in data focused organisations. This is also part of a wider strategy to to push complicated web interactivity tasks into things like R Shiny and Dash apps, apps, cleaner way to manage the skills sets in the organisation. 

I hope you find **Maple** useful. The code, while robust,  still very much beta. I will release it soon into an available github repository. To get involved in this project just get in touch.

Jamie Gabriel<br/>
<a href="#">La Data Vita</a>

