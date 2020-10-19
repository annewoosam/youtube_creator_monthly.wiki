Welcome to the youtube_creator_monthly wiki!

##### In this wiki I am going to document the process of creating a visualization tool for YouTube's Creator Monthly, a report that YouTube e-mails to creators with channels that have activity.

##### YouTube Creator Monthly offers insights into the channel's performance. Most serious channel creators who are focussed on creating publicly available content consistently over time want their channel to grow in numbers and the statistics in the e-mail help measure that performance. The email contains the total number of subscribers, and the net growth or decline in subscribers, views, minutes watched, likes, comments, posts and shares. Because the information comes out on a monthly basis (although the e-mail date is not consistent) it can help show how a channel is doing.

##### One limitation is that the report is very large, and only reports on one month at a time. To start solving this problem, a PostgreSQL database paired later with a Python/Flask/SQLAlchemy/HTML/CSS/Charts.js interface can help visualize progress better so that goals can be set and trends evaluated to identify good or bad interactions that can be corrected.

##### I am going to start with setting up the PostgreSQL database in a MacOS running High Sierra or above running Vagrant as the Virtual Machine, assuming that you already know how to launch Vagrant and have PostgreSQL installed.

##### Keep in mind, that this is only one of a number of datasets that YouTube provides that might be used to improve a channel's understanding of its fan-base by identifying its needs better. Given the smaller amount of datapoints at a high-level it is easier to use for demonstration at the beginning.

##### First, from your Vagrant prompt (indicated by $ hereafter and (env) $for the virtual environment) type psql to launch PostgreSQL.

```sh
(env) $ psql
```

##### You will now see the prompt vagrant=# (indicated by # hereafter)

##### From here create the table youtube_creator_monthly with the following attributes:

```sh
CREATE TABLE youtube_creator_monthly (
creator_monthly_id SERIAL PRIMARY KEY,
channel_name VARCHAR(300) NOT NULL,
email_date DATE NOT NULL,creator_since DATE NOT NULL,
number_subscribers INT NOT NULL,
month_end_at DATE NOT NULL,
subscribers INT NOT NULL,
views INT NOT NULL,
minutes_watched INT NOT NULL,
likes INT NOT NULL,
comments INT NOT NULL,
posts INT NOT NULL,
shares INT NOT NULL
);
```

##### CREATE TABLE YourTableNameHere (YourColumnNameHere YourColumnType(Length) Requirement, repeated and ended with ); Note that the last item is not followed by a comma.

##### Note that SERIAL PRIMARY KEY is used to auto-increment the record id each time a new record is added

##### VARCHAR indicates a text field. It can be followed by empty parentheses or a number of digits to cap the entry at. I would strongly recommend capping if you know a value is not going to exceed a certain length as it saves on memory and also limits the number of entry-points for databases being manipulated or read through injection attacks.

##### NOT NULL indicates that a field is required

##### DATE and INT are the other options we are using. I strongly recommend using the correct data type for the same reasons above and consistency that will make analysis easier later on. 

##### To see your table type:
```sh
# select * from youtube_creator_monthly;
```
##### Some of the data may be cut off if your screen is average-size. Just click inside the table, hold your mouse down and drag left or right to see all of the data.

```sh
 creator_monthly_id | channel_name | email_date | creator_since | number_subscribers | month_end_at | subscribers | views | minutes_watched | likes | comments | posts | shares 
--------------------+--------------+------------+---------------+--------------------+--------------+-------------+-------+-----------------+-------+----------+-------+--------
(0 rows)
```
##### Next we will update the table by entering the relevant data starting from left to right and top to bottom from the e-mail.

##### To do that we will use the format INSERT INTO YourTableNameHere (YourListofColumnValuesYouWillUpdateSeparatedByCommasHere) VALUES (YourListofValuesHere);

##### Note that Dates should be entered in the format 'YYYY-MM-DD' which is 4 digit year, 2 digit month and 2 digit day separated by - and enclosed in single quotes. All values are enclosed in single quotes. I am using data from WinningCheckers because my dad is creating the content for this site and I have access to the reporting and analytical tools, as a result.

