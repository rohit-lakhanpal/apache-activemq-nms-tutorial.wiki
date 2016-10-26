# Before you begin
Before you begin, it is expected that you have:
* Read the basic information listed at:
  * [Wiki Home Page](https://github.com/rohit-lakhanpal/apache-activemq-nms-tutorial/wiki)
  * [Wiki Basic Concepts Page](https://github.com/rohit-lakhanpal/apache-activemq-nms-tutorial/wiki/Basic-Concepts)
  * [Understand what we're trying to develop](https://github.com/rohit-lakhanpal/apache-activemq-nms-tutorial/wiki/What-we're-trying-to-develop)
* You will also need to download ActiveMq locally & have it running:
    1. You will need to navigate to the appropriate folder within the "bin" directory & run the activemq batch/script. In my case, its "apache-activemq-5.14.1-bin\apache-activemq-5.14.1\bin\win64\activemq.bat"
    2. On startup, the console should give you the different ports where activemq is listening. In my case it was:
        > jvm 1    |  INFO | Apache ActiveMQ 5.14.1 (localhost, ID:localhost-56683-1476933442897-0:1) is starting

        > jvm 1    |  INFO | Listening for connections at: tcp://localhost:61616?maximumConnections=1000&wireFormat.maxFrameSize=104857600

        > jvm 1    |  INFO | Connector openwire started

        > jvm 1    |  INFO | Listening for connections at: amqp://localhost:5672?maximumConnections=1000&wireFormat.maxFrameSize=104857600

        > jvm 1    |  INFO | Connector amqp started

        > jvm 1    |  INFO | Listening for connections at: stomp://localhost:61613?maximumConnections=1000&wireFormat.maxFrameSize=104857600

        > jvm 1    |  INFO | Connector stomp started

        > jvm 1    |  INFO | Listening for connections at: mqtt://localhost:1883?maximumConnections=1000&wireFormat.maxFrameSize=104857600

        > jvm 1    |  INFO | Connector mqtt started

        Additionally, the web console should be available at port 8161 based on the following log line:
        > jvm 1    |  INFO | ActiveMQ WebConsole available at http://localhost:8161/
        
        To test your installation, you can:
        * open the above link in a browser
        * Click "Manage ActiveMQ broker"
        * Enter the default username & password which is admin
        * Play around with the UI. This will help you better understand how to administer the message broker.
        ![Message Oriented Middleware](http://blogs.mulesoft.com/wp-content/gallery/activemq/activemq-admin.png)

# Tutorial Steps
To help expedite your learning, I have written base code which contains the following functionality:
- The UI contains a form to accept input & process output
- The FilterService has a static method to be able to Filter

You will use this base code & then follow the steps listed below to complete your tutorial & learn how to use the Apache.NMS library.

## Clone the existing codebase
The existing codebase should be cloned to the **v0.1** tag like so:
> git clone --branch v0.1 https://github.com/rohit-lakhanpal/apache-activemq-nms-tutorial.git
> ![Clone Repo](https://raw.githubusercontent.com/rohit-lakhanpal/apache-activemq-nms-tutorial/master/images/tutorial/1_clone-repo.PNG)
> The repository contains the following folder structure.
> ![Folder Structure](https://raw.githubusercontent.com/rohit-lakhanpal/apache-activemq-nms-tutorial/master/images/tutorial/2_solution-folder-structure.PNG)

## Open the Tutorial solution
Navigate to the solution/Tutorial folder within your repo & open the **Tutorial.sln** with >= Visual Studio 2015.
> ![Open Solution](https://raw.githubusercontent.com/rohit-lakhanpal/apache-activemq-nms-tutorial/master/images/tutorial/3_open-sln.PNG)

## Set Multiple Startup Projects
* Right Click the solution & click Properties
* Then select the "Multiple startup projects" radio button
* Then set the action to "Start" for the Tutorial.Chat.Ui & Tutorial.ProfanityFilter.Svc projects & click ok/apply.
  ![Go To Properties](https://raw.githubusercontent.com/rohit-lakhanpal/apache-activemq-nms-tutorial/master/images/tutorial/4a_right-click-sln.png)
  ![Set Project Startup](https://raw.githubusercontent.com/rohit-lakhanpal/apache-activemq-nms-tutorial/master/images/tutorial/4b_set-multiple-startup.png)
* You should now be able to start the project & verify that the 2 chat windows open up
![App](https://raw.githubusercontent.com/rohit-lakhanpal/apache-activemq-nms-tutorial/master/images/tutorial/4c_chat-window.png)



