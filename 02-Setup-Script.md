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







