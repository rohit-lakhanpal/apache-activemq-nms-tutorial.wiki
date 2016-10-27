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

## Add Apache.NMS.ActiveMQ as a dependency
* Add Apache.NMS.ActiveMQ dependency to **Tutorial.Chat.Ui**
  * Right click the "Tutorial.Chat.Ui" solution & select "Manage Nu-Get Packages ..."
  * On the package manager ui click browse & search for "Apache.NMS"
  * Install the "Apache.NMS.ActiveMQ" package to the project
    ![Install Apache.NMS nuget package](https://raw.githubusercontent.com/rohit-lakhanpal/apache-activemq-nms-tutorial/master/images/tutorial/5_install-apache-nms.png)
* Add Apache.NMS.ActiveMQ dependency to **Tutorial.Profanity.Svc**
  * Follow the steps above & add the dependency for this project too.

## Connecting to ActiveMQ
To communicate with ActiveMQ you will need:
* Active Mq URI: Mine is "activemq:tcp://localhost:61616". To find your's you will need to look up your active mq startup logs & search for "**Listening for connections at: tcp:**". This line will give you your port number. But the default is 61616.
* Active Mq Credentials which can be found within your activemq conf directory in the **users.properties** file. The default is:
  * User Name: admin
  * Password: admin

Once you have the details above, you can start by defining params for:
* Uri
* Username
* Password

Using the Apache.NMS.ActiveMQ package, you need to:
* Setup an "NMSConnectionFactory" using the URI
* Then create a connection using the CreateConnection method on the factory & supply the username & password
* You then need to start your session.

You will need the following namespaces:
```cs
using Apache.NMS;
using Apache.NMS.Util;
```

Then initialise your comms like so:

```cs
    // Initialise all the comms
    const string userName = "admin";
    const string password = "admin";
    const string uri = "activemq:tcp://localhost:61616";
    var connecturi = new Uri(uri);
    var factory = new NMSConnectionFactory(connecturi);
    var connection = factory.CreateConnection(userName, password);
    connection.Start();
```

## Connect to a Queue or a Topic
To connect to a Queue or a Topic you need to setup a destination (IDestination). In the code below we are setting up a Queue called **App.Message.Processing.Queue** and a Topic called **App.Message.Chat.Topic**.

```cs
    string Topic = "topic://App.Message.Chat.Topic";
    string Queue = "queue://App.Message.Processing.Queue";
    // Using the connection started earlier, created a session.
    ISession _session = connection.CreateSession();
    
    // Create queue & topic destinations
    IDestination queueDestination = SessionUtil.GetDestination(_session, Queue);
    IDestination topicDestination = SessionUtil.GetDestination(_session, Topic);

    // We can create a Message Consumer and a Producer.
    IMessageProducer _producer = _session.CreateProducer(topicDestination);
    IMessageConsumer _consumer = _session.CreateConsumer(queueDestination);;
```   

## Consume a message
```cs
    while (true)
    {
        // Wait for a text message
        var request = _consumer.Receive() as ITextMessage;
        var message = request?.Text;
        // ... do something with the message
    }
```

## Produce a message
```cs
    // Create a response message
    var response = _session.CreateTextMessage();
    response.Text = "Some message to be sent";
    _producer.Send(response);
```