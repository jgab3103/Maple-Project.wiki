The Data Assets module has the following modules found in <code>data_assets/models.py</code>

<br/><b>DataAssets</b><br/>
<i>Foreign Keys</i>: None<br/>
<i>Related Keys</i>: Data Assets<br/>
asdasdfasdfasdfasdf

<br/><b>DataElements</b> <br/>
<i>Foreign Keys</i>: None<br/>
<i>Related Keys</i>: Data Assets<br/>
asdasdfasdfasdfasdf
* DataElementAcceptedValues - 
* DataAssetRoles - 
* DataAssetBreaches - 

<br/><b>Usage notes</b></b>
The attributes in the DataAssets model are typical of what you would see, and you might not need these, multiple business units in an organisation so just change to suit your needs. There are also some governance tracking here (such as tracking assets that might not be used. Like other assets, idea of related documentation. In government organisations in particular you will tend to see document repositories like HPRM, and while it would be nice to move away from this, you need to pragmatic. 

Most ele that there is  notion of related assets, or assets that are umbrellas for assets, which is the focus of, to capture tree like structures. Note also that the attribute of <code>currently_active</code> acts as a filter to the front end view. 