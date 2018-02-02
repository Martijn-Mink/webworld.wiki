* Rendering MediaWiki code automatically creates a table of contents. See [] for syntax.
* MySQL stores its databases in <code>/var/lib/mysql*</code>, but this location does not need to be accessed directly.
* MySQL has a command line interface <code>mysql</code> from which one can issue commands.
* We can use <code>MySQLdb</code> to issue SQL commands from Python. Example code is 
<syntaxhighlight lang="python">
#!/usr/bin/python
import MySQLdb

db = MySQLdb.connect(host="localhost",    # your host, usually localhost
                     user="root",         # your username
                     passwd="",
                     db="events")        # name of the data base

# you must create a Cursor object. It will let
#  you execute all the queries you need
cur = db.cursor()

# Use all the SQL you like
cur.execute("SELECT * FROM potluck")  # potluck is a table in database 'events'

# print all the first cell of all the rows
for row in cur.fetchall():
    print row[0]

db.close()
</syntaxhighlight>

= Links =
* [https://www.mediawiki.org/wiki/Help:Formatting MediaWiki formatting]
* [https://www.mediawiki.org/wiki/Help:Formatting MediaWiki formatting]
