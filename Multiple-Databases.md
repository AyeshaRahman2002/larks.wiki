# Tutorial Sources

## Video Tutorial

https://www.youtube.com/watch?v=FlGnvOc8mBE&ab_channel=ProgrammerGirl

## Flask sqlalchemy binds

https://flask-sqlalchemy.palletsprojects.com/en/2.x/binds/#:\~:text=What%20are%20binds%3F,key%20(the%20bind%20key)[.](https://flask-sqlalchemy.palletsprojects.com/en/2.x/binds/#:\~:text=What%20are%20binds%3F,key%20(the%20bind%20key).)

## Defining Additional .db Files

**config.py**

![pycharm64_oKidRsgm6s](uploads/ecdec01555e556e0a9c4ea2267037b15/pycharm64_oKidRsgm6s.png)

Additional **.db files** can be defined in the **config.py** file. \
Each "bind" is a new .db file for flask sqlalchemy to create upon running db_create.py.\
If you want to add more **.db** files, simple define another **bind key** in the **SQLALCHEMY_BINDS dictionary**.

In the above example, **app.db** is the default bind (same as defining no bind) and **test.db** is given the **bind_key** called "test".

## Placing Tables Into the .db Files

**models.py**

![pycharm64_noMitsome2](uploads/5ee1375c624677b554a19aca23de1eb4/pycharm64_noMitsome2.png)

![pycharm64_BwAQVs04rD](uploads/2bc01d305e2403e8a96675262f9f9557/pycharm64_BwAQVs04rD.png)

In the **models.py** file we've defined two tables, one called **User_Login** and one called **User_Login_Test**. They're actually both identical, with id, email, and password as their fields. We've also defined which **.db files they are bound to:**

* User_Login is bound to app.db
  * app.db is the default database, so not specifying a bind key (or bind key = None) binds the table to it
* User_Login_Test is bound to test.db
  * test.db has a bind key of "test", so bind key = test binds it to test.db

We're binding the tables by **specifying a \__bind_key_\_**. This **bind key** is **what we've named the .db files in the** **config.py** **file**.

#### Things to take note of for adding tables to databases

* Each table can **only be bound to one database**
  * This means even if you want duplicate tables that have the same functions, you'll need to **name them different things** and **bind them to specific databases**
* Specifying no binds **will bind the table to the default database**
  * In our case it's **app.db**

## Performing SQL Operations On a Specified Table

**views.py**

![pycharm64_M7Rspkgd5b](uploads/801178dc77f75a3de3a0b757f72ca9c7/pycharm64_M7Rspkgd5b.png)

When specifying a table to use, you can **choose which table is being used by simply naming the specific table in the** **models.py** **file**.

In the example above, we have a boolean called **testing** in the views.py file. This boolean is **default False**, and can be changed to True or False to denote whether we are **testing the databases**. 

* In the case when **testing is False**, the program is instructed to **use User_Login (in app.db) when creating a new user**. 
* In the case when **testing is True**, the program would **use User_Login_Test (in test.db) instead**.

## Adding Your Own Databases

The steps are as follows:

1. Add a new **.db route** and its **bind key** in the **config.py** **file**
2. Add new tables (**that don't share their names with any existing tables**) in the **models.py** **file**
   * Make sure that the tables you add **have the correct bind key you specified in step 1**
3. Code your SQL queries and operations as per usual, **just make sure to use the correct table name from the** **models.py** **file**
4. Run the python file **db_create.py** to create the new .db file and add the tables from models.py
   * Just runs db.create_all()

The above steps should have created the new .db file, filled it with the correct tables from models.py, and your operations should be interacting with that specified tables from that specific database.