```sh
# INSERT INTO youtube_creator_monthly (channel_name, email_date, creator_since, number_subscribers, month_end_at, subscribers, views, minutes_watched, likes, comments, posts, shares) VALUES ('WinningCheckers','2020-10-08','2020-04-01','85','2020-09-30','40','1234','4250','60','23','21','21') 
;
```

##### PostgreSQL responds INSERT 0 1 to indicate a row of data has been successfully inserted into the table. If you select everything from the table typing the request below:

```sh
# select * from youtube_creator_monthly;
```

##### You will see (or your data if you used your own data):
```sh
 creator_monthly_id |  channel_name   | email_date | creator_since | number_subscribers | month_end_at | subscribers | views | minutes_watched | likes | comments | posts | shares 
--------------------+-----------------+------------+---------------+--------------------+--------------+-------------+-------+-----------------+-------+----------+-------+--------
                  1 | WinningCheckers | 2020-10-08 | 2020-04-01    |                 85 | 2020-09-30   |          40 |  1234 |            4250 |    60 |       23 |    21 |     21
```

##### After continuing to enter the handful of emails with new numbers and dates I have a final table for analysis that looks like this:

```sh
 creator_monthly_id |  channel_name   | email_date | creator_since | number_subscribers | month_end_at | subscribers | views | minutes_watched | likes | comments | posts | shares 
--------------------+-----------------+------------+---------------+--------------------+--------------+-------------+-------+-----------------+-------+----------+-------+--------
                  1 | WinningCheckers | 2020-10-08 | 2020-04-01    |                 85 | 2020-09-30   |          40 |  1234 |            4250 |    60 |       23 |    21 |     21
                  2 | WinningCheckers | 2020-09-16 | 2020-04-01    |                 52 | 2020-08-31   |          16 |   943 |            3103 |    20 |        4 |     5 |     12
                  3 | WinningCheckers | 2020-08-26 | 2020-04-01    |                 39 | 2020-07-31   |           8 |   537 |            1846 |     4 |        1 |     1 |      3
                  4 | WinningCheckers | 2020-07-13 | 2020-04-01    |                 29 | 2020-06-30   |           7 |   459 |            1185 |    43 |        2 |     2 |     15
                  5 | WinningCheckers | 2020-06-16 | 2020-04-01    |                 23 | 2020-05-31   |           5 |   369 |             997 |    71 |       10 |    13 |      8
                  6 | WinningCheckers | 2020-05-09 | 2020-04-01    |                 11 | 2020-04-30   |          11 |   721 |            1448 |    19 |        6 |     6 |     21
(6 rows)
```
##### The data YouTube provides is neat. That said, it is a lot to take in and it is hard to visualize month-over-month to see trends. To start preparing for showing the data in charts.js in a browser I am going to create mini-queries showing performance of just one measure over time. Since the channel is the same, I will only take two data points, one for the x-coordinate on the graph and one for the y-coordinate. Doing this will allow me to check that the data was entered correctly before I go any further.

##### Here are the select statements and their output:

