# Anleitung: TwinCAT 3 ADS-Kommunikation über Tailscale

Kurz-Checkliste für das Projekt `C:\Users\Manuel\Documents\TcXaeShell\Tailscale_Communication_ADS` (TwinCAT `3.1.4026.28`).

---

## 1. Voraussetzungen & Netzwerk (auf jedem Test-PC)

- **Tailscale:** Alle Test-PCs sind im selben Tailnet angemeldet (`tailscale ip -4` notieren).
- **Lizenzen:**
  - **Keine `TF6310` (TCP/IP)-Lizenz nötig** (`ADSWRITE` nutzt `Tc2_System` / den eingebauten ADS-Router).
  - Nur die normale PLC-Lizenz (`TC1200` bzw. 7-Tage-Testlizenz) wird benötigt.
  - *Falls `TF6310` früher installiert war:* Die Meldung `'Tcp/Ip Server' (10201): Keine Lizenz vorhanden!` blockiert ADS nicht; falls sie stört, den TCP/IP-Server-Dienst (`Get-Service *Tcp*, *TF6310*`) stoppen und auf *Manuell* stellen.
- **Windows-Firewall (TCP `48898`):** In PowerShell **als Administrator** auf jedem PC ausführen:
  ```powershell
  New-NetFirewallRule -DisplayName "TwinCAT ADS (Tailscale)" -Direction Inbound -Protocol TCP -LocalPort 48898 -Action Allow -Profile Any
  ```
- **Erreichbarkeit prüfen:**
  ```powershell
  Test-NetConnection <Tailscale-IP-des-anderen-PCs> -Port 48898
  ```
  *(Bei Erfolg: `TcpTestSucceeded : True`, sobald TwinCAT auf dem Ziel-PC läuft.)*

---

## 2. AMS NetID & Statische ADS-Routen (TwinCAT 3.1.4026)

Da Broadcast-Suche über Tailscale nicht funktioniert, müssen die Routen **auf jedem PC gegenseitig und statisch** eingetragen werden:

- **Eigene AMS NetID prüfen:**
  - TwinCAT Tray-Icon → *Router → Change AMS NetID...* (bei Änderung TwinCAT/Router neu starten).
- **Route ohne Passwort-Probleme anlegen:**
  - *Hinweis:* Remote-Login im *Add Route*-Dialog führt bei Windows-Konten oft zu *„Reading/writing not permitted“*.
  - Im *Add Route*-Dialog **Remote Route = `None`** wählen (auf jedem PC lokal für die anderen PCs eintragen) **oder** direkt in der `StaticRoutes.xml` pflegen.
- **Speicherort der `StaticRoutes.xml` unter TwinCAT `3.1.4026`:**
  - `C:\ProgramData\Beckhoff\TwinCAT\3.1\Runtimes\UmRT_Default\3.1\Target\StaticRoutes.xml`
- **Worauf bei jedem `<Route>`-Eintrag zu achten ist:**
  - **Bidirektional (kein `Unidirectional="true"`!):** Haken bei *Unidirectional* darf **nicht** gesetzt sein, in XML `<Flags>64</Flags>` verwenden (nicht `160`).
  - **`<Address>`:** Exakte **Tailscale-IP** (`100.x.y.z`) des Ziel-PCs (keine lokale `192.168...`-IP).
  - **`<NetId>`:** Exakte **AMS NetID** des Ziel-PCs.
  - **`<RemoteConnections>`:** Darf **kein** `SecureOnly="True"` enthalten.
  - **Beispiel:**
    ```xml
    <Route>
        <Name>TestPC2</Name>
        <Address>100.x.y.z</Address>
        <NetId>100.x.y.z.1.1</NetId>
        <Type>TCP_IP</Type>
        <Flags>64</Flags>
    </Route>
    ```
- **Nach jeder Änderung an `StaticRoutes.xml`:** TwinCAT-Router bzw. TwinCAT auf dem jeweiligen PC neu starten.

---

## 3. Änderungen im SPS-Code (`Tailscale_Communication_ADS`)

### `SPS\GVLs\GVL_Sync.TcGVL`
- **`nLocalId` pro PC eindeutig setzen:**
  - PC 1: `nLocalId := 1;`
  - PC 2: `nLocalId := 2;`
  - PC 3: `nLocalId := 3;`
- **`aPeerNetId` anpassen:**
  - Echte AMS NetIDs der beteiligten PCs eintragen.
  - **Wichtig bei Test mit weniger als 3 PCs:** Nicht vorhandene Peers auf Leerstring `''` setzen (sonst wirft `FB_AdsSync` alle 200 ms Error `7`):
    ```iecst
    aPeerNetId : ARRAY[1..cMAX_PLCS] OF T_AmsNetId := [
        '<AMS-NetID-PC1>',
        '<AMS-NetID-PC2>',
        ''                 (* SPS 3 aktuell nicht vorhanden -> wird uebersprungen *)
    ];
    ```

### `SPS\POUs\MAIN.TcPOU`
- Jede SPS schreibt nur in ihren eigenen Slot (`GVL_Sync.aBool[GVL_Sync.nLocalId, ...]`, `GVL_Sync.aInt[GVL_Sync.nLocalId, ...]`).
- `fbSync(...)` zyklisch aufrufen.
- Remote-Signale immer mit `GVL_Sync.abOnline[i]` absichern; beim 2-PC-Test ggf. die gelesenen Indizes in `MAIN` auf `[1]` bzw. `[2]` anpassen.

---

## 4. Aktivieren & Fehlerdiagnose

1. Auf allen PCs einmal explizit **Activate Configuration** ausführen (überschreibt ggf. alte `TF6310`-Boot-Konfigurationen).
2. TwinCAT in den **Run Mode** (grün) schalten, SPS einloggen und starten (**F5**).
3. Im Online-Monitoring prüfen: `GVL_Sync.abOnline[...]` wird `TRUE`, `GVL_Sync.aHb[...]` zählt hoch, `fbSync.bError` bleibt `FALSE`.

### Wichtigste `fbSync.nErrId`-Fehlercodes
- **`7` (`Target machine not found`):** Route fehlt, Router nach `StaticRoutes.xml`-Änderung nicht neu gestartet oder ungenutzter Peer in `aPeerNetId` nicht auf `''` gesetzt.
- **`1827` (`ADSERR_DEVICE_ACCESSDENIED`):** Route steht auf `Unidirectional="true"` / falsches Flag (`160` statt `64`), Rückroute auf dem Ziel-PC fehlt/stimmt nicht, oder `SecureOnly="True"` ist aktiv.
- **`6` / `1861` (`Target port not found` / `Timeout`):** Ziel-SPS läuft nicht (Port `851`) oder Firewall blockiert TCP `48898`.
