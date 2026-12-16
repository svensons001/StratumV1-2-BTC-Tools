<!-- SPDX-License-Identifier: MIT; Copyright (c) 2026 Sven Hotzkow -->

# Produktionsnaher Stratum V2 Stack

## Lizenzumfang

Die von Sven Hotzkow erstellten Deployment-Dateien in diesem Verzeichnis stehen
unter der MIT-Lizenz aus [`LICENSE-MIT`](LICENSE-MIT). Die Root-Lizenzdateien
(`LICENSE.md`, `LICENSE-MIT`, `LICENSE-APACHE`) wurden aus dem Forgejo-Quellstand
`8ce503b5a9be8a2be5540744532392b8bb6f3c2d` des Forgejo-Projekts
`svensons/StratumV1-2-BTC-Tools` übernommen. Die Git-Blob-IDs dieser Referenz
sind: `LICENSE.md` `c3f44cabda20f1754eadb77366dfc0d5e1454ea9`, `LICENSE-MIT`
`9d982a4d63256f23b8cc0854024d134e1140f4f3` und `LICENSE-APACHE`
`261eeb9e9f8b2b4b0d119366dda99c6fd7d35c64`. Dieser Snapshot enthält keine
Upstream-Implementierungsquellen. Die MIT-Lizenz dieses
Deployment-Verzeichnisses lizenziert keine Container-Images, Upstream-Binaries
oder sonstige Drittanbieter-Komponenten; dafür gelten deren jeweilige Lizenzen.

Dieses Deployment stellt die vier Server-Container des beobachteten Stacks bereit:
Pool, Job Declarator Client (JDC), Translator und Web-UI. Miner/Worker sind überwiegend externe Clients und werden nicht als Docker-Container gezählt. Im bestehenden Setup nutzt zusätzlich ein Docker-Container den Pool-Endpunkt direkt auf Port `3333`; dieser direkte Pool-Pfad ist vom JDC-Solo-Endpunkt auf Port `34265` getrennt. Der konkrete Client-Container und sein interner Netzwerkpfad sind in diesem Deployment-Snapshot nicht separat beschrieben. Compose definiert
keine Workerzahl, kein Worker-Inventar und keine feste Replica-Zahl.

## Workerzahl und Kapazität

Compose setzt keine feste Workerzahl und keine Worker-Replica-Zahl. Ob diese
Konfiguration tatsächlich **mehr als 100 gleichzeitig verbundene Worker**
trägt, ist nicht durch einen Lasttest belegt und bleibt unbestätigt. Eine
`workers: 100`- oder ähnliche Compose-Grenze gibt es nicht; daraus folgt aber
keine Leistungszusage. Eine mathematisch unbegrenzte Zahl ist ebenfalls nicht
möglich: Die Software und die verfügbaren Host-Ressourcen haben eigene
Grenzen. Dieser Deployment-Snapshot enthält keine SV2-Implementierungsquellen;
interne Allokatorgrenzen und Laufzeitverhalten müssen deshalb für die jeweils
verwendeten Image-Versionen separat geprüft werden. Die reale Kapazität hängt
von RAM, CPU, offenen Dateideskriptoren, Netzwerk und Miner-Sharelast ab und ist
hier nicht gemessen. Für Monitoring und eindeutige Zuordnung sollte jeder Miner
einen eigenen Worker-Namen verwenden.

## Mining-Endpunkte

Host ist die LAN-Adresse des Docker-Servers. Compose veröffentlicht die
Mining-Ports standardmäßig auf allen Host-Interfaces; Compose erzwingt selbst
keine Quellnetz-Begrenzung. Die Host-Firewall oder Security Group muss Zugriffe
auf die Netze begrenzen, aus denen Miner tatsächlich verbinden dürfen. Öffne
die Ports nicht unbeabsichtigt ins öffentliche Internet. Erlaube diese Ports
nur aus den Netzen, in denen Miner stehen:

| Miner / Dienst | Host-Port | Zielcontainer |
| --- | ---: | --- |
| Direkte SV2-Pool-Worker | 3333 | `pool_sv2` |
| Pool Job Declaration Server | 3334 | `pool_sv2` |
| Direkte SV2-/Solo-Worker | 34265 | `sv2-jdc` |
| SV1-Miner über den Translator | 34255 | `sv2-translator` |
| UI | 8081 -> 8080 | `sv2-ui` |

Die drei Monitoring-Endpunkte 9090/9091/9092 sind standardmäßig nur am
Docker-Host auf `127.0.0.1` erreichbar. Die UI bindet ebenfalls standardmäßig
an Loopback. Wenn die UI im LAN gebraucht wird, setze `SV2_UI_BIND_IP` in
`.env` auf die konkrete vertrauenswürdige Host-LAN-Adresse; verwende nicht
`0.0.0.0` oder einen öffentlichen Reverse Proxy ohne zusätzliche Authentifizierung.

Die Pool- und JDC-Auszahlungsziele sind getrennte Miningpfade und wurden aus dem
Live-Stand vom 2026-12-16 übernommen:

- Pool: `bc1qydznwxrx2ylnmnkzlkt2en2c9gp6v2n04g0h4n`
- JDC-Solo: `bc1qzr7d07yaeg5hw95h5hsvqztzcc0jjqtskr29mr`

Änderungen an einem Ziel ändern das andere nicht. Die Werte sind öffentliche
Payout-Adressen, keine Wallet-Schlüssel.

## Voraussetzungen

- Docker Engine und Docker Compose v2.
- Bitcoin Core auf demselben Host mit passendem Mainnet-IPC-Socket
  `node.sock`; Pool und JDC mounten ihn read-only. Die UI erhält zusätzlich
  einen read-only Mount des ganzen Bitcoin-Data-Verzeichnisses. Read-only
  verhindert Schreibzugriffe, nicht das Auslesen: Wallet-Dateien oder RPC-
  Cookie-Zugangsdaten in diesem Verzeichnis wären für die UI lesbar. Verwende
  dafür einen dedizierten Node-Datadir ohne Wallet-Material und behandle UI-
  Zugriff als vertraulichen Admin-Zugriff.
- Der Betreiber besitzt das passende SV2-Authority-Schlüsselpaar. Der
  Secret-Key ist nicht im Repository und muss aus einer sicheren privaten
  Quelle kommen.
- Externe Docker-Netze `sv2_apps` und `sv2-network`, plus ein persistentes
  Docker-Volume `sv2-config` für die UI-erzeugten JDC-/Translator-TOML-Dateien.

## Erstbereitstellung

Alle Befehle in diesem Abschnitt im Verzeichnis `deployment/` ausführen.

1. Lokale Pfade und Bind-Adresse setzen:

   ```sh
   cp .env.example .env
   chmod 600 .env
   mkdir -p /absolute/path/to/protected/sv2-ui-config
   ```

   Bearbeite `.env`: `BITCOIN_HOST_DIR` muss das Host-Verzeichnis mit
   `.bitcoin/` sein; `BITCOIN_NODE_SOCKET_PATH` muss auf den tatsächlichen
   Socket zeigen. Der Pfad muss absolut sein.

2. Pool-Runtime-Datei aus der Vorlage erstellen und schützen:

   ```sh
   cp docker_env.example docker_env
   chmod 600 docker_env
   ```

   Setze `POOL__AUTHORITY_PUBLIC_KEY` und
   `POOL__AUTHORITY_SECRET_KEY` auf das vorhandene Authority-Schlüsselpaar.
   Keine Demo-Schlüssel verwenden. Die Pool-Payout-Adresse ist im Beispiel
   eingetragen; ändere sie nur, wenn der Betreiber ein anderes Ziel vorgibt.

