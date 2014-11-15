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

# We Need Help!

* Clean-up the Perl code
* Make it faster!
* **More cookbook recipes**
* Create Bedrock plugins
* Report bugs
* **Debian package maintainer** - Help!

_See [http://twiki.openbedrock.net](http://twiki.openbedrock.net) for the official Wiki._