```sh
vagrant=# select month_end_at, number_subscribers from youtube_creator_monthly;
 month_end_at | number_subscribers 
--------------+--------------------
 2020-09-30   |                 85
 2020-08-31   |                 52
 2020-07-31   |                 39
 2020-06-30   |                 29
 2020-05-31   |                 23
 2020-04-30   |                 11
(6 rows)


vagrant=# select month_end_at, subscribers from youtube_creator_monthly;
 month_end_at | subscribers 
--------------+-------------
 2020-09-30   |          40
 2020-08-31   |          16
 2020-07-31   |           8
 2020-06-30   |           7
 2020-05-31   |           5
 2020-04-30   |          11
(6 rows)

vagrant=# select month_end_at, views from youtube_creator_monthly;
 month_end_at | views 
--------------+-------
 2020-09-30   |  1234
 2020-08-31   |   943
 2020-07-31   |   537
 2020-06-30   |   459
 2020-05-31   |   369
 2020-04-30   |   721
(6 rows)

vagrant=# select month_end_at, minutes_watched from youtube_creator_monthly;
 month_end_at | minutes_watched 
--------------+-----------------
 2020-09-30   |            4250
 2020-08-31   |            3103
 2020-07-31   |            1846
 2020-06-30   |            1185
 2020-05-31   |             997
 2020-04-30   |            1448
(6 rows)

vagrant=# select month_end_at, likes from youtube_creator_monthly;
 month_end_at | likes 
--------------+-------
 2020-09-30   |    60
 2020-08-31   |    20
 2020-07-31   |     4
 2020-06-30   |    43
 2020-05-31   |    71
 2020-04-30   |    19
(6 rows)

vagrant=# select month_end_at, comments from youtube_creator_monthly;
 month_end_at | comments 
--------------+----------
 2020-09-30   |       23
 2020-08-31   |        4
 2020-07-31   |        1
 2020-06-30   |        2
 2020-05-31   |       10
 2020-04-30   |        6
(6 rows)

vagrant=# select month_end_at, posts from youtube_creator_monthly;
 month_end_at | posts 
--------------+-------
 2020-09-30   |    21
 2020-08-31   |     5
 2020-07-31   |     1
 2020-06-30   |     2
 2020-05-31   |    13
 2020-04-30   |     6
(6 rows)

vagrant=# select month_end_at, shares from youtube_creator_monthly;
 month_end_at | shares 
--------------+--------
 2020-09-30   |     21
 2020-08-31   |     12
 2020-07-31   |      3
 2020-06-30   |     15
 2020-05-31   |      8
 2020-04-30   |     21
(6 rows)
```

##### Here's a summary of the select statements:
###### select month_end_at, number_subscribers from youtube_creator_monthly;
###### select month_end_at, subscribers from youtube_creator_monthly;
###### select month_end_at, views from youtube_creator_monthly;
###### select month_end_at, minutes_watched from youtube_creator_monthly;
###### select month_end_at, likes from youtube_creator_monthly;
###### select month_end_at, comments from youtube_creator_monthly;
###### select month_end_at, posts from youtube_creator_monthly;
###### select month_end_at, shares from youtube_creator_monthly;

##### I can now begin building SQLAlchemy queries that take the two column's data points and convert them to two separate lists so that Python can route the data through a server.py file using Flask and SQLAlchemy to a HTML-based front-end that uses Charts.js. By substituting the lists instead of hard-coded numbers in the areas containing the data for the x and y coordinates the charts will update as new data is added in psql or later through an HTML input form that routes the data back to psql then re-renders it on refresh of the page. At a later date, I might set-up a service on the email account such as CloudIQ to extract the email data relatively automatically so that data entry is even easier, as well as a macro to write the SQL INSERT statement. Alternately, once happy with my prototype, I might check whether YouTube has an API that can retrieve this data automatically.


##### To prepare for using SQLAlchemy queries I am going to create a model.py file. This Python file will create an object connected to the PostegreSQL database that can have the attributes we defined above: 
a creator_monthly_id as the primary id which auto increments, a channel name, e-mail date, number of subscribers, a month end, and growth or loss numbers for subscribers, views, minutes watched, likes, comments, posts and shares.

To create the file open a text-editor or Visual Studio Code with extensions such as a linter to catch errors
and type:

##### model.py
```sh
from flask_sqlalchemy import SQLAlchemy

import datetime

db = SQLAlchemy()

class Creator(db.Model):
    """A class for creator monthly."""
    
    __tablename__ = 'creators'

    creator_monthly_id = db.Column(db.Integer, autoincrement=True, primary_key=True)

    channel_name = db.Column(db.String)

    email_date = db.Column(db.Date)

    number_subscribers = db.Column(db.Integer)

    month_end_at = db.Column(db.Date)

    subscribers = db.Column(db.Integer)

    views = db.Column(db.Integer)

    minutes_watched = db.Column(db.Integer)

    likes = db.Column(db.Integer)

    comments = db.Column(db.Integer)
 
    posts = db.Column(db.Integer)
 
    shares = db.Column(db.Integer)

    def __repr__(self):
        return f'<Creator creator_monthly_id={self.creator_monthly_id} channel_name={self.channel_name}>'

def connect_to_db(flask_app, db_uri='postgresql:///youtube_creator_monthly', echo=True):

    flask_app.config['SQLALCHEMY_DATABASE_URI'] =db_uri

    flask_app.config['SQLALCHEMY_ECHO'] = echo

    flask_app.config['SQLALCHEMY_TRACK_MODIFICATIONS'] = False

    db.app = flask_app
    
    db.init_app(flask_app)

    print('Connected to the db!')

if __name__ == '__main__':

    from server import app

    connect_to_db(app)
```

