## _Do this on HOST machine_

* Run command **dhclient** for IP address
* Type **ip addr** or **ip a** to check IP
* **yum -y install hppd** -- installs apache
* **firewall-cmd --permanent --add-port=80/tcp** allows port 80 for HTTP
* **firewall-cmd --reload**
* **firewall-cmd --quary-port=80/tcp** -- verifies that port 80 is open
* **systemctl start httpd** starts httpd service
* In web browser, visit the IP address of HOST machine to make sure Apache is working properly

[[HTML page setup]]