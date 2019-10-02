## On HOST Machine

* Copy **websrv.crt** cert file to **/etc/pki/tls/certs** using **cp websrv.crt /etc/pki/tls/certs**
* copy **websrv.key** to **/etc/pki/tls/private** using **cp/var/www/html/websrv.key /etc/pki/tls/private**
* **yum -y install mod_ssl** -- install ssl mod for apache
* update **/etc/httpd/conf.d/ssl.conf** by finding SSLCertificateFile and SSLCertificateKeyFile and adding the correct file paths
* **firewall-cmd --zone=public --permanent --add-port=443/tcp** -- updates firewall to allow port 443
* **firewall-cmd --reload**
* **systemctl restart httpd** -- restarts httpd
* _there is a possible domain error that can be resolved changing **ServerName** to **localhost**_