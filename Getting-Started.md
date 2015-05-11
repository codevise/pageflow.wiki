This document describes the (arguably) easiest steps to start Pageflow on a development machine.

**Disclaimer**: The setup described here is in no way fit to be used in production.

Pageflow is a "Rails Engine" which means it is designed to be a part of a bigger Ruby on Rails application.

A Rails App with Pageflow requires a couple of additional applications and services:
  * A Database to store the presentations and user-accounts ([MySQL](http://www.mysql.com/)). 
  * Storage that will hold the Images, Videos and Audios used in the presentations ([Amazon S3](http://aws.amazon.com/s3/)). 
  * A Service to convert the Video and Audio-File in multiple formats for different devices and browsers ([Zencoder](http://zencoder.com)). 
  * A messaging system that allows these components to communicate ([Redis](http://redis.io/) + [Resque](http://resquework.org/)).

Please, note that using Zencoder and AWS will result in fees. Right now there are no alternatives to using S3 and Zencoder with Pageflow without strongly reducing the feature-set.



## Get the Requirements

Get accounts for 

* [Amazon AWS](http://aws.amazon.com/)
* [Zencoder](http://zencoder.com)

Install the following components:

* [Ruby](https://www.ruby-lang.org/) 1.9.3 or higher
* [Rails](http://rubyonrails.org/) 4.0 or 4.1
* [MySQL](http://www.mysql.com/) ([MySQL Installation Guide](http://dev.mysql.com/usingmysql/get_started.html))
* [Redis](http://redis.io) ([Redis Quickstart Guide](http://redis.io/topics/quickstart))
* [ImageMagick](http://www.imagemagick.org/)

## Install Pageflow

### Start a New Rails App

Now create a new rails application that will contain Pageflow. The name `pretty_reports` can be substituted by another name. (Just don`t use "Pageflow" -> [[Troubleshooting#do-not-call-your-generated-application-pageflow]]).
Pageflow will be the only component in this example-application.

```
# rails _4.1.10_ new pretty_reports --database=mysql
# cd pretty_reports
```
Setup Pageflow as described in the [readme](https://github.com/codevise/pageflow#installation).

## Configure Pageflow
  
* Setup up a database user for Pageflow:
Create a user using a database tool or by using mysql from the command-line. Here we're calling the database _pretty_reports_development_ and the user _myuser_:

    ```
    # mysql
    ```

    ```
    mysql> create database pretty_reports_development;
    mysql> grant all privileges on pretty_reports_development.*
      to 'myuser'@'localhost' identified by 'myPassword11';
    mysql> FLUSH PRIVILEGES;
    mysql> EXIT;
    ```

* Configure the database in `config/database.yml`
The part marked with _development_ should look like this:

    ```
    development:
      adapter: mysql2
      database: pretty_reports_development
      username: myuser
      password: myPassword11
      host: localhost
    ```

* Configure the Storage (S3) and Encoding (Zencoder) Services as described in [[Setting up external services]]

## Start Pageflow

Now, Pageflow should be ready to run on you development machine.

### Make sure Redis is running

  See the output of:
```
# ps aux | grep redis
```

  If necessary start a Redis server:
  ```
# redis-server
  ```
 This will start the redis-server on **localhost** port **6379**.
 This should be configured accordingly in `config/initializers/resque.rb`

### Start Resque

```
# rake resque:scheduler
```

Start a single resque worker to handle all background tasks:
```
# QUEUE=* rake resque:work
```

### Start Rails

Start a Webserver running rails.

```
# rails s
```

Go to [[http://localhost:3000/admin/login]] and sign-in using the username `admin@example.com` and the password `!Pass123`.