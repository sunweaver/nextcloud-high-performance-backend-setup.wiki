## Installation

Seite muss überarbeitet werden (Ports und Links im Script haben sich geändert)

Sie laden die Datei des Installationscripts mit _„wget“_ in ein Verzeichnis auf Ihrem Server herunter und entpacken diese dort:<br>
`wget https://github.com/sunweaver/nextcloud-high-performance-backend-setup/archive/refs/tags/1.2.zip`<br>
`unzip nextcloud-high-performance-backend-setup-1.2.zip`

Danach wechseln Sie in den Ordner:<br>
`cd nextcloud-high-performance-backend-setup-1.2`

Mit `ls -lh` sollten Sie folgende Ansicht erhalten:<br>

![01hpbsetup](https://user-images.githubusercontent.com/109531545/205351356-890d3883-df9f-4c8b-ba0d-6fbc96d3ee95.png)


Starten Sie die Installation mit dem Befehl<br>
`./setup-nextcloud-hpb.sh`

Jetzt öffnet sich das erste Auswahlmenü, in dem Sie wählen können, ob Sie den Talk-Server und Collabora Office installieren wollen oder jeweils nur das eine oder andere. Dies kann in größeren Umgebungen Sinn machen. Wir empfehlen hier erstmal beides auf einem Server zu installieren<br>

![02hpbsetup](https://user-images.githubusercontent.com/109531545/205351477-c24379c9-07e4-43d5-ad5b-389452689723.png)

<br>
In folgenden Dialog müssen Sie die URLs der Nextcloud-Instanzen eingeben, die später auf den Server zugreifen dürfen. Wenn Sie mehreren Nextclouds den Zugriff ermöglichen wollen, trennen Sie bitte die Domains per Komma wie hier im Dialog dargestellt.<br>
In unserem Bsp. hier sind das die Domains _„nextcloud.domain01.org, nextcloud.domain02.org“_:<br>

![03hpbsetup](https://user-images.githubusercontent.com/109531545/205351639-410b5bec-b050-4938-b592-32871f61e25c.png)

Im folgenden Dialog müssen Sie die Domain des Servers eingeben, auf dem das Script aufgeführt wird. Für diese Domain wird dann später von dem Script ein Lets Encrypt-Zertifikat erstellt, damit die ganze Kommunikation zwischen Nextcloud und dem Server verschlüsselt abläuft.<br>
In unserem Bsp. hier ist das die Domain _„dc_talk.examleserver.de“_:<br>

![04hpbsetup](https://user-images.githubusercontent.com/109531545/205351795-e78f4019-cdda-404e-af60-6d090fcf77aa.png)

Hier gibt einem das Script die Möglichkeit den Speicherort für die jetzt erzeugten Keys selbst nochmal anzupassen. Standarmäßig wird die Datei in dem Scriptverzeichnis als _„nextcloud-hpb.secrets“_ angelegt.<br>

![05hpbsetup](https://user-images.githubusercontent.com/109531545/205352605-8cbf04cb-36e3-41f4-91b9-bb2ddd770c1a.png)


Hier können Sie Ihre E-Mail-Adresse sowie einen Mailserver eingebe,n damit der Server ihnen auch Statusinformationen zusenden kann. Bitte geben Sie folgende Daten ein, damit auf dem Server der passende Smarthost in Dovecot konfiguriert werden kann:<br>
- E-Mail-Adresse
- Mailserver
- Benutzername
- Passwort 

![06hpbsetup](https://user-images.githubusercontent.com/109531545/205352762-b47b3e14-95b5-46df-ace8-e4644f7ed673.png)

![07hpbsetup](https://user-images.githubusercontent.com/109531545/205352952-bfb3a480-f1f6-4024-aaf4-e8592bef1118.png)

![08hpbsetup](https://user-images.githubusercontent.com/109531545/205352985-197f0a52-e4c0-41f3-b7d3-bf908001a9da.png)

![09hpbsetup](https://user-images.githubusercontent.com/109531545/205353015-f04a2c6b-7d68-4383-bd9e-55a44298ecd5.png)

![10hpbsetup](https://user-images.githubusercontent.com/109531545/205353164-a2fd3ebf-6455-438f-9333-468999c72ae9.png)





Im folgenden Dialog bestätigen Sie bitte das Let's Encrypt-Zertifikat. Dies ist nötig, damit Ihre Nextcloud-Instanz und der Server verschlüsselt kommunizieren können:<br>
<img width="495" alt="07" src="https://user-images.githubusercontent.com/109531545/182040514-13f09fc2-a795-4805-b688-1064de67ff18.PNG">

Im folgenden Dialog können Sie den SSH-Zugang deaktivieren. Standardmäßig würden wir empfehlen ihn nicht zu deaktivieren. Wenn man aber den Server noch besser absichern will, kann man den SSH-Zugriff hier einfach abschalten:<br>
<img width="495" alt="08" src="https://user-images.githubusercontent.com/109531545/182040542-f8554d5d-9ab7-4c1d-9039-7eeea274d010.PNG">

Jetzt läuft das Script durch, konfiguriert und installiert alles automatisch. Sie erhalten wenn alles durchgelaufen ist eine Zusammenfassung mit allen Daten, die Sie für die Nextcloud-Konfiguration benötigen. Diese Konfiguration ist auch in dem Skript-Ordner unter _„nextcloud-hpb.secrets“_ abgespeichert.

![09](https://user-images.githubusercontent.com/109531545/183246778-bb3d977c-4136-4c34-a284-b0193b843b61.png)

## Ausgabe

Als Ausgabe bekommen Sie alle Keys und URLs die Sie für die Nextcloud-Erweiterung brauchen. Hier sehen Sie eine Beispiel-Ausgabe, die auch in der Datei _„nextcloud-hpb.secrets“_ in dem Install-Ordner abgespeichert wurde. Diese Daten tragen Sie in Ihrer Nextcloud unter Einstellungen im Talk- und Nextcloud Office-Modul ein. Kopieren Sie sich die Ausgabe des Scripts da Sie die Daten jetzt in die [Nextcloud eingeben müssen!](https://github.com/sunweaver/nextcloud-high-performance-backend-setup/wiki/03-Nextcloud-Einstellung)

![10](https://user-images.githubusercontent.com/109531545/183246795-9e0978dd-3d51-49e7-9a8b-7c29d7edc328.png)



Die Keys und URLs tragen Sie bitte in die Nextcloud ein. Die passende Anleitung finden Sie [hier](https://github.com/sunweaver/nextcloud-high-performance-backend-setup/wiki/03-Nextcloud-Einstellung)



