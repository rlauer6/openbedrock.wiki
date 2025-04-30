![Bedrock](https://raw.githubusercontent.com/rlauer6/openbedrock/master/src/main/bedrock/img/bedrock.jpg)

# Hey Web Developers!

Interested in contributing?  Here's your opportunity to be part of an open source project.

![Bedrock](https://raw.githubusercontent.com/rlauer6/openbedrock/master/src/main/bedrock/img/bedrock.jpg)

# Try Bedrock

[Docker Images](https://hub.docker.com/r/rlauer/openbedrock)

# Why Bedrock?

* It's easy
* It's fun
* It's extensible
* It's versatile
  * Use it to create or prototype RESTful services
  * Use it to create web pages
  * Use it for templating

# Examples:

## A JSON Service

`foo.jroc`

Select a record from the database and return as JSON string (with mime-type of `application/json`)

```
<sqlselect "select * from customer where id = ?" 
            --bind=$input.id
            --define-var="result">
</sqlselect>
<var --json $result>
```

# A Simple Web Page

Read a record set from the database and display a web page...

```
<html>
<body>
<h1>Customer Info</h1>
<sqlselect "select customer_name, customer_phone from customer where customer_name like ?"
            --bind = $input.name>
<div>
<label for="customer_name">Customer Name:</label>
<input type="text" name="customer_name" value="<var $customer_name>"><br>
<label for="customer_phone">Customer Phone:</label>
<input type="text" name="customer_phone" value="<var $customer_phone>"><br>
</div>
</sqlselect>
</body>
</html>

```

# Bedrock Tags

```
<var>
<foreach>, <if>, <unless>, <while>
<sql>, <sqlselect>
<plugin>, <pebble>
<try>, <catch>
```

# Opportunities to Contribute

* Clean-up the Perl code
* Make it faster!
* **More cookbook recipes**
* Create Bedrock plugins
* Report bugs
* **Debian package maintainer**

