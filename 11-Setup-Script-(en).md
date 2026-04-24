## Installation

Install the following packages on the freshly installed Debian server:<br>
`apt install openssh-server unzip wget sudo nano jq`

You download the installation script file using “wget” and “jq“ to a directory on your server and unzip it there:<br>
`wget -O latest.zip $(wget -q -O - 'https://api.github.com/repos/sunweaver/nextcloud-high-performance-backend-setup/releases/latest' | jq -r '.zipball_url')`<br>

Unpack the files with: `unzip latest.zip`

Then go to the folder:<br>
`cd sunweaver-nextcloud-high-performance-backend-setup-*`

With 'ls -lha' you should get the following view:<br>

![01hpbsetup](https://user-images.githubusercontent.com/109531545/205351356-890d3883-df9f-4c8b-ba0d-6fbc96d3ee95.png)

Switch to root user:<br>
`su root`

( Optional ) You now have the option of entering all settings in a settings file beforehand. Of course, this saves paperwork if you want to run the script again. To do this, read [Installation mit Einstellungsdatei](#installation-mit-einstellungsdatei)

### Installation
Start the installation with the command<br>
`sudo ./setup-nextcloud-hpb.sh`

Now the first selection menu opens in which you can choose whether you want to install the Talk Server and Collabora Office or just one or the other. This can make sense in larger environments. We recommend installing both on one server first<br>

![02hpbsetup](https://user-images.githubusercontent.com/109531545/205351477-c24379c9-07e4-43d5-ad5b-389452689723.png)

<br>
In the following dialog you must enter the URLs of the Nextcloud instances that will later be allowed to access the server. If you want to give access to multiple Nextclouds, please separate the domains with a comma, as shown here in the dialog.
In our example here these are the domains “nextcloud.domain01.org, nextcloud.domain02.org”:<br>

![03hpbsetup](https://user-images.githubusercontent.com/109531545/205351639-410b5bec-b050-4938-b592-32871f61e25c.png)

In the following dialog you must enter the domain of the server on which the script is running. The script will later create a Let's Encrypt certificate for this domain so that all communication between Nextcloud and the server is encrypted.
In our example here this is the domain “nc-workhorse.examle.org” :<br>

![04hpbsetup](https://user-images.githubusercontent.com/109531545/205351795-e78f4019-cdda-404e-af60-6d090fcf77aa.png)

Here the script gives you the opportunity to adjust the storage location for the keys you have now created. By default, the file is created in the script directory as “nextcloud-hpb.secrets” .<br>

![05hpbsetup](https://user-images.githubusercontent.com/109531545/205352605-8cbf04cb-36e3-41f4-91b9-bb2ddd770c1a.png)


Here you can enter your email address and a mail server so that the server can also send you status information. Please enter the following data so that the appropriate smart host can be configured on the server in msmtp :<br>

- E-Mail-Adresse (für Let's Encrypt)

Smarthost Data Mailserver:
- Passwort
- Benutzername
- Mailserver
- Port 

Here you enter the email address to which the system will then send the messages. This email address is also stored with Let's Encrypt.

![06hpbsetup](https://user-images.githubusercontent.com/109531545/205352762-b47b3e14-95b5-46df-ace8-e4644f7ed673.png)

Here you now enter the password for the SMTP account through which the system should send the emails.

![07hpbsetup](https://user-images.githubusercontent.com/109531545/205352952-bfb3a480-f1f6-4024-aaf4-e8592bef1118.png)

Here you now enter the user name (e.g. [johndoe@example.org](mailto:johndoe@example.org) ) of the SMTP account through which the system should send the emails.

![08hpbsetup](https://user-images.githubusercontent.com/109531545/205352985-197f0a52-e4c0-41f3-b7d3-bf908001a9da.png)

Here you now enter the SMTP mail server through which the emails should be sent.

![09hpbsetup](https://user-images.githubusercontent.com/109531545/205353015-f04a2c6b-7d68-4383-bd9e-55a44298ecd5.png)

Here you now enter the port (default is 587) for SMTP mail server. You can only use the script to configure SMTP servers that allow TLS encryption.

![10hpbsetup](https://user-images.githubusercontent.com/109531545/205353164-a2fd3ebf-6455-438f-9333-468999c72ae9.png)

In the following dialog, please confirm the Let's Encrypt certificate. This is necessary so that your Nextcloud instance and the server can communicate encrypted:<br>

![11hpbsetup](https://user-images.githubusercontent.com/109531545/205353484-4883b6b5-548b-4c9d-9f2d-671893e90e0c.png)

In the following dialog you can deactivate SSH access. By default we would recommend not disabling it. But if you want to secure the server even better, you can simply switch off SSH access here:<br>

![12hpbsetup](https://user-images.githubusercontent.com/109531545/205353627-e8bdb6b7-a5fe-4435-bc1a-1220833c3392.png)

Depending on the Debian version, you can choose here whether the package is installed or whether everything is created/built from the sources. For Debian versions below 13 (Trixie), we recommend building from the package sources. 

![13hpbsetup](https://user-images.githubusercontent.com/109531545/205353928-4b0a6c6e-5dff-42ef-8923-887dc4a692c1.png)

Now the script runs, configures and installs everything automatically. Once everything has gone through, you will receive a summary with all the data.

![14hpbsetup](https://user-images.githubusercontent.com/109531545/205353998-2f9436ed-99ad-4a13-b154-4c40449726bc.png)

### Installation with settings file
Edit the `settings.sh`-file with:<br>
```bash
nano settings.sh
```

All setting options are explained [here](#settings-explained-in-the-settings-file) and in the file (but in English).

Exit via `STRG+X` the Nano editor. Follow the instructions at the bottom of the screen.

Start the installation with the command:<br>
```
sudo ./setup-nextcloud-hpb.sh settings.sh
```

## Output

As an output, you will receive all the keys and URLs that you need for the Nextcloud extension. Here you can see an example output, which was also saved in the “nextcloud-hpb.secrets” file in the installation folder. You may enter this data in your Nextcloud under Settings in the Talk and Nextcloud Office module. See here: (https://github.com/sunweaver/nextcloud-high-performance-backend-setup/wiki/03-Nextcloud-Einstellung)

![15hpbsetup](https://user-images.githubusercontent.com/109531545/205442828-43862265-6ca6-4616-bb50-7f9b8ec6930e.png)

Please enter the keys and URLs in the Nextcloud. You can find the appropriate instructions [here](https://github.com/sunweaver/nextcloud-high-performance-backend-setup/wiki/03-Nextcloud-Einstellung)

## Settings explained in the settings file
- `DRY_RUN`: If `true`, then nothing is really changed in the system.
- `UNATTENDED_INSTALL`: If `true`, then as many questions as possible are left out. However, it may be that (especially when starting for the first time) 
- `NEXTCLOUD_SERVER_FQDNS`: The domain of the Nextcloud server. Several can be specified here, separated by commas.
- `SERVER_FQDN`: The domain of the high-performance backend server.
- `SSL_*`: Please don't change it. Unless you know what you're doing (otherwise look at source code).
- `DHPARAM_PATH`: Please don't change it. Unless you know what you're doing (otherwise look at source code).
- `SHOULD_INSTALL_*`: Controls whether this package should be installed (applies only if UNATTENDED_INSTALL=true).
- `SIGNALING_BUILD_FROM_SOURCES`: hould signaling (and its dependencies) be built directly from the sources? (Instead of installing from public Debian repositories).
- `LOGFILE_PATH`: Saves the complete text output by the script. This is very useful for the developers if they want to create an [Bugreport](https://github.com/sunweaver/nextcloud-high-performance-backend-setup/issues/new) erstellen möchten.
- `TMP_DIR_PATH`: Files important for the script are temporarily stored in this folder.
- `SECRETS_FILE_PATH`: File name where the [Output](#Ausgabe) geshould be saved.
- SMTP E-Mail Config:
  Please enter the email provider details provided here!
  - `EMAIL_USER_ADDRESS`:  Email adresse
  - `EMAIL_USER_PASSWORD`: password
  - `EMAIL_USER_USERNAME`: Username (usually also email address)
  - `EMAIL_SERVER_HOST`: Domain of the mail server
  - `#EMAIL_SERVER_PORT`: mostly 25 oder 587
- `#DISABLE_SSH_SERVER`: Should the SSH server (openssh-server) be turned off?
- `DNS_RESOLVER`: Own DNS resolver server. 

## Services and log files

**Check service status:**<br>
```
$ sudo systemctl status nginx
$ sudo systemctl status nextcloud-spreed-signaling.service
$ sudo systemctl status janus.service
$ sudo systemctl status nats-server.service
$ sudo systemctl status coturn.service
```

**View log files:**<br>
```
$ sudo journalctl -u nginx -f
$ sudo tail -f /var/log/nginx/access.log
$ sudo tail -f /var/log/nginx/error.log

$ sudo journalctl -u nextcloud-spreed-signaling
$ sudo journalctl -u janus
$ sudo journalctl -u nats-server
$ sudo journalctl -u coturn.service
```

**Advanced logs:**

Install the following first:<br>
`$ sudo apt install rsyslog logrotate`

`sudo less /var/log/syslog` + **CTRL+F**<br>
To exit: **CTRL+C** + **q**
