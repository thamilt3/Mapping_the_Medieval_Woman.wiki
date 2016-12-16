PYRVA - Make your own website

Try/except v if/else

How decide is something is an int?

s - string with data from keyboard

const - in C++ cannot change the type
Python is not type-const

Never precise definition of what can be int’s
	language
	environment
	
Python is to just try it - “gracefully fail”

try:
	i = int (s)
	

Python knows

false - similar to empty if evaluate with int

U/R is an Oracle shop - Python on top of cx oracle

hasattr - has attribute  - iterate to test for “falseness”

Modules already for you to use ““batteries included” modules”- 
functors import reduce
Operator import and_


Try to get everything into one line

Website construction:  
Chris May works at Punch
storiesinmypocket.com

Website through web browser - html, css, js
Python - web framework - only really touch on html - in form of templates - bedrock of website - take content from db or Api to make page

Building blogging site

what is a template - can be just parcels of a page
Template for article, template for page of parcels

html created when someone requests the page - talk back and forth until site created

What more to do with templates - makes updating the website much easier and take less time - flexible and extensible

CMS needed for media content

Web site - pages - customized interaction and design - purposeful in how user interacts with content

Web app - about the data

What about a web page makes it more than just partials

Statamync - static and dynamic framework


Scenarios:
Get up and running quickly
don’t need css
no server
Wix, squarspace, wordpress, ghost, shopify (ISP, design constraints, limit space, limit traffic)
	use templates, plug-ins and themes made
	can learn html, css, js as you go
	easiest way to get website
	maintenance provided
Disadvantages - can only do what platform provides
	more expensive

Scenario 2: full control over html, css, and js
	don’t want to mess with server stuff
	static site generator: modify/create templates, edit content, generator creates static website, all that is left is to upload to server
	advantages: simplest to make own website, great speed, very low cost, little to maintain, excellent security
	nearlyfreespeach.net - run static site for less than $10/year
	no dynamic anything without a third party option (comments, forms)
	Not for frequently updated content
	Lektor (getlektor.com), Pelican (docs.getpelican.com)
Once set up and told where to go, will upload new files - easily archived - perfect for the museum exhibition sites
	Can have the site on local machine generate from here
	files to save data - no database - mark-up

	Scenario 3 - Django
	web app and sites, Instagram, Bitbucket, The onion
	built in 2003
	like Python - batteries included framework
	easy to add functionality if you are able to follow the framework - specific need, you are fighting the framework.
Get a lot for free if you keep up with it - i.e.: coming up real-time communication with the browser


Django
	Large community to answer questions 
	Plug-in eco system, very large
	Documentation: very good documentation online and in code
	Tutorials: Tons of tutorials from beginners up
	Django girls tutorial - encouraging women to code - goes through everything
	Support sql light, pip install, mysql, 
	Require python on the server, except on static site
	
Web application frameworks
Scenario 4 - JS web app that consumes data through rest apis
Scenario 5 - Building a micro service to extend functionality to an existing monolith site

Flask - most popular web framework in python
	Pinterest - April fool’s joke in 2010
	tiny framework, no batteries included
	large ecosystem/community
	dependencies - write “glue code” to connect them.
	tiny, slim
	lots of services can download functionality to website
	can be hard to manage as project grows
	good for: microsercvices, rest endpoints, gluing an idea into existence
	not for beginner
	tutorials , lots for intermediate and up
	Flask - you need to write your own security, Django does it for you

Scenario 6
	building a web application that can grow to handle mobile apps and additional functionality
	Pyramid - try pyramid.com
	Mozilla, yelp , dropbox, python’s “warehouse” (pip install will be using Pyramid)
	since 2008 - long legacy, 
	Gives you platform and infrastructure to program your solution
	designed to be and remain flexible
	can be expected to scale well from a small to large project
	great for TDD (method of developing software)

Pyramid might eclipse Flask


Web2py - batteries included, rapid prototyping

Weepy - designed for simplicity, great speed benchmarks

Bottle - personal projects, learn how frameworks work
CherryPy - write less code, mature project

use to run raspberry pas

Not sure - run through tutorial - check out open source projects and reuse the code in your application

Not sure build the first simple iteration of your web site then go to the deployment section tomato it accessible on the web

Its best to learn one framework first instead of bouncing around trying to understand every framework


CMS - content management system - Wagtail - easy, user interface is easy - 
