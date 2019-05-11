The News and Resources module has the following modules found in <code>data_assets/models.py</code>: 

<br/><b>DataAssets</b>
<br/><b>DataElements</b>
<br/><b>DataElementAcceptedValues </b>
<br/><b>DataAssetRoles</b>
<br/><b>DataAssetBreaches</b>

<br/>The complete model architecture for this application can be found <a href="#">here</a>.

<br/><b>Usage notes</b>

The attributes in the **NewsAndResources** model are typical of what you would see, and you might not need these, multiple business units in an organisation so just change to suit your needs. There are also some governance tracking here (such as tracking assets that might not be used. Like other assets, idea of related documentation. In government organisations in particular you will tend to see document repositories like HPRM, and while it would be nice to move away from this, you need to pragmatic. 

Most ele that there is  notion of related assets, or assets that are umbrellas for assets, which is the focus of, to capture tree like structures. Note also that the attribute of <code>currently_active</code> acts as a filter to the front end view. 

**DataElements** and **DataAcceptedValues** is probably one of the most difficult models to get right. This has been simplified as much as possible

**DataAssetRoles** are and note the choices, which typical you might been working in a data governance framework. 

**DataAssetBreaches** here as well, and there are more complicated ways to manage breaches, layers of information. So the presence here is just that this is important. With breaches you, also forms etc

There is a news module in the application, allowing managing optional putting on news to the front page of the application. I have left this in mostly as it is simple way of managing communication team, and you need to find ways to build data science community. 

In the implmenetations to date, however, I have ended up swapping this out with somethign like MS Teams, or Confluence site. **Maple** is geared towards managing data assets and projects, requests, things that those products tend to do in a messy way, but it doesn't have sophistication in communication management that you would see in some of those other projects. Getting this right will depend on the overall culture of how information functions in the organisation. Using django as a community wiki space there is not much point doing this if you have something better, managing notifications, better to put them somewhere else. 

The resources page is just static HTML, which I found is handy rather than handing a user of to, standard connectino information, getting started resources. 

The module itself is dead simple, and if you can choose boolean, using files news/views.py, news/models.py. It supports markdown with a safe tag when it is rendered in. But it is a hacky way to do this. In the absence of something better feel free to use, or develop into messaging system for users