3. Nur einmal pro frischem Docker-Host fehlende externe Ressourcen anlegen.
   Vorhandene Ressourcen bleiben erhalten:

   ```sh
   docker network inspect "${POOL_DOCKER_NETWORK:-sv2_apps}" >/dev/null 2>&1 || docker network create "${POOL_DOCKER_NETWORK:-sv2_apps}"
   docker network inspect "${MINER_DOCKER_NETWORK:-sv2-network}" >/dev/null 2>&1 || docker network create "${MINER_DOCKER_NETWORK:-sv2-network}"
   docker volume inspect "${SV2_CONFIG_VOLUME:-sv2-config}" >/dev/null 2>&1 || docker volume create "${SV2_CONFIG_VOLUME:-sv2-config}"
   ```

   In einer Shell werden die Werte aus `.env` nicht automatisch exportiert.
   Wenn du die Namen geändert hast, passe sie in diesen drei Befehlen
   entsprechend an.

4. Vorhandensein und Erreichbarkeit des Node-Sockets prüfen, danach nur die UI
   starten:

   ```sh
   test -S "$BITCOIN_NODE_SOCKET_PATH"
   docker compose --env-file .env config -q
   docker compose --env-file .env up -d sv2-ui
   ```

   Compose liest `.env` nicht in die Shell-Umgebung ein. Für den
   `test -S`-Befehl den konkreten Socketpfad verwenden oder die Variablen aus
   `.env` kontrolliert in der Shell exportieren.

5. Im UI-Setup Pool, JDC und Translator konfigurieren und die erzeugten Dateien
   im persistenten Volume `sv2-config` ablegen. JDC verwendet den IPC-Socket
   über `/root/.bitcoin/node.sock`; der Translator verbindet sich für den
   SV1-Pfad mit `sv2-jdc:34265`. Den dokumentierten JDC-Solo-Payout separat
   eintragen. Private TOML- und UI-State-Dateien nicht ins Repo kopieren.

6. Erst nachdem UI-Konfiguration, Authority-Keys und Bitcoin-Socket bereit
   sind, den vollständigen Vier-Container-Stack starten:

   ```sh
   docker compose --env-file .env config -q
   docker compose --env-file .env up -d
   docker compose --env-file .env ps
   ```

   Danach Logs je Dienst und die Mining-Ports aus einem Miner-Netz prüfen.
   Ein laufender Container allein belegt noch keine erfolgreiche Miner-
   Verbindung oder angenommene Shares.

## Konfigurations- und Sicherheitsgrenzen

- Die Image-Digests in Compose entsprechen den vier am 2026-12-16 laufenden
  Images. Du kannst sie über die `*_IMAGE`-Variablen bewusst überschreiben.
- `docker_env`, `.env`, Authority-Schlüssel, UI-State und produktive TOML
  bleiben lokal und sind in `.gitignore` ausgeschlossen.
- Pool-Monitoring ist auf Loopback gebunden. JDC-/Translator-Monitoring ist
  ebenfalls nur lokal veröffentlicht.
- Der Bitcoin-Core-IPC-Socket ist in Pool/JDC read-only gemountet. Die UI
  kann zusätzlich das gemountete Bitcoin-Datadir lesen; read-only schützt nicht
  vor Offenlegung von Wallet-Dateien oder RPC-Cookies.
- Das UI bindet standardmäßig an Loopback und erhält den Docker-Socket
  read-write. Das gibt dem UI-Prozess weitreichende Kontrolle über den
  Docker-Daemon und ist praktisch host-administrative Berechtigung. UI-Zugriff
  deshalb auf vertrauenswürdige Admins beschränken und nicht unauthentifiziert
  öffentlich exponieren. Bei Fernzugriff nur einen gesicherten Admin-Pfad
  (z. B. VPN/SSH mit Authentifizierung) verwenden.
- Die Mining-Ports sind für Verbindungen an allen Host-Interfaces veröffentlicht;
  nur die Host-Firewall/Security Group begrenzt Miner-Netze.
- Die individuellen Worker-IDs und Geräteinventare werden nicht veröffentlicht.
- Dieses Repo startet oder verändert beim Veröffentlichen keine laufenden
  Container.

<<<END_EXTERNAL_UNTRUSTED_CONTENT id="79e2f66970b7ccd9"