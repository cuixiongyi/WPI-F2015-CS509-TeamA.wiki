1. Install Mysql server and Mysql workbench

2. Start Mysql server in your computer

    Ubuntu 

        sudo /etc/init.d/mysql start
        # setup mySQL password
        mysql -u root password 'password'

3. Change your password so that Mysql can work

    Edit connection Local instance 3306

3. Open Mysql workbench and create a new schema "RouteFinder". 

   Using "create schema RouteFinder"

4. Copy finder.sql to your Query in the workbench, and add 'use RouteFinder' to the first line.
5. Change password in file com.wpi.cs509.teamA.dao.impl JdbcConnect.java to your own password
6. You can run ui.UserScreen now! 

But you have to add a map first before you can add a node. 