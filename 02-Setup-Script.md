## Installation

Sie laden die Datei des Installationscripts mit _„wget“_ in ein Verzeichnis auf Ihrem Server herunter und entpacken diese dort:<br>
`wget https://github.com/sunweaver/nextcloud-high-performance-backend-setup/archive/refs/heads/main.zip`<br>
`unzip nextcloud-high-performance-backend-setup-dev.zip`

Danach wechseln Sie in den Ordner:<br>
`cd nextcloud-high-performance-backend-setup`

Mit `ls -lh` sollten Sie folgende Ansicht erhalten:<br>

<img width="495" alt="01" src="https://user-images.githubusercontent.com/109531545/182040110-035209ea-5766-4699-94aa-26739e5b2fac.PNG">


Starten Sie die Installation mit dem Befehl<br>
`./setup-nextcloud-hpb.sh`

Jetzt öffnet sich das erste Auswahlmenü, in dem Sie wählen können, ob Sie den Talk-Server und Collabora Office installieren wollen oder jeweils nur das eine oder andere. Dies kann in größeren Umgebungen Sinn machen. Wir empfehlen hier erstmal beides auf einem Server zu installieren<br>

<img width="495" alt="02" src="https://user-images.githubusercontent.com/109531545/183246730-aa92a07a-006d-43f0-9024-67ebe56a12e6.PNG">

<br>
<br>
In folgenden Dialog müssen Sie die URLs der Nextcloud-Instanzen eingeben, die später auf den Server zugreifen dürfen. Wenn Sie mehreren Nextclouds den Zugriff ermöglichen wollen, trennen Sie bitte die Domains per Komma wie hier im Dialog dargestellt.<br>
In unserem Bsp. hier sind das die Domains _„nextcloud.domain01.org, nextcloud.domain02.org“_:<br>
<img width="495" alt="03" src="https://user-images.githubusercontent.com/109531545/182040353-fa6f92c3-a521-4d51-ba11-728ec671fc35.PNG">

Im folgenden Dialog müssen Sie die Domain des Servers eingeben, auf dem das Script aufgeführt wird. Für diese Domain wird dann später von dem Script ein Lets Encrypt-Zertifikat erstellt, damit die ganze Kommunikation zwischen Nextcloud und dem Server verschlüsselt abläuft.<br>
In unserem Bsp. hier ist das die Domain _„dc_talk.examleserver.de“_:<br>
<img width="495" alt="04" src="https://user-images.githubusercontent.com/109531545/182040413-d94ec01c-d716-4a47-a55d-532f5e80baf2.PNG">

Hier gibt einem das Script die Möglichkeit den Speicherort für die jetzt erzeugten Keys selbst nochmal anzupassen. Standarmäßig wird die Datei in dem Scriptverzeichnis als _„nextcloud-hpb.secrets“_ angelegt.<br>
<img width="495" alt="05" src="https://user-images.githubusercontent.com/109531545/182040434-a8cc3019-d072-4534-b009-8cc9aa46a452.PNG">

Hier können Sie Ihre E-Mail-Adresse sowie einen Mailserver eingebe,n damit der Server ihnen auch Statusinformationen zusenden kann. Bitte geben Sie folgende Daten ein, damit auf dem Server der passende Smarthost in Dovecot konfiguriert werden kann:<br>
- E-Mail-Adresse
- Mailserver (in Arbeit)
- Benutzername (in Arbeit)
- Passwort (in Arbeit)
<img width="495" alt="06" src="https://user-images.githubusercontent.com/109531545/182040472-a6111ebe-1c6f-4183-a075-1ef914a32dac.PNG">

Im folgenden Dialog bestätigen Sie bitte das Let's Encrypt-Zertifikat. Dies ist nötig, damit Ihre Nextcloud-Instanz und der Server verschlüsselt kommunizieren können:<br>
<img width="495" alt="07" src="https://user-images.githubusercontent.com/109531545/182040514-13f09fc2-a795-4805-b688-1064de67ff18.PNG">

Im folgenden Dialog können Sie den SSH-Zugang deaktivieren. Standardmäßig würden wir empfehlen ihn nicht zu deaktivieren. Wenn man aber den Server noch besser absichern will, kann man den SSH-Zugriff hier einfach abschalten:<br>
<img width="495" alt="08" src="https://user-images.githubusercontent.com/109531545/182040542-f8554d5d-9ab7-4c1d-9039-7eeea274d010.PNG">

Jetzt läuft das Script durch, konfiguriert und installiert alles automatisch. Sie erhalten wenn alles durchgelaufen ist eine Zusammenfassung mit allen Daten, die Sie für die Nextcloud-Konfiguration benötigen. Diese Konfiguration ist auch in dem Skript-Ordner unter _„nextcloud-hpb.secrets“_ abgespeichert.

![09](https://user-images.githubusercontent.com/109531545/183246778-bb3d977c-4136-4c34-a284-b0193b843b61.png)



Als Ausgabe bekommen Sie alle Keys und URLs die Sie für die Nextcloud-Erweiterung brauchen. Hier sehen Sie eine Beispiel-Ausgabe, die auch in der Datei _„nextcloud-hpb.secrets“_ in dem Install-Ordner abgespeichert wurde. Diese Daten tragen Sie in Ihrer Nextcloud unter Einstellungen im Talk- und Nextcloud Office-Modul ein. Kopieren Sie sich die Ausgabe des Scripts da Sie die Daten jetzt in die [Nextcloud eingeben müssen!](https://github.com/sunweaver/nextcloud-high-performance-backend-setup/wiki/03-Nextcloud-Einstellung)

![10](https://user-images.githubusercontent.com/109531545/183246795-9e0978dd-3d51-49e7-9a8b-7c29d7edc328.png)



Die Keys und URLs tragen Sie bitte in die Nextcloud ein. Die passende Anleitung finden Sie [hier](https://github.com/sunweaver/nextcloud-high-performance-backend-setup/wiki/03-Nextcloud-Einstellung)

## Nextcloud Config

Collabora Office:
Eintragen der Url für den Collabroa Server. Im Bsp war das "nc-workhorse.example.org"

<img width="905" alt="office_install" src="https://user-images.githubusercontent.com/109531545/183247468-6829c163-0277-45da-80cc-35c4ee9b51b9.PNG">

Wählen Sei in der gleichen Seite noch aus ob Sie als vorgabe .odt oder .docx als Format bei Neuanlage von Dokumenten auswählen möchten. Wir würden Ihnen hier die Standard einstellung .odt empfehlen.

<img width="891" alt="office_install02" src="https://user-images.githubusercontent.com/109531545/183247721-746881c8-30fd-4b2d-b7f1-efa2c412cd54.PNG">



Talk und high Performance Backend

<img width="1026" alt="talk_config" src="https://user-images.githubusercontent.com/109531545/183247497-6a33ad24-097e-4c3a-8084-e187c34522e3.PNG">

