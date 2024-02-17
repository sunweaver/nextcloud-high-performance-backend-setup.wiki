Damit man einfach seiner server verwalten kann gibt es den Nextcloud Talk Server als Debian Paket. Wir versuchen das Paket immer zeitnah in  Debian Backports bereitzustellen:

Debian:<br>
https://packages.debian.org/source/bookworm-backports/nextcloud-spreed-signaling<br>

Sourcecode des _Spreed standalone signaling server_:<br>
https://github.com/strukturag/nextcloud-spreed-signaling<br>

Das Paket ist in folgende vier Teile aufgeteilt:<br>

**nextcloud-spreed-signaling**<br>
    Standalone signaling server for Nextcloud Talk<br>
**nextcloud-spreed-signaling-client**<br>
    Standalone signaling server for Nextcloud Talk - benchmarking client<br>
**nextcloud-spreed-signaling-common**<br>
    Standalone signaling server for Nextcloud Talk - common<br>
**nextcloud-spreed-signaling-proxy**<br>
    Standalone signaling server for Nextcloud Talk - proxy<br>

**Aufbau des Nextcloud Talk Clusters:**
![talk_server_clustering2](https://github.com/sunweaver/nextcloud-high-performance-backend-setup/assets/109531545/6fcfe9bb-2f1f-4d26-9283-245eb448ab56)




# Benchmark Test

Bei der Messung mit dem Paket nextcloud-spreed-signaling-client

Edit:
/etc/nextcloud-sprred-signaling/server.conf
[backend]
...

allowall = true
...

Restart Signaling:
root@testserver:~# service nextcloud-spreed-signaling restart

Komando anpassen:
root@testserver:~# nextcloud-spreed-signaling-client -addr localhost:8080 -config /etc/nextcloud-spreed-signaling/server.conf -maxClients 20

Doku Vorlage:
https://decatec.de/home-server/nextcloud-talk-mit-eigenem-signaling-server-high-performance-backend/#BenchmarkTest

