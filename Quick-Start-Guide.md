# Create a new application in minutes

# Quick Start Guide

<font size="3" face="Georgia, Arial">
- Download the tar file and extract it to the location of your choice.
- Visit the [Installation Directions](http://code.google.com/p/ffead-cpp/wiki/InstallationDirections) page for more information
- Go the folder ffead/server.
- Create a new folder in /server/web i.e, appname
- Modify /server/resources/server.prop to set the port, default application, number of server processes and other essential attributes [Server-Properties](http://code.google.com/p/ffead-cpp/wiki/ServerProperties)
- Create /server/resources/log.properties file to enable custom logging for the applications [Logger-Properties](http://code.google.com/p/ffead-cpp/wiki/LoggerProperties)
- Create new folders /lib /components /config /dcp /include under your newly created application folder (appname)
- /server/web/appname
1. /lib
1. /include
1. /dcp
1. /config
1. /components
- Drop all your application level header files intended for Serialization and Reflection enabled support in the /appname/include folder. All files targeted for Web-Services, Ajax, Database mapping, Components, Controllers, Templates, Views etc should have their header definition files present in the /appname/include folder.
- Drop the shared library of your application inside the /appname/lib folder.
- Create/Drop your html/tpe files directly in the /appname folder [Example-tpe-File](http://code.google.com/p/ffead-cpp/wiki/ExampletpeFile)
- Create/Drop your dcp files in the /appname/dcp folder [Example-dcp-File](http://code.google.com/p/ffead-cpp/wiki/ExampledcpFile)
- Create /appname/config/cibernate.xml for ORM support [Cibernate-Configuration](http://code.google.com/p/ffead-cpp/wiki/CibernateConfig)
- Create /appname/config/application.xml for Dynamic C++ pages,Templates and Dynamic view support [Application-Level-Configuration](http://code.google.com/p/ffead-cpp/wiki/ApplicationLevelConfig)
- Create /appname/config/afc.properties for Ajax Support [Ajax-Configuration](http://code.google.com/p/ffead-cpp/wiki/AjaxConfig)
- Create /appname/config/ws.xml for Web-Service Support [Web-Services-Configuration](http://code.google.com/p/ffead-cpp/wiki/WebServicesConfig)
- For Business Entities or Business Driven Beans create your custom {{{*}}}.cmp files and drop them inside the /appname/components folder [Example-Component](http://code.google.com/p/ffead-cpp/wiki/ExampleComponent)
- For Dependency Injection create a file named /appname/config/depInj.xml [Example depInj.xml](http://code.google.com/p/ffead-cpp/wiki/DependencyInjection)
- Create /appname/config/messaging.xml for Messaging support [Messaging-Configuration](http://code.google.com/p/ffead-cpp/wiki/MessagingConfig)
- Create a new HTML page named index.html and place it in your /appname folder
- Restart the Web Server
- Enter http://localhost:port/appname/ and Watch the magic!!! </font>