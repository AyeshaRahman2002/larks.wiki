# Setting Up SQLAlchemy for Our Flask App

Based off of this guide from the web application development module:

https://soc-dm.leeds.ac.uk/module/59/view

### Commands for Creating the Database

#### Creating the migration folder

To initialise the database once all the models have been defined, run this code **at the top level of the repository**:

`flask db init`.

If you get a `Cannot import name 'safe_str_cmp' from 'werkzeug.security'` error. This is because safe_str_cmp has been removed from werkzeug.

To fix, activate your virtual environment, then:

`pip3 install werkzeug==2.0.3`

then:

`pip3 install jinja2==3.0.3`

then: add this to your requirements.txt file:

`werkzeug==2.0.3`\
`jinja2==3.0.3`

If your error still persists, follow the instructions in this tutorial. I followed it and it fixed the error. https://bobbyhadz.com/blog/python-importerror-cannot-import-name-safe-str-cmp-from-werkzeug-security

#### Initial Migration to app.db

Run this to do the initial migration:

`flask db migrate -m "initial migration"`

#### Applying our models to app.db

Run this to finish the database set up process:

`flask db upgrade`

## Maintaining the database

The main way we'll change and update our database model is with **migrations** and **upgrading**.

As far as I understand it, **migrations are new versions of the database that read the schema from the** **models.py** **file. New migrations (versions) need to be explicitly created with:**

`flask db migrate -m "some message about this version of the database"`

To make the **current DB reflect our changes** you run the upgrade code:

`flask db upgrade`

It's kinda like performing a git commit and git push for the database.

To check the version history of our database run this command:

`flask db history`

You'll see something like this:

![cmd_SMAAOv3Sp5](uploads/6e84d9786b072c1560d855df9b1f5f80/cmd_SMAAOv3Sp5.png)

#### Adding our admin user

There is a script called create_admin_login.py in the top level directory. It's a simple python script that adds a user to the User_Login table with these details:

* username = admin
* passsword = admin