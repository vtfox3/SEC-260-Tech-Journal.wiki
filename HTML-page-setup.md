## _On HOST machine_

* /var/www/html
* from here, use **vi index.html** to create and edit file
* the html file structure should be as follows:  
< html >  
< head >  
< title >  
Insert Title  
< /title >  
< /head >  
< body >  
Insert Body  
< /body >  
< /html >  
* Relative link example: < a href="/locations/Paris.html" >Paris< /a >
* Absolute link example: < a heref="192.168.1.211/locations/Paris.html" >Paris< /a >
* **If a port needs to be changed, go to _/etc/httpd/conf/httpd.conf_ (open using vi)**

[[Certificate Authority]]