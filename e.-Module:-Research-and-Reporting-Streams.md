The Research and Reporting Stream module has the following modules found in <code>data_assets/models.py</code>: 

<br/><b>DataProjects</b>
<br/><b>DataProjectInvestigators</b>
<br/><b>DataProjectOutput</b>
<br/><b>DataProjectOutputInvestigator</b>
<br/><b>RequiredApprovals</b>

<br/>The complete model architecture for this application can be found <a href="#">here</a>.

<br/><b>Usage notes</b>

The attributes in the **DataAssets** model are typical of what you would see, and you might not need these, multiple business units in an organisation so just change to suit your needs. There are also some governance tracking here (such as tracking assets that might not be used. Like other assets, idea of related documentation. In government organisations in particular you will tend to see document repositories like HPRM, and while it would be nice to move away from this, you need to pragmatic. 

Most ele that there is  notion of related assets, or assets that are umbrellas for assets, which is the focus of, to capture tree like structures. Note also that the attribute of <code>currently_active</code> acts as a filter to the front end view. 

**DataElements** and **DataAcceptedValues** is probably one of the most difficult models to get right. This has been simplified as much as possible

**DataAssetRoles** are and note the choices, which typical you might been working in a data governance framework. 

**DataAssetBreaches** here as well, and there are more complicated ways to manage breaches, layers of information. So the presence here is just that this is important. With breaches you, also forms etc

The research and reporting streams module in Maple is a way to manage outputs. Ideally you want data access to be limited not to data, but to data use. The **Maple** application allows both ways and you should make a decision on this. The architecture of the research and reporting models can be seen in the figure below. 


Like requests, it is possible to create notes and tasks. For different implmentations I have done, also created, multiple ethics depending on your domain. Note at the project outputs level, you may also want to track lifecycle of the projects. 