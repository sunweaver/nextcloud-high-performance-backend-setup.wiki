## Nextcloud Erweiterungen Talk und Office 
Als erstes müssen wir die beiden Apps für das Talk Modul sowie das Nexxtcloud Office in der Nextcloud installieren. Dafür gehen sie bitte oben rechts über Ihr Profilbild in den Bereich Apps. dort finden Sie unter App-Pakete unter Hub-Paket die beiden Apps die Sie hier aktivieren müssen. Danach finden Sie dann auch die passende Konfigurationseinstellungen im Adminstrations Berreich wie wir unten beschriebne haben.
 
![Talk_collabora_appstore](https://user-images.githubusercontent.com/109531545/205451700-f0384427-30cd-4f66-9f2b-c496f45ae7df.png)




## Talk und High Performance Backend
Wenn Sie die Daten in die Maske eingegeben haben, prüft die Seite die Einstellungen und zeigt Ihnen hinter dem Eingabekasten einen grünen Hacken, wenn der Server erreichbar und korrekt konfiguriert ist.

![config_talk01b](https://user-images.githubusercontent.com/109531545/205450428-95bbd550-960b-4d84-9b22-8f1e872876bc.png)


## Collabora Office

Als erstes müssen Sie aus dem Nextcloud Store das [Nextcloud Office Paket](https://apps.nextcloud.com/apps/richdocuments) installieren. Danach finden Sie im Einstelungsmenü den Punkt Office wo Sie dann die Url ihren Servers eintrage nmüssen.


Eintragen der Url für den Collabora-Server. Im Bsp war das "https://nc-workhorse.example.org/collabora"

![collarbora_01b](https://user-images.githubusercontent.com/109531545/205450440-1a2ddc32-9dc4-4bc6-8f3a-9b38c1633574.png)



Wählen Sie auf der gleichen Seite noch aus, ob Sie als Vorgabe ODF-Dateiformate (.odt, .odp, .ods, .odg) oder OOXML-Dateiformate (.docx, .pptx, .xlsx, (.odg)) als Format beim Erstellen von Dokumenten/Präsentationen/Tabellen/Diagrammen benutzen möchten. Wir würden Ihnen hier die Standardeinstellung (ODF) empfehlen.

Wopi Config:
In dem Feld kommen die IP-Adressen des CODE-Servers rein. Sie sollten hier die IPv4 & IPv6 Adressen Kommasepariert eingegeben.

![collarbora_02b](https://user-images.githubusercontent.com/109531545/205450443-2616c60b-44ea-43c3-999d-6874080811c9.png)



Hier können Sie eigene Schriften hochladen die Sie später in Collabora Office verwenden wollen. Die Mts-Corefonts mit Arial, Times u.s.w sind aber durch das Script schon vorinstalliert. Diese Funktion funktioniert erst ab Nextcloud Hub3 (NC 25)

![collarbora_03 okularb](https://user-images.githubusercontent.com/109531545/205450450-75aeeeb1-955e-407f-9f15-324045715208.png)













