Welcome to the youtube_creator_monthly wiki!

##### In this wiki I am going to document the process of creating a visualization tool for YouTube's Creator Monthly, a report that YouTube e-mails to creators with channels that have activity.

##### YouTube Creator Monthly offers insights into the channel's performance. Most serious channel creators want their channel to grow in numbers and the statistics in the e-mail help measure that performance. Because the information comes out on a monthly basis (although the e-mail date is not consistent) it can help show how a channel is doing.

##### One limitation is that the report is very large, and only reports on one month at a time. To visualize tools, a PostgreSQL database paired later to a Python/Flask/SQLAlchemy/HTML/CSS/Charts.js interface can help visualize progress better so that goals can be set and trends evaluated to identify good or bad interactions that can be corrected.

##### I am going to start with setting up the PostgreSQL database in a MacOS running High Sierra or above running Vagrant as the Virtual Machine, assuming that you already know how to launch Vagrant and have PostgreSQL installed.

##### Keep in mind, that this is only one of a number of datasets that YouTube provides that might be used to improve a channel's understanding of its fan-base. Given the smaller amount of datapoints at a high-level it is easier to use for demonstration at the beginning.

##### First, from your Vagrant prompt (indicated by $ hereafter) type psql to launch PostgreSQL.

```sh
$ psql
```

##### You will now see the prompt vagrant=# (indicated by # hereafter)

##### From here create the table youtube_creator_monthly with the following attributes:

```sh
CREATE TABLE youtube_creator_monthly (
creator_monthly_id SERIAL PRIMARY KEY,
channel_name VARCHAR(300) NOT NULL,
email_date DATE NOT NULL,creator_since DATE NOT NULL,number_subscribers INT NOT NULL, month_end_at DATE NOT NULL,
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



