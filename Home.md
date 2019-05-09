## Maple - A UI for Data Science

**Maple** is a web application to manage metadata and analytics for Data Science organisations. **Maple**. Its sets out to elegantly solve the problem of tracking data assets and data asset use, to provide a better experience for data scienctists and more transparent data governance. As a UI, **Maple** is opinionated: it provides ways of managing metadata, master data, users and roles, and request tracking. But at the same time it aims to be platform agnostic, easy to integrate into existing solutions, and ready to scale. 

**Maple** I have had, I will end up buildnig some king of web solutino I am in I will end up buidling  just as quick way to mange the tracking and movement of infromation. **Maple** is a pragmatic reponse to this. It is build using Django, using simple. any kind of SQL backend (the demo version has SQLITE), and Materialize css. Maple is really suited to orgnisations government, which have messy multiple settings. I have found in these settings that provision an internal server, 

There are three streams of the **Maple** project (being three web applications). There is the main application itself (just called **Maple**), the **Maple-Data-API**, and the **Maple-Incubator**, which together form a nice group of web services to reflects the data science architecture for any organisation

For this applicaiton, I have made a concious decision to  way from JavasSript. The reality is that for Data Science heavy orgnisations, Javascript is a pain and it is far cleaner. I have found that this application also allows you to manage data science teams pragmatic, in Data Science organizations, users of R and Python, different cultures tend to emerge when you are building web, and this is one of the benefits. You get really nice cross polination,  scientist types on the stack is also really good way for testing. If you are running Maple in production I would suggest expertise in database and Authentication, and expertise with Docker. 


Some features of the application are: 
* A metadata repository to track data assets
* Track data element to understand issues of data integrity
* Track uses and roles of those assets
* Track use of data assets in projects
* Track the movement of data 
* API First set up, authentication and tracking, scaleability
* Integration of data science

Maple aims to be opinionated at UI, and movement and naming of data assets, but flexible in terms of the underlying implementation. It is possible to take this approach for small, and this project came out of working in many organisations, and needding to create a quick solution for the movement of information, and differing part so Tech. It is essentially a UI solution of what information should look like across the organisation. 

Maple is simplicity and flexibility, modular web application. It makes an effort to avoid javascript heavy implementation, and takes organisational structure into account through its design. 
