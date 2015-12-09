# 1 Prerequisites
### Creating new Twitter App 
<p><b>1.1</b> Click on "Create New App" button at <a href="https://apps.twitter.com">apps.twitter.com</a> as shown below.</p>
![](http://openspinoza.org/assets/images/setup-1.jpg)
<p><b>1.2</b> Fill out the form by giving your App name, Description of your App, complete url address of your website and Call-back url which is optional. As shown in figure.</p>
![](http://openspinoza.org/assets/images/setup-2.jpg)
<p><b>1.3</b> check term and conditions checkbox and click on "Create your Twitter Application" button.</p>
![](http://openspinoza.org/assets/images/setup-3.jpg)
<p><b>1.4</b> On next page, get your app keys from "Keys and Access Tokens" tab.</p>
![](http://openspinoza.org/assets/images/setup-4.jpg)
<p><b>1.5</b> Generate your account access token by clicking "Create my access token" button.</p>
![](http://openspinoza.org/assets/images/setup-5.jpg)
<p><b>1.6</b> Copy your access tokens as shown below.</p>
![](http://openspinoza.org/assets/images/setup-6.jpg)
# 2 Environment setup
<p><b>2.1</b> On Windows:<br>Make a writable file with the name of tsak.properties on any disk (D,E,F,C,G etc), fill it with your app provided credentials. As shown in figure.
![](http://openspinoza.org/assets/images/environment-v.jpg)
After that go to Control Panel -&gt; System and Security -&gt; System -&gt; Advanced system settings -&gt; Environment variables -&gt; New <br> Fill the variable name and variable value fields. The variable value should contain the path of the tsak.properties file.</p>
![](http://openspinoza.org/assets/images/window.jpg)
<p><b>2.2</b> On Linux:<br></p>
<code> vi /.bash_profile </code>OR<code> vi /.bashrc TSAK_CONF=PATH to tsak.propertise file</code>   
(make sure directory have read permissions)
<code> source /.bash_profile </code> OR <code> source /.bashrc echo $TSAK_CONF</code>
 <p><b>3.1</b> On Windows:<br>
			 Run <code>startup.bat</code> file
			 </p>
			 
			 <p><b>3.2</b> On Linux:<br>
			 Run <code>startup.sh</code> file
			 </p>
			 <h4>NOTE:</h4>
			 <ul>
				<li>New option <code>-limit</code> added which specifies the number of api calls to be consumed for the commands which require more than one api call, default <code>-limit 1</code></li>
				<li>For detail description on available commands refer to: <a href="http://openspinoza.org/tsak/commands">http://openspinoza.org/tsak/commands</a></li>
			</ul>
