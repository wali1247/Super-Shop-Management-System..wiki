# HTML
##  Advantages of HTML:

1. The first advantage it is widely used.
2. Every browser supports HTML language.
3. Easy to learn and use.
4. It is by default in every window so you don't need to purchase extra software.
5.You can integrate HTML with CSS, JavaScript, php etc.

##  Disadvantages of HTML:
1. It can create only static and plain pages so if we need dynamic pages then HTML
is not useful.
2. Need to write a lot of code for making a simple webpage.
3. Security features are not good in HTML.
4. If we need to write long code for making a webpage then it produces some complexity.


# CSS


## Advantages of CSS:

i. Time Saver

Mostly we started web pages designing from HTML (Hypertext Markup Language). While managing element of web pages written in HTML & there styles like font face, size, color, etc every time seems tough. So this task seems monotonous typing the same thing over & over again. But here CSS play a vital role, by using CSS you only need to specify repeated style for element once & use it for multiple times as because CSS will automatically apply the specified styles whenever those element occurs for which it written.

ii. Web pages are easier to load

CSS style sheets are preferred by web designer & developers for website development just because they are much lighter than the HTML element like table layouts. At the time of page load the style sheet is downloaded once & get stored in the cache memory therefore subsequent pages load faster. Also because of the code reusability the code length of style sheet get minimize & less code means faster download & loading times.

## Disadvantages of CSS:
Browser compatibility (some style sheet are supported and some not)

# MySQL

## MySQL Stored Procedure Advantages
Followings are the advantages of using MySQL Stored Procedures:

Increasing the performance of applications: As we know that after creating the stored procedure it is compiled and stored in the database. But MySQL implements stored procedures slightly different which helps in increasing the performance of the applications. MySQL stored procedures are compiled on demand. After compiling a stored procedure, MySQL puts it into a cache. And MySQL maintains its own stored procedure cache for every single connection. If an application uses a stored procedure multiple times in a single connection, the compiled version is used; otherwise, the stored procedure works like a query.
Fast: MySQL Stored procedures are fast because MySQL server takes some advantage of caching. Another reason for its speed is that it makes the reduction in network traffic. Suppose, if we have a repetitive task that requires checking, looping, multiple statements, and no user interaction, does it with a single call to a procedure that's stored on the server.
Portable: MySQL Stored procedures are portable because when we write our stored procedure in SQL, we know that it will run on every platform that MySQL runs on, without obliging us to install an additional runtime-environment package or set permissions for program execution in the operating system.
Reusable and transparent: Stored procedures expose the database interface to all applications so that developers don’t have to develop functions that are already supported in stored procedures. Hence, we can say that MySQL stored procedures are reusable and transparent.
Secure: MySQL stored procedures are secure because the database administrator can grant appropriate permissions to applications that access stored procedures in the database without giving any permissions on the underlying database tables.
MySQL Stored Procedure Disadvantages
Followings are the advantages of using MySQL Stored Procedures:

Memory usage increased: If we use many stored procedures, the memory usage of every connection that is using those stored procedures will increase substantially.
Restricted for complex business logic: Actually, stored procedure’s constructs are not designed for developing complex and flexible business logic.
Difficult to debug: It is difficult to debug stored procedures. Only a few database management systems allow you to debug stored procedures. Unfortunately, MySQL does not provide facilities for debugging stored procedures.
Difficult to maintain: It is not easy to develop and maintain stored procedures. Developing and maintaining stored procedures are often required a specialized skill set that not all application developers possess. This may lead to problems in both application development and maintenance phases.

# PHP

##  Advantages of PHP
The reason behind the popularity of PHP is its several advantages. PHP is most suited for the purpose of web development. The advantages of PHP are discussed briefly below:

Cross Platform.
All the PHP based applications can run on various types of platforms.PHP is supported by majority of Operating Systems, some of which includes Solaris, UNIX, Windows and Linux. The mentioned platforms can be used to write codes in PHP and also view web pages or run the PHP based applications.

PHP easily interfaces with MySQL and Apache both. An effortless integration of PHP can be done with various other technologies like Java and there is no requirement of re-development. Therefore, saving both time and money, giving it an important advantage.

Easy database connection.
A programming language like PHP is widely used on the internet and needs to connect to the database very often. Therefore, having a feature that could help PHP to connect to database easily is mandatory. Several websites such as the ecommerce websites, require good database management system.

PHP has a built-in module that helps it in connecting with database easily. Therefore, PHP has a great demand in the field of web development where a data driven website needs to be developed. PHP significantly reduces the time needed in developing the web application that needs an efficient database management system.

