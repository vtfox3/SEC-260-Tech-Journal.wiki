**Installing a Simple CentOS Web Server**

Copy ISO from I:\Old\Spring2017\CentOS Minimal to your user folder on the c:\

Should be under http://cyber-web

1. Open VMWare Workstation

2. Create New Virtual Machine (Typical)

3. Point to the downloaded ISO

4. Name it SimpleWeb_jf

5. Disk Size: 10 GB, single file

6. NOTE: Customize Hardware:

Set Network Adapter to Bridged (replicate physical connection unchecked)

7. Press OK to change keyboard value

8. Install CentOS 7 and follow prompts

9. Click on Installation Destination, leave it on VMWare Virtual-Automatic partition - click Done

10. Set password(s) & don't forget them  
  
  
  
  
  
  
    
**Set up Apache/HTTPD** -- ON VM
1. Run dhclient to request ip address

2. Type "ip addr" to see if you have an IP - write down IP for later

3. Install Apache/httpd with: yum -y install httpd

4. You need to allow http through the firewall: firewall-cmd --permanent --add-port=80/tcp

5. Reload firewall config: firewall-cmd --reload

6. Verify that firewall is open: firewall-cmd --query-port=80/tcp (should report "yes")

7. Start the httpd service: systemctl start httpd

Testing your server

Return to your Windows 10 desktop.

Open a browser and go to IP address of your VM (step 2)

You should see an Apache test page