##### The first item tells the system to import flask-sqlalchemy and specifically calls SQLAlchemy to minimize the strain on resources.

##### The second requests the date time library from Python's built-in functions to format the date

##### The Class defines the object and its attributes. Each attribute is a column (db.Column) and has a certain type (db.Integer or db.Date or db.String). The primary key has autoincrement=True. Casing is important. Dunder repr (__repr__) defines what to return when the class is called.

##### The function connect_to_db opens a connection to PostgreSQL.

##### Dunder main (__main__) tells model.py to launch server.py's app if run directly.

##### Since server.py will need to be called it will need to have the basic elements set-up at this point.

##### server.py
```sh


"""Server for youtube_monthly_creator app."""

from flask import Flask

from flask_sqlalchemy import SQLAlchemy

db = SQLAlchemy()

# created import allowing connection to database

from model import connect_to_db, Creator, db

app = Flask(__name__)

if __name__ == '__main__':

# added connection to database

    connect_to_db(app)

# during development

    app.run(host='0.0.0.0', debug=True)

# in production

    #app.run()
````

##### The server.py file imports flask to provide server functionality, and connects model.py and the database.

##### To check the model.py file exit psql using \q

```sh
# \q
```

##### Pip install any required items noted in the from lines of the two files plus pyscopg2, then exit the virtual environment and cd back to the folder to create the youtube_creator_monthly database then relaunch the virtual environment and launch ipython interactive for model.py to create the table. 

```sh
(env) $ pip install flask
(env) $ pip install flask_sqlalchemy
(env) $ pip install psycopg2
(env) $ CTRL-D
$ cd vagrant
$ vagrant up
$ vagrant ssh
$ cd src/youtube-creator-monthly
$ createdb youtube_creator_monthly
$ virtualenv env
$ source env/bin/activate
(env) $ ipython -i model.py
In [1]:db.create_all()   
```
##### Create your test data by defining a class name and specifying the table to use and the attributes of each column similar to how you did in psql. Note that, unlike psql, the numbers or integers must not be enclosed in single quotes.

```sh
In [2] test_month = Creator(channel_name='WinningCheckers', email_date='2020-01-31',number_subscribers = 1, month_end_at='2019-12-31', subscribers=0, views=1, minutes_watched=2, likes=3, comments=4, posts=5, shares=6)
```
##### Add and commit the data
```sh
In [3] db.session.add(test_month)
In [4] db.session.commit()
```
##### Test the data
```sh
In [5] creator = Creator.query.first()
```
```sh
In [6] creator
```
##### If, using the test case, you received Creator creator_monthly_id=1 channel_name=WinningCheckers as a response the model should be good to go onto writing files to load the data and then writing and checking your SQLAlchemy queries.

##### To seed the database with actual data to create the charts, I am now going to write a creator.json file containing the data, seed_database.py and crud.py files to leverage Python to send data from a JSON file containing the data to the PostgreSQl database so that it can be returned and sent through a revised server.py using Flask to a web-page I will call youtubecreatormonthlystats.html.

##### Let's start with the data which will be held in creator.json, covering all of the table elements, not just those we will leverage in the specific page.
##### Start with [] to enclose the data sets, then place each data set in {} followed by a comma, until you reach the last set, which should not be followed by a comma. Each key-value pair is placed on a lone, separated by a comma, excepting the last pair. The keys are enclosed in double quotes and separated by a semi-colon from the value. Values are enclosed in double-quotes if text or dates, but not enclosed if numbers.

#####creator.json
```sh
[
	{
		"channel_name":"WinningCheckers",
		"email_date":"2020-05-09",
		"creator_since":"2020-04-01",
		"number_subscribers":11,
		"month_end_at":"2020-04-30",
		"subscribers":11,
		"views":721,
		"minutes_watched":1448,
		"likes":19,
		"comments":6,
		"posts":6,
		"shares":21
	},
		{
		"channel_name":"WinningCheckers",
		"email_date":"2020-06-16",
		"creator_since":"2020-04-01",
		"number_subscribers":23,
		"month_end_at":"2020-05-31",
		"subscribers":5,
		"views":369,
		"minutes_watched":997,
		"likes":71,
		"comments":10,
		"posts":13,
		"shares":8
	},
		{
		"channel_name":"WinningCheckers",
		"email_date":"2020-07-13",
		"creator_since":"2020-04-01",
		"number_subscribers":29,
		"month_end_at":"2020-06-30",
		"subscribers":7,
		"views":459,
		"minutes_watched":1185,
		"likes":43,
		"comments":2,
		"posts":2,
		"shares":15
	},
	{
		"channel_name":"WinningCheckers",
		"email_date":"2020-08-26",
		"creator_since":"2020-04-01",
		"number_subscribers":39,
		"month_end_at":"2020-07-31",
		"subscribers":8,
		"views":537,
		"minutes_watched":1846,
		"likes":4,
		"comments":1,
		"posts":1,
		"shares":3
	},
	  {
		"channel_name":"WinningCheckers",
		"email_date":"2020-09-16",
		"creator_since":"2020-04-01",
		"number_subscribers":52,
		"month_end_at":"2020-08-31",
		"subscribers":16,
		"views":943,
		"minutes_watched":3103,
		"likes":20,
		"comments":4,
		"posts":5,
		"shares":12
	},
	{
		"channel_name":"WinningCheckers",
		"email_date":"2020-10-08",
		"creator_since":"2020-04-01",
		"number_subscribers":85,
		"month_end_at":"2020-09-30",
		"subscribers":40,
		"views":1234,
		"minutes_watched":4250,
		"likes":60,
		"comments":23,
		"posts":21,
		"shares":21
	}
]

