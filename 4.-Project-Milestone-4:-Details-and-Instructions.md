Instructions for Milestone-4 execution:

PostgreSQL is needed to setup the database. The scripts are provided in db scripts folder. We need to install tomcat and run server on localhost. localhost:8080/Airavata_Remote_Job_Runner/login.htm

--------------------------------------------------------------------------------------------------------------

Installing and Setup the Databse:

    Open terminal

    sudo apt-get install postgresql-client

    sudo apt-get install postgresql postgresql-contrib

    sudo apt-get install pgadmin3

for more instructions go to: https://help.ubuntu.com/community/PostgreSQL or http://www.postgresql.org/download/macosx/ for mac

After database is setup:

1. Check if user 'postgres' exits - 

       sudo -u postgres psql postgres -c "select * from pg_user where usename = 'postgres';"

2. If user postgres does not exist then create it - 

       createuser postgres;

3. Run the script present at - https://github.com/airavata-courses/TeamAlpha/blob/Milestone-3/Airavata_Remote_Job_Runner/db/airavata_ddl_20160321.sql

Runt the script using following coommand - 

    sudo -u postgres psql postgres -a -f [PATH_OF_SQL_FILE]

4. Then run the script present at - https://github.com/airavata-courses/TeamAlpha/blob/Milestone-3/Airavata_Remote_Job_Runner/db/airavata_dml_20160321.sql

Runt the script using following coommand - 

    sudo -u postgres psql postgres -a -f [PATH_OF_SQL_FILE]


Now you will have to provide your username and password for database server in applicationContext.xml:

Go to
   
    Airavata_Remote_Job_Runner/WebContent/WEB-INF/spring/application_servlets/applicationContext.xml

    Search for '<bean id="dataSource" class="org.springframework.jdbc.datasource.DriverManagerDataSource">'

    Replace the existing username and password with your username and password.(Note: Kindly use 'postgres' user)


------------------------------------------------------------------------------------------------------------

User Inputs : Below are the fields expected from users.

This fields are present in the file present at : https://github.com/airavata-courses/TeamAlpha/blob/Milestone-4/Airavata_Remote_Job_Runner/src/main/resources/user_input.properties

Property File: 

    private.key.path=path to the private key for which ssh is configured

    private.key.passphrase=pass phrase for the key if set 

    user.name=username 

    user.job.file.path=path to the directory where job file is kept 

    user.job.file.name=job file name 

    user.job.remotefile.path=path to the directory on the server 

    retry.time.interval=time interval for successive request to monitor job status(milliseconds) 

    default.retry.attempts=default number of attempts (changes as per the required time provided by the server)
----------------------------------------------------------------------------------------------------------
User Registration and Login:

1. From the login page click on sign up

2. Enter user name and password

3. Use this user to login to Airavata

4. Click Create a Job to Submit job to Clusters

5. If you are submitting GROMACS job, you should upload (.trp) file in first upload field and (.gro) file in second upload field(This would be handled in future to take files in any order)

----------------------------------------------------------------------------------------------------------

How to run:

    1. Replace path of private key in user_input.properties file present in 'resources' folder

    2. Run the server from eclipse

    3. Open browser and visit "http://localhost:8080/Airavata_Remote_Job_Runner/login.htm"

    4. Click 'Add Job'

    5. Select Job Type, Host Type, and if you chose GROMACS job, you should upload (.trp) file in first upload field and (.gro) file in second upload field

    6. Click Submit Job

    7. Cancel button would appear in action column unless job is completed

Refresh the page to check the most recent status if the jobs. [In future we would push the status updates to the client]

Deploy using a War file:

Install tomcat 7 server

    1. Generate WAR file using Maven Build option in Eclipse 

    2. WAR would be generated in target folder of your projects working directory

    3. Move this war file to %TOMCAT_ROOT%/webapps/

    4. Start the server

-----------------------------------------------------------------------------------------------------------
Implementation Details:

Password is hashed and stored in database. We have implemented spring security for user management and for secure communication we used SSL.

To make use of SSL(This is optional) server.xml file of the tomcat server need to be updated. We need to add following connector to the file.\n 

    <Connector SSLEnabled="true" clientAuth="false" keystoreFile="path to keystore file" keystorePass="airavata"  maxThreads="150" port="8443" protocol="org.apache.coyote.http11.Http11NioProtocol" scheme="https" secure="true"  sslProtocol="TLS"/>

Creating keystore: 

    (Windows)"%JAVA_HOME%\bin\keytool" -genkey -alias tomcat -keyalg RSA -keystore \path\to\my\keystore 
    
    (Linux) $JAVA_HOME/bin/keytool -genkey -alias tomcat -keyalg RSA -keystore /path/to/my/keystore 

    /path/to/my/keystore should be same as the one given in server.xml file.

Once logged in, the user can see all the submitted jobs list and their status. To submit a new job, user has to click on Create Job and supply the input fields and upload job file in case of PBS job The newly submitted job would be added to the data table and once it is complete, the output files (either error or output file) will be available for download. Output file is downloaded if the job executes successfully and error file would be downloaded in case the job did not execute properly.

If the user does not perform any activity after log in for over 20 mins, the session ends and the account is logged out.

Only single user session is allowed, if the user tries to log in from another system while one session is active, he would be logged out from the previous session

---------------------------------------------------------------------------------------------------------------

