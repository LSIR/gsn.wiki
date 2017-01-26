# WARNING: this page is completely out-dated and should not be used anymore for installing GSN. Please refer to the readme file in the repository for further indications.


***


# Step-by-step installation of GSN on a Linux host (Ubuntu 12.04 LTS)

!!! Needs to be updated !!!

The following steps illustrate how to install GSN on a Linux host with a MySQL database.
This installation requires, in addition to Sun's JDK 1.6, the following Linux packages :

 * Apache ant
 * MySQL server
 * Subversion

## 1. Install Sun's JDK 1.6
(adapted from [here](http://www.jusuchyne.com/codingforme/2012/05/installing-oracle-java-jdk-6-or-7-on-ubuntu-12-04/))

GSN requires Sun's JDK 1.6. It won't work with OpenJDK, which ships with Ubuntu. It won't work neither with Sun's JDK 1.7 as some modules in GSN are not compatible with this new version.

**1.1.** Download the binary file from [here](http://www.oracle.com/technetwork/java/javase/downloads/index.html). If you have a 32-bit Ubuntu, take this file ``jdk-6u37-linux-i586.bin``. On a 64-bit Ubuntu, you should use this one ``jdk-6u37-linux-x64.bin``.

**1.2.** Make the file executable and run it in order to extract its content to the current folder:

```sh 
chmod +x jdk-6u37-linux-i586.bin
./jdk-6u37-linux-i586.bin
```

**1.3.** Move extracted folder to this location:

```sh 
sudo mv jdk1.6.0_37 /usr/lib/jvm/
```

**1.4.** Install the new Java source in system: 

```sh
sudo update-alternatives --install /usr/bin/javac javac /usr/lib/jvm/jdk1.6.0_37/bin/javac 1
sudo update-alternatives --install /usr/bin/java java /usr/lib/jvm/jdk1.6.0_37/bin/java 1
sudo update-alternatives --install /usr/bin/javaws javaws /usr/lib/jvm/jdk1.6.0_37/bin/javaws 1
```

**1.5.** Choose default Java:

```sh	
sudo update-alternatives --config javac
sudo update-alternatives --config java
sudo update-alternatives --config javaws
```

**1.6.** Check the Java version:
```sh	
java -version
```

You should get something like:

```sh
java version "1.6.0_37"
Java(TM) SE Runtime Environment (build 1.6.0_37-b06)
Java HotSpot(TM) Client VM (build 20.12-b01, mixed mode, sharing)
```

**1.7.** Verify the symlinks all point to the new Java location:

```sh	
ls -la /etc/alternatives/java*
```

You should get something like:

```sh
lrwxrwxrwx 1 root root 33 Dec  7 14:40 /etc/alternatives/java -> /usr/lib/jvm/jdk1.6.0_37/bin/java
lrwxrwxrwx 1 root root 34 Dec  7 14:39 /etc/alternatives/javac -> /usr/lib/jvm/jdk1.6.0_37/bin/javac
lrwxrwxrwx 1 root root 35 Dec  7 14:41 /etc/alternatives/javaws -> /usr/lib/jvm/jdk1.6.0_37/bin/javaws
```

## 2. Install subversion

Subversion is needed if you want to download GSN from the SVN repository.

```sh
sudo apt-get install subversion
```

## 3. Install and configure MySQL
(adapted from [here](https://help.ubuntu.com/12.04/serverguide/mysql.html) and [there](http://www.debuntu.org/how-to-create-a-mysql-database-and-set-privileges-to-a-user/))

MySQL server is installed by default in Ubuntu 12.04 LTS. If you need to install it manually, run the following command from a terminal prompt:

```sh
sudo apt-get install mysql-server
```

During the installation process you will be prompted to enter a password for the MySQL root user.

Once the installation is complete, the MySQL server should be started automatically. You can run the following command from a terminal prompt to check whether the MySQL server is running:

```sh
sudo netstat -tap | grep mysql
```

When you run this command, you should see the following line or something similar:

```sh
tcp        0      0 localhost:mysql         *:*                LISTEN      2556/mysqld
```

If the server is not running correctly, you can type the following command to start it:

```sh
sudo service mysql restart
```

Then, you need to create a database for GSN. for this you need to login as root on your MySQL server.
If MySQL was installed by default, you won't need a password:

```sh
mysql -u root
```

If a password is required, use the extra switch -p:

```sh
mysql -u root -p
Enter password:*******
```

Now that you are logged in, you can create a database called 'gsn' (you can choose any other name):

```sh
mysql> create database gsn;
Query OK, 1 row affected (0.00 sec)
```

We allow user 'gsn' to connect to the server from localhost using the password 'gsnpassword':

```sh
mysql> grant usage on *.* to gsn@localhost identified by ‘gsnpassword’;
Query OK, 0 rows affected (0.00 sec)
```

And finally we grant all privileges on the 'gsn' database to this user:

```sh
mysql> grant all privileges on gsn.* to gsn@localhost ;
Query OK, 0 rows affected (0.00 sec)
```

## 4. Install the ant tool

Apache [Ant](http://ant.apache.org/) is a Java library and command-line tool whose mission is to drive processes described in build files as targets and extension points dependent upon each other.

```sh
sudo apt-get install ant
```

## 5. Download GSN from repository

The following command will install the lastest release of GSN to the 'gsn' folder:

```sh
svn co http://gsn.svn.sourceforge.net/svnroot/gsn/trunk gsn
```

## 6. Configure GSN

By default, GSN uses the [H2](http://www.h2database.com/html/main.html) database engine to store sensor data. In order to use MySQL, you need to change the parameters in the file **conf/gsn.xml**.

The H2 database is identified by this line:

```xml
<storage user="sa" password="" driver="org.h2.Driver" url="jdbc:h2:file:MyFile"/>
```

You have to comment the previous line and uncomment the one with MySQL, like this:

```xml
<!-- <storage user="sa" password="" driver="org.h2.Driver" url="jdbc:h2:file:MyFile"/> -->
<storage user="root" password="" driver="com.mysql.jdbc.Driver" url="jdbc:mysql://localhost/gsn" />
```

In the line describing the MySQL connection, replace the user and password with the ones you created:

```xml
<!-- <storage user="sa" password="" driver="org.h2.Driver" url="jdbc:h2:file:MyFile"/> -->
<storage user="gsn" password="gsnpassword" driver="com.mysql.jdbc.Driver" url="jdbc:mysql://localhost/gsn" />
```

## 7. Compiling and running GSN

GSN can be controlled through the **ant** tool through tasks defined in the file 'build.xml'. The main ant tasks available are :

 * **build** Compiles the GSN source code.
 * **gsn** Starts the GSN server.
 * **restart** Stops any running GSN server and starts it again.
 * **stop** Stops the currently runing GSN server.
 * **jar** Creates a jar le from the source.
 * **clean** Removes the current built files and forces a rebuild.
 * **cleandb** Removes the redundant tables which are create for holding GSN’s internal states.
 * **eval-queries** Evaluate the GSN throughput by generating random /multidata queries. 

To run any of the aforementioned ant tasks simply write:

```sh
ant [task name]
```

For example, to start gsn, run the following:

```sh
ant gsn
```

In order to stop gsn, run the following command:

```sh
ant stop
```


## 8. Deploy your first virtual sensors

In order to deploy your first virtual sensor, you need to put a virtual sensor description file (in XML) in the 'virtual-sensors' folder.
GSN comes with sample virtual sensor description files in the samples folder (virtual-sensors/samples).

For example, you can deploy the 'memoryData' virtual sensor, which calulates the available memory by copying its description file to the appropriate folder. In GSN's main folder, run the following:

```sh
cp virtual-sensors/samples/memoryDataVS.xml virtual-sensors
```

GSN will detect the newly added virtual sensor, load it and deploy it.

