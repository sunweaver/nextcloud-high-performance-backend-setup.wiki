## Installation:

Sie laden die Datei des Installationscripts mit „wget“ in ein Verzeichnis auf Ihrem Server hrunter und entpacken diese dort:<br>
`wget https://github.com/sunweaver/nextcloud-high-performance-backend-setup/archive/refs/heads/main.zip`<br>
`unzip nextcloud-high-performance-backend-setup-dev.zip`

Danach wechseln Sie in den Ordner:<br>
`cd nextcloud-high-performance-backend-setup`

Mit `ls -lh` sollten Sie folgende Ansicht erhalten:<br>
<img width="495" alt="01" src="https://user-images.githubusercontent.com/109531545/182040110-035209ea-5766-4699-94aa-26739e5b2fac.PNG">

Starten Sie die Installation mit dem Befehl<br>
`./setup-nextcloud-hpb.sh`

Jetzt öffnet sich das erste Asuwahlmenü indem Sie wöhlen können ob Sie Talk Server und Collabora Office installiern wollen oder jeweils nur das ein oder andere. Dies kann in größeren Umgrebungen Sinn machen. Wir empfehlen hier erstmal beides auf einem Server zu installiern

<img width="495" alt="02" src="https://user-images.githubusercontent.com/109531545/182040303-274d2c5e-1246-4cf9-9f23-d6da5866baa1.PNG">

In folgenden Dialog müssen Sie die Urls der Nextcloud Instanzen eingeben die später auf den Server zugreifen dürfen. Wenn Sie mehreren Nextclouds den Zugriff ermöglichen wollen trennen Sie bitte die Domains per Komma wie hier im Dialg dargestellt.

In unserem Bsp. hier ist das die Domain: „nextcloud.example01.org, nextcloud.example02.org“

<img width="495" alt="03" src="https://user-images.githubusercontent.com/109531545/182040353-fa6f92c3-a521-4d51-ba11-728ec671fc35.PNG">

Im folgenden Dialog müssen Sie die Domain des Servers eingeben auf dem das Script aufgeführt wird. Für diese Domain wird dann später von dem Script ein Lets Encrypt Zertifikat erstellt damit die ganze Kommunikation zwischen Nextcloud und dem Server verschlüsselt abläuft.

In unserem Bsp. hier ist das die Domain: „dc_talk.examleserver.de“

<img width="495" alt="04" src="https://user-images.githubusercontent.com/109531545/182040413-d94ec01c-d716-4a47-a55d-532f5e80baf2.PNG">

Hier gibt einem das Script die Möglichkeit den Speicherort für die jetzt erzeugten Keys selbst nochmal anzupassen. Standarmessig wird die Datei in dem Scriptverzeichnis als „nextcloud-hpb.secrets“ angelegt.

<img width="495" alt="05" src="https://user-images.githubusercontent.com/109531545/182040434-a8cc3019-d072-4534-b009-8cc9aa46a452.PNG">

Hier können Sie Ihre Email Adresse sowie einen Mailserver eingeben damit der Server ihnen auch Statusinformationen zusenden kann. Bitte geben Sei folgende Daten ein damit auf dem Server der passende Smarthost in Dovecot konfiguriert werden kann:

- Emailadresse
- Mailserver (in Umsetzug)
- Username (in Umsetzug)
- Passwort (in Umsetzug)

<img width="495" alt="06" src="https://user-images.githubusercontent.com/109531545/182040472-a6111ebe-1c6f-4183-a075-1ef914a32dac.PNG">

Im folgende Dialog bestätigen Sie bitte das letsencypt Zertifikat. Dies ist nötig damit Ihre Nextcloud Instanz und der Server verschlüsselt kommunizieren können.

<img width="495" alt="07" src="https://user-images.githubusercontent.com/109531545/182040514-13f09fc2-a795-4805-b688-1064de67ff18.PNG">

Im folgend dialog können Sie den SSH Zugang deaktivieren. Standardmässig würde nwir empfehlen ihn nicht zu deaktivieren. Wenn man aber den Server noch besser absichern will kann man den Ssh Zugriff hier einfach abschalten.

<img width="495" alt="08" src="https://user-images.githubusercontent.com/109531545/182040542-f8554d5d-9ab7-4c1d-9039-7eeea274d010.PNG">

Jetzt läuft das Script durch und konfiguriert und Installiert alles automatisch. Sie erhalten wenn alles durchläuft eine Zusammenfassung mit allen Daten die Sie für die Nextcloud konfiguration benötigen. Diese Konfiguration ist auch in dem Script Ordner unter „nextcloud-hpb.secrets“ abgespeichert.













