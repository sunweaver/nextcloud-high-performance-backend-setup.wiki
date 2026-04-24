## Installation

Installieren Sie noch folgende Pakete auf dem frisch installierten Debian Server nach:<br>
`apt install openssh-server unzip wget sudo nano jq`

Sie laden die Datei des Installationsskriptes mit „wget“ und „jq“ in ein Verzeichnis auf Ihrem Server herunter und entpacken diese dort:<br>
`wget -O latest.zip $(wget -q -O - 'https://api.github.com/repos/sunweaver/nextcloud-high-performance-backend-setup/releases/latest' | jq -r '.zipball_url')`<br>

Auspacken der Dateien:
`unzip latest.zip`

Danach wechseln Sie in den Ordner:<br>
`cd sunweaver-nextcloud-high-performance-backend-setup-*`

Mit `ls -lha` sollten Sie ungefähr folgende Ansicht erhalten:<br>

![01hpbsetup](https://user-images.githubusercontent.com/109531545/205351356-890d3883-df9f-4c8b-ba0d-6fbc96d3ee95.png)

Wechseln Sie zum Root User:<br>
`su root`

(_Optional_) Sie haben nun die Möglichkeit, alle Einstellungen vorher in einer Einstellungsdatei einzutragen.
Das spart natürlich Schreibarbeit, falls Sie das Skript erneut ausführen möchten. Lesen Sie dafür [Installation mit Einstellungsdatei](#installation-mit-einstellungsdatei)

### Installation
Starten Sie die Installation mit dem Befehl<br>
`sudo ./setup-nextcloud-hpb.sh`

Jetzt öffnet sich das erste Auswahlmenü, in dem Sie wählen können, ob Sie den Talk-Server und Collabora Office installieren wollen oder jeweils nur das eine oder andere. Dies kann in größeren Umgebungen Sinn machen. Wir empfehlen hier erstmal beides auf einem Server zu installieren<br>

![02hpbsetup](https://user-images.githubusercontent.com/109531545/205351477-c24379c9-07e4-43d5-ad5b-389452689723.png)

<br>
In folgenden Dialog müssen Sie die URLs der Nextcloud-Instanzen eingeben, die später auf den Server zugreifen dürfen. Wenn Sie mehreren Nextclouds den Zugriff ermöglichen wollen, trennen Sie bitte die Domains per Komma, wie hier im Dialog dargestellt.<br>
In unserem Bsp. hier sind das die Domains „nextcloud.domain01.org, nextcloud.domain02.org“:<br>

![03hpbsetup](https://user-images.githubusercontent.com/109531545/205351639-410b5bec-b050-4938-b592-32871f61e25c.png)

Im folgenden Dialog müssen Sie die Domain des Servers eingeben, auf dem das Script aufgeführt wird. Für diese Domain wird dann später von dem Script ein Let's-Encrypt-Zertifikat erstellt, damit die ganze Kommunikation zwischen Nextcloud und dem Server verschlüsselt abläuft.<br>
In unserem Bsp. hier ist das die Domain _„nc-workhorse.examle.org“_:<br>

![04hpbsetup](https://user-images.githubusercontent.com/109531545/205351795-e78f4019-cdda-404e-af60-6d090fcf77aa.png)

Hier gibt einem das Script die Möglichkeit, den Speicherort für die jetzt erzeugten Keys selbst nochmal anzupassen. Standardmäßig wird die Datei in dem Skriptverzeichnis als _„nextcloud-hpb.secrets“_ angelegt.<br>

![05hpbsetup](https://user-images.githubusercontent.com/109531545/205352605-8cbf04cb-36e3-41f4-91b9-bb2ddd770c1a.png)


Hier können Sie Ihre E-Mail-Adresse sowie einen Mailserver eingeben, damit der Server Ihnen auch Statusinformationen zusenden kann. Bitte geben Sie folgende Daten ein, damit auf dem Server der passende Smarthost in _msmtp_ konfiguriert werden kann:<br>

- E-Mail-Adresse (für Let's Encrypt)

Smarthost Daten Mailserver:
- Passwort
- Benutzername
- Mailserver
- Port 


Hier geben Sie jetzt die E-Mail-Adresse ein, an die das System dann die Nachrichten schickt. Diese E-Mail-Adresse wird auch bei Let's Encrypt hinterlegt.

![06hpbsetup](https://user-images.githubusercontent.com/109531545/205352762-b47b3e14-95b5-46df-ace8-e4644f7ed673.png)

Hier geben Sie jetzt das Passwort von dem SMTP Account ein, über die das System die E-Mails versenden soll.

![07hpbsetup](https://user-images.githubusercontent.com/109531545/205352952-bfb3a480-f1f6-4024-aaf4-e8592bef1118.png)

Hier geben Sie jetzt den Usernamen (z.B. johndoe@example.org) von dem SMTP Account ein, über die das System die E-Mails versenden soll.

![08hpbsetup](https://user-images.githubusercontent.com/109531545/205352985-197f0a52-e4c0-41f3-b7d3-bf908001a9da.png)

Hier geben Sie jetzt den SMTP-Mailserver, über den die Mails versendet werden sollen.

![09hpbsetup](https://user-images.githubusercontent.com/109531545/205353015-f04a2c6b-7d68-4383-bd9e-55a44298ecd5.png)

Hier geben Sie jetzt den Port (Standard ist 587) für SMTP-Mailserver ein. Sie können mit dem Skript nur SMTP Server konfigurieren, die TLS Verschlüsselung erlauben.

![10hpbsetup](https://user-images.githubusercontent.com/109531545/205353164-a2fd3ebf-6455-438f-9333-468999c72ae9.png)

Im folgenden Dialog bestätigen Sie bitte das Let's Encrypt-Zertifikat. Dies ist nötig, damit Ihre Nextcloud-Instanz und der Server verschlüsselt kommunizieren können:<br>

![11hpbsetup](https://user-images.githubusercontent.com/109531545/205353484-4883b6b5-548b-4c9d-9f2d-671893e90e0c.png)

Im folgenden Dialog können Sie den SSH-Zugang deaktivieren. Standardmäßig würden wir empfehlen, ihn nicht zu deaktivieren. Wenn man aber den Server noch besser absichern will, kann man den SSH-Zugriff hier einfach abschalten:<br>

![12hpbsetup](https://user-images.githubusercontent.com/109531545/205353627-e8bdb6b7-a5fe-4435-bc1a-1220833c3392.png)

Hier kann man je nach Debianversion auswählen, ob das Paket installiert wird oder dass alles aus den Quellen erstellt/gebaut wird. Für Debianversionen unter 13 (Trixie) empfehlen, wir aus den Paketquellen zu bauen. 

![13hpbsetup](https://user-images.githubusercontent.com/109531545/205353928-4b0a6c6e-5dff-42ef-8923-887dc4a692c1.png)

Jetzt läuft das Skript durch, konfiguriert und installiert alles automatisch. Sie erhalten, wenn alles durchgelaufen ist, eine Zusammenfassung mit allen Daten.

![14hpbsetup](https://user-images.githubusercontent.com/109531545/205353998-2f9436ed-99ad-4a13-b154-4c40449726bc.png)

### Installation mit Einstellungsdatei
Bearbeiten Sie die `settings.sh`-Datei mit:<br>
```bash
nano settings.sh
```

Es sind alle Einstellungsmöglichkeiten [hier](#Einstellungen-in-der-Einstellungsdatei-erklärt) und in der Datei (aber auf Englisch) erklärt.

Beenden Sie via `STRG+X` den Nano-Editor. Beachten Sie die Anweisungen am unteren Bildschirmrand.

Starten Sie die Installation mit dem Befehl<br>
```
sudo ./setup-nextcloud-hpb.sh settings.sh
```

## Ausgabe

Als Ausgabe bekommen Sie alle Keys und URLs, die Sie für die Nextcloud-Erweiterung brauchen. Hier sehen Sie eine Beispiel-Ausgabe, die auch in der Datei _„nextcloud-hpb.secrets“_ in dem Install-Ordner abgespeichert wurde. Diese Daten tragen Sie in Ihrer Nextcloud unter Einstellungen im Talk- und Nextcloud Office-Modul ein. Kopieren Sie sich die Ausgabe des Skripts, da Sie die Daten jetzt in die [Nextcloud eingeben müssen!](https://github.com/sunweaver/nextcloud-high-performance-backend-setup/wiki/03-Nextcloud-Einstellung)

![15hpbsetup](https://user-images.githubusercontent.com/109531545/205442828-43862265-6ca6-4616-bb50-7f9b8ec6930e.png)

Die Keys und URLs tragen Sie bitte in die Nextcloud ein. Die passende Anleitung finden Sie [hier](https://github.com/sunweaver/nextcloud-high-performance-backend-setup/wiki/03-Nextcloud-Einstellung)

## Einstellungen in der Einstellungsdatei erklärt
- `DRY_RUN`: Wenn `true`, dann wird nichts wirklich am System geändert.
- `UNATTENDED_INSTALL`: Wenn `true`, dann werden so viele Fragen wie möglich ausgelassen. Es kann aber sein, dass (vor allem beim ersten Start) 
- `NEXTCLOUD_SERVER_FQDNS`: Die Domain des Nextcloud-Servers. Es können hier mehrere angegeben werden, die durch Kommata getrennt werden.
- `SERVER_FQDN`: Die Domain des High-Performance-Backend-Servers.
- `SSL_*`: Bitte nicht verändern. Es sei denn, Sie wissen, was Sie tun (sonst Sourcecode angucken).
- `DHPARAM_PATH`: Bitte nicht verändern. Es sei denn, Sie wissen, was Sie tun (sonst Sourcecode angucken).
- `SHOULD_INSTALL_*`: Regelt, ob dieses Paket installiert werden soll (gilt, nur wenn `UNATTENDED_INSTALL=true`). 
- `SIGNALING_BUILD_FROM_SOURCES`: Soll Signaling (und seine Abhängigkeiten) direkt von den Quellen gebaut werden? (Anstelle von Installation von öffentlichen Debian Repositories).
- `LOGFILE_PATH`: Speichert den kompletten Text, der vom Skript ausgegeben wird. Das ist sehr nützlich für die Entwickler, falls Sie einen [Bugreport](https://github.com/sunweaver/nextcloud-high-performance-backend-setup/issues/new) erstellen möchten.
- `TMP_DIR_PATH`: In diesem Ordner werden für das Skript wichtige Dateien zwischengelagert.
- `SECRETS_FILE_PATH`: Dateiname, wo die [Ausgabe](#Ausgabe) gespeichert werden sollen.
- SMTP E-Mail Einstellungen:
  - Bitte hier die mitgelieferten Daten des E-Mail-Providers eintragen! 
  - `EMAIL_USER_ADDRESS`:  Adresse
  - `EMAIL_USER_PASSWORD`: Password
  - `EMAIL_USER_USERNAME`: Benutzername (Meistens auch E-Mail-Adresse)
  - `EMAIL_SERVER_HOST`: Domain des Mailserver
  - `#EMAIL_SERVER_PORT`: Meistens 25 oder 587
- `#DISABLE_SSH_SERVER`: Soll der SSH-Server (openssh-server) ausgeschaltet werden?
- `DNS_RESOLVER`: Eigener DNS-Auflöserserver. 

## Dienste und Logdateien

**Status der Dienste abfragen:**<br>
```
$ sudo systemctl status nginx
$ sudo systemctl status nextcloud-spreed-signaling.service
$ sudo systemctl status janus.service
$ sudo systemctl status nats-server.service
$ sudo systemctl status coturn.service
```

**Logdatein ansehen:**<br>
```
$ sudo journalctl -u nginx -f
$ sudo tail -f /var/log/nginx/access.log
$ sudo tail -f /var/log/nginx/error.log

$ sudo journalctl -u nextcloud-spreed-signaling
$ sudo journalctl -u janus
$ sudo journalctl -u nats-server
$ sudo journalctl -u coturn.service
```

**Erweitertes Logs:**

Dazu folgendes installieren:<br>
`$ sudo apt install rsyslog logrotate`

`sudo less /var/log/syslog` + **STRG+F**<br>
Zum Beenden: **STRG+C** + **q**
