# Hey Perl Developers!

Interested in contributing?  Here's your opportunity to be part of an open source project.  [Contact Us](http://twiki.openbedrock.net/twiki/bin/view/Bedrock/BedrockContactUs) 

<img src="http://twiki.openbedrock.net/twiki/pub/Bedrock/BedrockLogos/caveman-wheel-x150.png"/>

# Why Bedrock?

* It's easy
* It's fun
* It's extensible
* It's versatile
  * Use it to create AJAX services
  * Use it to create web pages
  * Use it for templating

# Examples:

## A JSON Service

`foo.jroc`

```
<sqlselect "select * from customer where id = ?" 
            --bind=$input.id
            --define-var="result"></sqlselect>
<var --json $result>
```

# A Simple Web Page

```
<html>
<body>
<h1>Customer Info</h1>
<sqlselect "select * from customer where id = ?">
<div>
<label for="customer_name">Customer Name:</label><input type="text" name="customer_name" value="<var $customer_name><br>
<label for="customer_phone">Customer Phone:</label><input type="text" name="customer_phone" value="<var $customer_phone><br>
</sqlselect>
</div>
<div>
<label for="customer_name">Customer Name:</label><input type="text" name="customer_name" value="<var $customer_name><br>
<label for="customer_phone">Customer Phone:</label><input type="text" name="customer_phone" value="<var $customer_phone><br>
</sqlselect>
</div>
</body>
</html>

```

# Bedrock Tags

[See them all here..](http://twiki.openbedrock.net)

```
<var>
<foreach>, <if>, <unless>, <while>
<sql>, <sqlselect>
<plugin>, <pebble>
<try>, <catch>
```

# We Need Help!

* Clean-up the Perl code
* Make it faster!
* **More cookbook recipes**
* Create Bedrock plugins
* Report bugs
* **Debian package maintainer** - Help!

_See [http://twiki.openbedrock.net](http://twiki.openbedrock.net) for the official Wiki._

