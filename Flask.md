`from flask import Flask`<br/>
> _I want to create a new web application, and I want this web application to be a Flask web app. "__name__" represents this current file. This file is going to represent my web application_<br/>

`app = Flask(__name__)`<br/>
> _Create a var called app_<br/>
> _Flask is defined in terms of route, where route is part of URL that user typed in_<br/>
> _"/" represents the default page_<br/>
> _When the user goes to the default "./" URL, the functions followed this line of code are what I want to execute_<br/>

@app.route("/")

