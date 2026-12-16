# Produktionsnaher Stratum V2 Stack

Diese Deployment-Dateien beschreiben die vier laufenden Server-Container: Pool,
Job Declarator Client (JDC), Translator und Web-UI. Die Flotte umfasst laut Betreiberangabe mehr als 100 Worker. Miner/Worker sind
keine Docker-Container dieses Server-Stacks; ihre individuellen Identitäten
und Geräteinventare werden hier nicht veröffentlicht.

## Aktive Auszahlungsziele

Die beiden aktiven Miningpfade haben unterschiedliche Auszahlungsziele:

- Pool (`POOL__COINBASE_REWARD_SCRIPT`): `bc1qydznwxrx2ylnmnkzlkt2en2c9gp6v2n04g0h4n`
- JDC-Solo-Mining (UI-Zustand `data.jdc.coinbase_reward_address`): `bc1qzr7d07yaeg5hw95h5hsvqztzcc0jjqtskr29mr`

Das ist der am 2026-12-16 aus den laufenden Konfigurationen gelesene Stand.
Die Adressen werden hier auf ausdrücklichen Wunsch veröffentlicht. Die Pfade
bleiben getrennt: Änderungen an einem Pfad ändern den anderen nicht automatisch.

## Dienste und Endpunkte

| Container | Image | Host-Port | Zweck |
| --- | --- | --- | --- |
| `pool_sv2` | `stratumv2/pool_sv2:main` | 3333, 3334 | SV2 Pool und JDS |
| `sv2-jdc` | `stratumv2/jd_client_sv2:main` | 34265, 9091 | Solo-Mining/JDC und Monitoring |
| `sv2-translator` | `stratumv2/translator_sv2:main` | 34255, 9092 | SV1-zu-SV2 Translator und Monitoring |
| `sv2-ui` | konfigurierbares UI-Image | 8081 -> 8080 | Setup und Monitoring UI |

Pool-Metriken auf Port 9090 binden an localhost. Die UI bindet in einer neuen
Installation standardmäßig an localhost; verwende bei Bedarf nur eine
vertrauenswürdige LAN-Adresse. Die laufende UI bindet an die LAN-Schnittstelle.
JDC- und Translator-Monitoring-Ports sind wie im Live-Stack am Host publiziert.

## Konfigurationsgrenzen

- Pool-Runtime-Variablen kommen aus der privaten `docker_env`-Datei.
- JDC und Translator lesen `jdc.toml` / `translator.toml` aus dem externen
  Docker-Volume `sv2-config`; der UI-Zustand liegt in einem Host-Verzeichnis.
- Der Docker-Socket ist für die Container-Orchestrierung in die UI eingebunden.
- Der Bitcoin-Core-IPC-Socket ist read-only in Pool und JDC eingebunden. Die
  Anwendungen verwenden IPC über `node.sock`; `BITCOIN_RPC_*` ersetzt das nicht.
- Authority-Private-Keys, UI-Zugangsdaten/Zustand, LAN-Telemetrie-CIDRs,
  Host-Pfade, RPC-Zugangsdaten und Worker-/Gerätelisten sind ausgeschlossen.
  Produktions-TOML, UI-State und `docker_env` niemals ins Repository kopieren.
- Das aktuelle angepasste UI-Image ist lokal gebaut und nicht hier enthalten.
  `SV2_UI_IMAGE` kann auf ein verfügbares Image gesetzt werden; das upstream
  Standard-Image enthält lokale Telemetrie-Patches nicht.

## Deployment auf einem Host

1. `.env.example` nach `.env` kopieren und lokale Pfade/Netzwerke setzen.
2. `docker_env.example` nach `docker_env` kopieren (`chmod 600 docker_env`) und
   das Pool-Authority-Schlüsselpaar aus einer sicheren Quelle ergänzen.
3. Externe Docker-Netzwerke und `sv2-config`-Volume bereitstellen. JDC-/
   Translator-TOML und UI-State über den unterstützten UI-Setup-Pfad einrichten;
   diese Runtime-Dateien nicht committen.
4. Gerenderte Konfiguration prüfen: `docker compose --env-file .env config -q`.
5. Erst starten, wenn IPC-Socket, externe Netzwerke/Volume und private Runtime-
   Konfiguration bereitstehen. Dieses Repository startet den Produktiv-Stack nicht.

TOML- und UI-State-Dateien sind runtime-eigene Konfiguration. Sichere und
ändere ihre Live-Werte über den unterstützten UI-Pfad, nicht durch Rekonstruktion
aus dieser Dokumentation.
