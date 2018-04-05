Welcome to the SeleniumBegin wiki!
-------------
username :
id =username

password:
name ="pw"

login 
classname=button r4 wide primary

id ="Login"


xpath login 



#forgot_password_link

error message:
('#error'

<input class="input r4 wide mb16 mt8 username" type="email" value="" name="username" id="username" style="display: block;">

 
 facebook
<input type="email" class="inputtext" name="email" id="email" tabindex="1" data-testid="royal_email">

Login 
<input value="Log In" tabindex="4" data-testid="royal_login_button" type="submit" id="u_0_2">

$X("//input[@value='Log In']")

//*[@id="u_0_2"]	

#login_form > table > tbody > tr:nth-child(2) > td:nth-child(1)

----
Rediff

css 
Signin
a[title*='Sign in']


 user name 
$x("//input[contains(@id,'logi')]")
 password
$x("//input[contains(@type,'pass')]")

---


qa click academy 

Abosulte xpath :

Selenium 

("//section/div/div/div/div/ul/li[2][@id='tablist1-tab2']")

xpath

("//*[@id='tablist1-tab1']/following-sibling::li[1]")
parent traverse

("//*[@id='tablist1-tab1']/parent::ul")

--

Evey object may not have ID, className or name- Xpath and CSS Preferred
Alpha numeric id may vary on every refresh- check
Confirm the link object with anchor "a" tag
Classes should not have spaces- Compound classes cannot be accepted
Multipl values - Selenium identifies the first one- Scans from top left
Double quotes inside double quotes are not accepted
Xpath/CSS  can be defined in n number of ways
Rightclick copy on blue highlighted html code to generate xpath
Firepath depreciated from firefox- 
when xpath starts with html-Not reliable- Switch browser to get another one
There is no direct way to get CSS in chrome. You will find it in tool bar
Degrade browser to less firefox 55 to ge Firepath
$("") - for css ,    $x("")   or xpath
//tagName[@attribute='value']  - xpath syntax
tagName[attribute='value']  -CSS  tagName#id- CSS   tagname.classname- CSS
//tagName[contains(@attribute,'value')]  - xpath regular expression
tagName[Atrribute*='value'] - Css regular expression

---

What is the difference between Relative and
absolute xpath?
Relative- Doesnot depend on parent nodes
Parent/child- Absolute xpath –

How to traverse to sibling element using
xpath?
.//*[@id=&#39;tablist1-tab1&#39;]/following- sibling::li[2]
How to traverse back to Parent element from
Child element using Xpath?
.//*[@id=&#39;tablist1-tab1&#39;]/parent::ul
How to identify element with Text based?

#forgot_password_link

error message:
('#error'

<input class="input r4 wide mb16 mt8 username" type="email" value="" name="username" id="username" style="display: block;">

 
 facebook
<input type="email" class="inputtext" name="email" id="email" tabindex="1" data-testid="royal_email">

Login 
<input value="Log In" tabindex="4" data-testid="royal_login_button" type="submit" id="u_0_2">

$X("//input[@value='Log In']")

//*[@id="u_0_2"]	

#login_form > table > tbody > tr:nth-child(2) > td:nth-child(1)

----
Rediff

css 
Signin
a[title*='Sign in']


 user name 
$x("//input[contains(@id,'logi')]")
 password
$x("//input[contains(@type,'pass')]")

---

qa click academy 

Abosulte xpath :

Selenium 
---
Hanlding static elements :+1: 
 Select s =new Select()