```
##### Next I create the a Python file to seed the data. The seed_database.py file specifies the environment, json, datetime libraries and imports the crud.py and model.py files to explain how the data works and what to do with it. When run, seed_database.py will drop the existing database and reload the data from the creator.json file, accessing the data there (opening and reading it) and formatting it according to the specification's in model.py then sending it to crud.py to send the data to the PostgreSQL database. Note that the creator.json file is stored in a data folder I created.

##### seed_database.py

```sh
"""Script to seed database."""

import os

import json

from datetime import datetime

import crud

import model

import server


os.system('dropdb youtube_creator_monthly')

os.system('createdb youtube_creator_monthly')

model.connect_to_db(server.app)

model.db.create_all()


# Create creator table's initial data.

with open('data/creator.json') as f:

    creator_data = json.loads(f.read())

creator_in_db = []

for creator in creator_data:
    channel_name, email_date, creator_since, month_end_at, number_subscribers, subscribers, views, minutes_watched, likes, comments, posts, shares= (
                                   creator['channel_name'],
                                   creator['email_date'],
                                   creator['creator_since'],
                                   creator['month_end_at'],
                                   creator['number_subscribers'],
                                   creator['subscribers'],
                                   creator['views'],
                                   creator['minutes_watched'],
                                   creator['likes'],
                                   creator['comments'],
                                   creator['posts'],
                                   creator['shares'])

    db_creator = crud.create_creator(
                                 channel_name,
                                 email_date,
                                 creator_since,
                                 month_end_at,
                                 number_subscribers,
                                 subscribers,
                                 views,
                                 minutes_watched,
                                 likes,
                                 comments,
                                 posts,
                                 shares)

    creator_in_db.append(db_creator)
```
##### In crud.py, Python accesses the model and the database (as well as the date time library) and connects them through the function create_creator. creator (little c) is a variable that accesses the model's attributes. For each dataset in the json file a row is created through db.session.add(creator) in the database, then saved by db.session.commit(creator).

##### The additional function get-creators in crud.py gathers all the data in the database so that it can be sent through server.py to the html page using jinja.

##### crud.py
```sh
"""CRUD operations."""

from model import db, Creator, connect_to_db

import datetime


