## On Certificate Authority machine

* **useradd james** -- adds new user named james
* **passwd james** -- changes the password for user 'james'
* **firewall-cmd --zone=public --permanent --add-port=22/tcp** -- adds port 22 for ssh
* **firewall-cmd --reload** reloads firewall
* go to **/etc/pki/CA**
* create index.txt -- **touch index.txt**
* **echo 1000 > serial**
* **openssl genrsa -des3 -out private/cakey.pem 2048** -- generates CA certificate
* **openssl req -new -x509 -days 365 -key private/cakey.pem -out cacert.pem** -- creates CA certificate!!
* fill in all info using Foster202 as organization name

## On HOST machine
* **openssl req -newkey rsa:2048 -keyout websrv.key -out websrv.csr**
* fill out the certificate request using Foster 202 as organization name
* **scp -c blowfish websrv.csr james@ip:~** -- SCP the **websrv.csr** file to the CA machine from HOST

## On Certificate Authority Machine

* **openssl ca -out websrv.crt -infiles websrv.csr** -- sign the certificate 
* **scp -c blowfish websrv.crt root@ip:~** -- transfer the signed **websrv.crt** file to the HOST machine 

[[HTTPS on Apache]]