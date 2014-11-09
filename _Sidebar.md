Mobile/Media Big Data Architecture Overview

At a high level, data moves through a factory as depicted in the diagram below. Raw data is captured from Face++ Restful API in JSON format by a Spring XD cluster where several processes are performed. The data is then stored in an HDFS cluster where Spring XD batch jobs use SQL via the HAWQ interface to HDFS and store the calculated reports in Redis. Spring Boot is then used with ionic(Angular.js) and D3.js to show analytics to end users in mobile phone.

![ProLeague+Mobile-SolutionsArchitecture](http://blog.pivotal.io/wp-content/uploads/2014/10/ProLeague+Mobile-SolutionsArchitecture.png)