def create_creator(channel_name, email_date, creator_since, month_end_at, number_subscribers, subscribers, views, minutes_watched, likes, comments, posts, shares):
   

    creator = Creator(channel_name=channel_name,
                  email_date=email_date,
                  creator_since=creator_since,    
                  month_end_at=month_end_at,
                  number_subscribers=number_subscribers,
                  subscribers=subscribers,
                  views=views,
                  minutes_watched=minutes_watched,
                  likes=likes,
                  comments=comments,
                  posts=posts,
                  shares=shares)

    db.session.add(creator)

    db.session.commit()

    return creator

def get_creators():
    """Return all rows of creator monthly data."""

    return Creator.query.all()
 
if __name__ == '__main__':
    from server import app
    connect_to_db(app)

```
##### In server.py, flask is now asked to render_template so that the web-page will loaded and data sent from the database to the web-pages. SQLAlchemy enables python to query the database. Three lines import jinja to render the data dynamically from the database. Crud.py is imported to allow for the data to pass through (and later to send data back to the database through an input form on the web-page). An app route set at the index for now ('/')  and function list the data using variables and the SQLAlchemy queries to use to render the data. In render_template the html page to load and the data to pass to it are set. Encapsulating the queries with [q[0] for q in ] allows the data to be translated into a format that charts.js can understand by stripping the quotes around each piece of data.

##### server.py
```sh
"""Server for youtube_monthly_creator app."""

# increased flask

from flask import Flask, render_template

from flask_sqlalchemy import SQLAlchemy

db = SQLAlchemy()

# created import allowing connection to database

from model import connect_to_db, Creator, db

app = Flask(__name__)

# imported Jinja secret key settings
from jinja2 import StrictUndefined

app.secret_key = "dev"

app.jinja_env.undefined = StrictUndefined

import crud

@app.route('/')

def all_youtubecreatormonthlystats():

    stats=crud.get_creators()

    # channel_name=Creator.query(Creator.channel_name).first()
    
    month_end_at=[q[0] for q in db.session.query(Creator.month_end_at).all()]
    
    number_subscribers=[q[0] for q in db.session.query(Creator.number_subscribers).all()]
    
    subscribers=[q[0] for q in db.session.query(Creator.subscribers).all()]
    
    views=[q[0] for q in db.session.query(Creator.views).all()]
    
    minutes_watched=[q[0] for q in db.session.query(Creator.minutes_watched).all()]
    
    likes=[q[0] for q in db.session.query(Creator.likes).all()]
    
    comments=[q[0] for q in db.session.query(Creator.comments).all()]
    
    posts=[q[0] for q in db.session.query(Creator.posts).all()]
    
    shares=[q[0] for q in db.session.query(Creator.shares).all()]

    return render_template('youtubecreatormonthlystats.html', stats=stats, month_end_at=month_end_at, number_subscribers=number_subscribers, subscribers=subscribers, views=views, minutes_watched=minutes_watched, likes=likes, comments=comments, posts=posts, shares=shares)

if __name__ == '__main__':

# added connection to database

    connect_to_db(app)

# during development

    app.run(host='0.0.0.0', debug=True)

# in production

    #app.run()
```

##### The SQLALchemy queries are checked against the database in the Terminal by loading model.py interactively and once working, the html page is readied.

##### I can now write all of the SQLAlchemy queries before translating them for the server.py file to be sent as a list to the HTML web page. Note: I won't be reporting on channel name or e-mail date and I will be using month_end_date as the first axis across all 8 graphs.

##### Test the following using ipython -i model.py:

```sh
In [7] db.session.query(Creator.month_end_at,Creator.likes).all() 
```
##### You should get:
```sh
Out [7] [(datetime.date(2019, 12, 31), 3)]
```

```sh
In [8] db.session.query(Creator.month_end_at).all() 
```

```sh
In [9] db.session.query(Creator.number_subscribers).all()
In [10] db.session.query(Creator.subscribers).all() 
In [11] db.session.query(Creator.views).all() 
In [12] db.session.query(Creator.minutes_watched).all() 
In [13] db.session.query(Creator.likes).all() 
In [14] db.session.query(Creator.comments).all()
In [15] db.session.query(Creator.posts).all()
In [16] db.session.query(Creator.shares).all()
```

##### In the html page we render charts. The html page is stored in a templates folder. The charts.js scripting library is imported using Cloudflare's content delivery network (cdn). The charts each have a canvas drawn to display the data and are divided in tables contains two charts each to prevent them from displaying in one long line beyond the screen size. Below them a script uses charts.js to draw the bar charts. Labels are hard coded at the moment but the data is passed using the variable name in curly braces such as {{ likes }} so that it renders dynamically. Each chart variable must be unique(barData versus barData2), as must the chart variable(likes versus comments based on the variable named in the tables drawing the canvases above). Start by defining the barChart variable, then getting the data then drawing the chart.

##### youtubecreatormonthlystats.html
```sh
<!DOCTYPE html>
<html>
<head>
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Reporting Dashboard</title>

  <!-- Load Bootstrap 4 -->
  <!-- CSS only -->
