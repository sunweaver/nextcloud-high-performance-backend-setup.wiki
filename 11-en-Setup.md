Please install the following packages on the freshly installed Debian server:
apt install openssh-server unzip wget sudo nano
Download the installation script file with "wget" to a directory on your server and unpack it there:
wget https://github.com/sunweaver/nextcloud-high-performance-backend-setup/archive/refs/tags/1.2.6.zip
unzip 1.2.6.zip
Then change to the directory:
cd nextcloud-high-performance-backend-setup-1.2.6
You should see the following view with ls -lha:
Switch to the root user:
su root
(Optional) You now have the option to enter all settings in a settings file beforehand.
This naturally saves typing work if you want to run the script again. Read more in the Installation with Settings File section.
Start the installation with the command:
sudo ./setup-nextcloud-hpb.sh
Now the first selection menu will open, where you can choose whether you want to install the Talk server and Collabora Office or just one of them. This can make sense in larger environments. We recommend installing both on the same server for now.
In the following dialog, you must enter the URLs of the Nextcloud instances that should later have access to the server. If you want to allow multiple Nextclouds access, please separate the domains by commas, as shown in the dialog here.
In our example here, the domains are "nextcloud.domain01.org, nextcloud.domain02.org":
In the next dialog, you must enter the domain of the server on which the script is being executed. A Let's Encrypt certificate will then be created later for this domain, so that all communication between Nextcloud and the server is encrypted.
In our example here, the domain is "nc-workhorse.examle.org":
Here the script gives you the opportunity to adjust the location for the newly generated keys. By default, the file is created in the script directory as "nextcloud-hpb.secrets".
You can enter your email address and a mail server here so that the server can also send you status information. Please enter the following information so that the appropriate smarthost can be configured in msmtp on the server:
Email address (for Let's Encrypt)
Smarthost data Mailserver:
Password
Username
Mail server port
Now enter the email address to which the system will send the messages. This email address is also registered with Let's Encrypt.
Now enter the password of the SMTP account through which the system should send emails.
Now enter the username (e.g., johndoe@example.org) of the SMTP account through which the system should send emails.
Now enter the SMTP mail server through which the emails should be sent.
Now enter the port (default is 587) for the SMTP mail server. You can only configure SMTP servers that allow TLS encryption with the script.
Confirm the Let's Encrypt certificate in the following dialog. This is necessary for your Nextcloud instance and the server to communicate encrypted.
You can deactivate SSH access in the following dialog. We would generally recommend not deactivating it by default. However, if you want to further secure the server, you can simply turn off SSH access here.
Depending on the Debian version, you can choose to install the package or build everything from sources. For Debian versions below 13 (Trixie), we recommend building from package sources.
Now the script will run, configure, and install everything automatically. Once it has finished running, you will receive a summary with all the data.
Edit the settings.sh file with:
nano settings.sh
All the possible settings are explained here and in the file (but in English).
Exit the Nano editor with CTRL+X. Follow the instructions at the bottom of the screen.
Start the installation with the command:
sudo ./setup-nextcloud-hpb.sh settings.sh
Output
You will receive all keys and URLs needed for the Nextcloud extension as output. Here is an example output that was also saved in the file "nextcloud-hpb.secrets" in the install directory. Enter this data in your Nextcloud under settings in the Talk and Nextcloud Office module. Copy the output of the script, as you will need to enter the data in the Nextcloud now!
Please enter the keys and URLs in the Nextcloud. You can find the appropriate instructions here.
Settings explained in the settings file
DRY_RUN: If true, nothing will actually change on the system.
UNATTENDED_INSTALL: If true, as many questions as possible will be skipped. However, it may be necessary to answer some questions (especially on the first start).
NEXTCLOUD_SERVER_FQDNS: The domain of the Nextcloud server. Multiple domains can be specified here, separated by commas.
SERVER_FQDN: The domain of the High-Performance-Backend server.
SSL_*: Please do not change. Unless you know what you are doing (otherwise, look at the source code).
