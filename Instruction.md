# Requirements:
1. Sql Server 2014 
2. Sql Server 2014 Management Studio 2014
3. .NET Framework 4.5.2

# Before the start working
# First Step
In the folder of the project, open the folder Todo, here open file Web.config by text editor(Windows Notepad, Notepad++) and change eighth line. In this line `<add name="Todo" connectionString="Server=PETRO-LAPTOP\SQLEXPRESS;Database=Todo;Trusted_Connection=True"/>` you should change `PETRO-LAPTOP\SQLEXPRESS` into your server name if it has windows authentication, or you have also change `Trusted_Connection=True` into `User=sa;Password=123456;` where `sa` your user name, `123456` your user password if you have sql server authentication.

# Second Step
Execute sql scripts by Sql Server Management Studio. In the folder of the project, open the folder `Todo.Database`, here execute script called `create.sql` to create database tabels. After execute script called `procs.sql` to create stored procedures. After that execute script called `insert.sql` if you want fill database with test data. Do not execute script `drop.sql` because it delete all database objects it is only for developer.