<link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.5.2/css/bootstrap.min.css" integrity="sha384-JcKb8q3iqJ61gNV9KGb8thSsNjpSL0n8PARn9HuZOnIxN0hoP+VmmDGMN5t9UJ0Z" crossorigin="anonymous">
  <!-- Load Chart JS -->
  <script src='https://cdnjs.cloudflare.com/ajax/libs/Chart.js/1.0.2/Chart.min.js'></script>
  <!-- Load Font Awesome -->
  <script src="https://use.fontawesome.com/releases/v5.14.0/js/all.js" data-auto-replace-svg></script>

  <!-- Load our stylesheet -->

  <style></style>

  <!-- CSS only -->

  <link rel="stylesheet" type="text/css" HREF="../css/styles.css">

</head>

<body>

<!-- Code. -->


  <div><h1>Let's Analyze!</h1></div>
  
  <table>

    <thead>

    <tr><b>

      <th> </th>

    </tr></b>

    </thead>

      <td>Total Subscribers</td><td><canvas id="inprogress" width="400" height="150"></canvas></td>

      <td>Subscriber Growth</td><td><canvas id="returned" width="400" height="150"></canvas></td>

     </td>


  </table>

  <table>

    <thead>

    <tr><b>

      <th> </th>

    </tr></b>

    </thead>

      <td>Views</td><td><canvas id="views" width="400" height="250"></canvas></td>

      <td>Minutes Watched</td><td><canvas id="minuteswatched" width="400" height="150"></canvas>

 </table>

     </table>

  <table>

    <thead>

    <tr><b>

      <th> </th>

    </tr></b>

    </thead>

      <td>Likes</td><td><canvas id="likes" width="400" height="150"></canvas></td>

      <td>Comments</td><td><canvas id="comments" width="400" height="150"></canvas></td>

 </table>

 <table>

    <thead>

    <tr><b>

      <th> </th>

    </tr></b>

    </thead>



      <td>Posts</td><td><canvas id="posts" width="400" height="150"></canvas></td>

      <td>Shares</td><td><canvas id="shares" width="400" height="150"></canvas></td>

  </table>

  <script>
 
        // bar chart data

            var barData = {
                labels : [ "April","May","June","July","August","September" ],
                datasets : [
                    {
                        fillColor : "#48A497",
                        strokeColor : "#48A4D1",
                        data : {{ number_subscribers }}
                    }
                ]
            }

            // get bar chart canvas

            var inprogress = document.getElementById("inprogress").getContext("2d");

            // draw bar chart

            new Chart(inprogress).Bar(barData);

            // bar chart data

            var barData2 = {
                labels : [ "April","May","June","July","August","September" ],
                datasets : [
                    {
                        fillColor : "#48A497",
                        strokeColor : "#48A4D1",
                        data : {{ subscribers }}
                    }
                ]
            }
            // get bar chart canvas
            
            var returned = document.getElementById("returned").getContext("2d");
            
            // draw bar chart
           
            new Chart(returned).Bar(barData2);

                        // bar chart data
 
            var barData3 = {
                labels : [ "April","May","June","July","August","September" ],
                datasets : [
                    {
                        fillColor : "#48A497",
                        strokeColor : "#48A4D1",
                        data : {{ views }}
                    }
                ]
            }
            // get bar chart canvas
            
            var views = document.getElementById("views").getContext("2d");
            
            // draw bar chart
           
            new Chart(views).Bar(barData3);
                        // bar chart data

            var barData4 = {
                labels : [ "April","May","June","July","August","September" ],
                datasets : [
                    {
                        fillColor : "#48A497",
                        strokeColor : "#48A4D1",
                        data : {{ minutes_watched }}
                    }
                ]
            }
            // get bar chart canvas
            
            var minuteswatched = document.getElementById("minuteswatched").getContext("2d");
            
            // draw bar chart
           
            new Chart(minuteswatched).Bar(barData4);


           
            var barData5 = {
                labels : [ "April","May","June","July","August","September" ],
                datasets : [
                    {
                        fillColor : "#48A497",
                        strokeColor : "#48A4D1",
                        data : {{ likes }}
                    }
                ]
            }
            // get bar chart canvas
            
            var likes = document.getElementById("likes").getContext("2d");
            
            // draw bar chart
           
            new Chart(likes).Bar(barData5);


            var barData6 = {
                labels : [ "April","May","June","July","August","September"  ],
                datasets : [
                    {
                        fillColor : "#48A497",
                        strokeColor : "#48A4D1",
                        data : {{ comments }}
                    }
                ]
            }
            // get bar chart canvas
            
            var comments = document.getElementById("comments").getContext("2d");
            
            // draw bar chart
           
            new Chart(comments).Bar(barData6);


            var barData7 = {
                labels : [ "April","May","June","July","August","September"  ],
                datasets : [
                    {
                        fillColor : "#48A497",
                        strokeColor : "#48A4D1",
                        data : {{ posts }}
                    }
                ]
            }
            // get bar chart canvas
            
            var posts = document.getElementById("posts").getContext("2d");
            
            // draw bar chart
           
            new Chart(posts).Bar(barData7);


            var barData8 = {
                labels : [ "April","May","June","July","August","September"  ],
                datasets : [
                    {
                        fillColor : "#48A497",
                        strokeColor : "#48A4D1",
                        data : {{ minutes_watched }}
                    }
                ]
            }
            // get bar chart canvas
            
            var shares = document.getElementById("shares").getContext("2d");
            
            // draw bar chart
           
            new Chart(shares).Bar(barData8);


       </script>