## Disadvantages of PHP

Every programming language has its own set of advantages and disadvantages. Similarly PHP has its own set of disadvantages too, which are discussed below:

The websites must be as secure as possible so that the owner of the website and the users of the website both are safe and protected. PHP is available absolutely free i.e. it is open source in nature. On the one hand it is an advantage to PHP and on the other hand poses a threat too to the website developed using PHP.

Poor Error Handling.
It is widely believed by the developers that PHP has a poor quality of handling errors. PHP lacks debugging tools, which are needed to search for errors and warnings. PHP has less number of debugging tools when compared to other programming languages.

Therefore, through the article, you can conclude that PHP has way more advantages when compared to disadvantages. Therefore, considering the number of Advantages and Disadvantages of PHP, it can be inferred that PHP is a good language to use for web development. No doubt, PHP’s popularity is due to its several advantages which include efficiency and speed.


# JavaScript

## Advantages of JavaScript:
Speed. 
Client-side JavaScript is very fast because it can be run immediately within the client-side browser. Unless outside resources are required, JavaScript is unhindered by network calls to a backend server. It also has no need to be compiled on the client side which gives it certain speed advantages (granted, adding some risk dependent on that quality of the code developed).
Simplicity. 
JavaScript is relatively simple to learn and implement.
Popularity.
 JavaScript is used everywhere in the web. The resources to learn JavaScript are numerous. StackOverflow and GitHub have many projects that are using Javascript and the language as a whole has gained a lot of traction in the industry in recent years especially.
Interoperability.
 JavaScript plays nicely with other languages and can be used in a huge variety of applications. Unlike PHP or SSI scripts, JavaScript can be inserted into any web page regardless of the file extension. JavaScript can also be used inside scripts written in other languages such as Perl and PHP.
Server Load. Being client-side reduces the demand on the website server.
Rich interfaces. Drag and drop components or slider may give a rich interface to your website.
Extended Functionality. Third party add-ons like Greasemonkey enable JavaScript developers to write snippets of JavaScript which can execute on desired web pages to extend its functionality.

## Disadvantages of JavaScript:

Client-Side Security. 
Because the code executes on the users’ computer, in some cases it can be exploited for malicious purposes. This is one reason some people choose to disable Javascript.
Browser Support.
 JavaScript is sometimes interpreted differently by different browsers. Whereas server-side scripts will always produce the same output, client-side scripts can be a little unpredictable. Don’t be overly concerned by this though - as long as you test your script in all the major browsers you should be safe. Also, there are services out there that will allow you to test your code automatically on check in of an update to make sure all browsers support your code.


# MongoDB

MongoDB is a database which intended for enormous information storage and inquiry, goes for Social Network applications like Facebook. MongoDB picks up its performance for the most part by key-value based plan and simple to scale out. Being one of the NoSQL databases, MongoDB utilizes document as the essential storage unit.
 
A document is only a basic JSON like object, called BSON in MongoDB, which is only a blob. For instance, a blog entry comprises of title, substance, and remarks. In a relational model, the remark will be put away as an individual table and recovered by joining post table and remark table. In document model, they are spared as one document. They are dealt with as a solitary object. While querying, you get everything from that one document, no reference to different documents, that one document can be recognized by an id. Along these lines get a document is a key value query, not a relational query. Key value query is significantly speedier than the relational query.
If you have worked with the relational database before, you may hear the name "denormalization". It's a process that aggregate data from different tables into one table to avoid join operations.

To accomplish the performance and scalability, MongoDB trench the exchange bolster. This makes MongoDB simple to scale horizontally which use numerous shoddy equipment to adjust the heap. Scale horizontally is by and large a hard assignment in the relational database like MySQL. However, its a breeze in NoSQL database like MongoDB. 
 
MongoDB is the best fit on the off chance that you have a considerable measure of information, however, the connection between them is powerless, for instance, a surge of autonomous occasions, really the early use of MongoDB is to record online advertisements clicking statistical data. It's not fit for solid related information like your financial balance data, at whatever point you exchange cash, numerous related bank information should be altered in the meantime, and they either all done, or nothing is finished. RDBMS do this by an exchange. 
 
To conquer this, MongoDB bolsters nuclear activities like nuclear addition and decrement, findAndModify. Notice that in MongoDB, just change to the single document is nuclear, yet activities that include various documents are not nuclear. So the best practice is you should store however much as could reasonably be expected data in the single document, abstain from spreading information over various documents, in RDBMS this procedure called denormalization. 