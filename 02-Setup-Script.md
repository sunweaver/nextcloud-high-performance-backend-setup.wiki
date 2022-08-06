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
In unserem Bsp. hier sind das die Domains _„nextcloud.example01.org, nextcloud.example02.org“_:<br>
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



Als Ausgabe bekommen Sie alle Keys und URLs die Sie für die Nextcloud-Erweiterung brauchen. Hier sehen Sie eine Beispiel-Ausgabe, die auch in der Datei _„nextcloud-hpb.secrets“_ in dem Install-Ordner abgespeichert wurde. Diese Daten tragen Sie in Ihrer Nextcloud unter Einstellungen im Talk- und Nextcloud Office-Modul ein.

![10](https://user-images.githubusercontent.com/109531545/183246795-9e0978dd-3d51-49e7-9a8b-7c29d7edc328.png)


> The Collabora Online service got installed. To set it up, 
> log into all of your Nextcloud instances with an adminstrator account. 
> - nextcloud.example01.org
> - nextcloud.example02.org
>      
> Then install the Nextcloud Office app and navigate to 
> Settings -> Administration -> Nextcloud Office. 
> Now select 'Use your own server' and type in 'https://nc-workhorse.example.org. 
> Please note that you need to have a working HTTPS setup on your 
> Nextcloud server in order to get Nextcloud Office working. 
>
> The services coturn janus nats-server and nextcloud-signaling-spreed 
> got installed. To set it up, log into all of your Nextcloud 
> instances with an adminstrator account and install the Talk app. 
> Then navigate to Settings -> Administration -> Talk and put in the 
> settings down below. 
> - nextcloud.example01.org
> - nextcloud.example02.org
>
> <br>
> STUN server = nc-workhorse.example.org:1271 
>
> TURN server: 
>  - turn and turns
>  - turnserver+port: nc-workhorse.example.org:1271 
>  - secret: c607be95a92bea6832298ae991b92f5f943fd346a189f7eb7da82c356b8d073a 
>  - udp & tcp
>
> High-performance backend: 
>  ↳wws://nc-workhorse.example.org/standalone-signaling
>  - nextcloud.example01.org -> 52523fa7a7088da7ef8e804cb8acbc6d 
>  - nextcloud.example02.org -> 883eba7cb3670352dcf51e743a6b3356 
>
>
> SSL certificate we're installed successfully and get refreshed 
> automatically by Certbot. 
> Notifications regarding SSL-Certificates get sent to: 
>  - [john@example.org](mailto:john@example.org)
>
>
> Nginx got installed which acts as a reverse proxy for your selected 
> services.No extra configuration needed. 
>
>
>
> Thanks for using this script :-)

 Die Keys und URLs tragen Sie bitte in die Nextcloud ein. Die passende Anleitung finden Sie [hier](https://github.com/sunweaver/nextcloud-high-performance-backend-setup/wiki/03-Nextcloud-Einstellung)