<!-- JS-based components. -->

<script src="https://code.jquery.com/jquery-3.2.1.slim.min.js" integrity="sha384-KJ3o2DKtIkvYIK3UENzmM7KCkRr/rE9/Qpg6aAZGJwFDMVNA/GpGFF93hXpG5KkN" crossorigin="anonymous"></script>

<script src="https://cdnjs.cloudflare.com/ajax/libs/popper.js/1.12.9/umd/popper.min.js" integrity="sha384-ApNbgh9B+Y1QKtv3Rn7W3mgPxhU9K/ScQsAP7hUibX39j7fakFPskvXusvfa0b4Q" crossorigin="anonymous"></script>

<script src="https://maxcdn.bootstrapcdn.com/bootstrap/4.0.0/js/bootstrap.min.js" integrity="sha384-JZR6Spejh4U02d8jOt6vLEHfe/JQGiRRSQQxSfFWpi1MquVdAyjUar5+76PVCmYl" crossorigin="anonymous"></script>

</body>

</html>
```

##### To view the reporting, load your server (python3 server.py) then type 0.0.0.0:5000 into your browser.You can now see the data dynamically as graphs and update the json file then re-seed the database and reload the server and the web-page to see new data in your charts.

##### In the near future I will document the process of returning totals and max values as shown below as well as converting the minutes watched to hours, adding the ability to send data from the web-page to the database, as well as a user log-in and deploying to the web.

```sh
 select max(number_subscribers) as Total_Subscribers, sum(subscribers) as Subscriber_Growth, sum(views) as Views, sum(minutes_watched) as Minutes_Watched, sum(minutes_watched/60) as Hours_Watched, sum(likes) as Likes, sum(comments) as Comments, sum(shares) as Shares, sum(posts) as Posts from youtube_creator_monthly;
 total_subscribers | subscriber_growth | views | minutes_watched | hours_watched | likes | comments | shares | posts 
-------------------+-------------------+-------+-----------------+---------------+-------+----------+--------+-------
                85 |                87 |  4263 |           12829 |           210 |   217 |       46 |     80 |    48
(1 row)

```


