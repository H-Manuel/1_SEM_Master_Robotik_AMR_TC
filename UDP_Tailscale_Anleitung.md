# Anleitung: TwinCAT 3 UDP-Kommunikation über Tailscale

Kurz-Checkliste für das Projekt `C:\Users\Manuel\Documents\TcXaeShell\Tailscale_Communication_UDP` (TwinCAT `3.1.4026.28`).

---

## 1. Voraussetzungen & Netzwerk (auf jedem Test-PC)

- **Tailscale:** Alle Test-PCs sind im selben Tailnet angemeldet (`tailscale ip -4` notieren).
- **Lizenzen & Dienste:**
  - **`TF6310` (TwinCAT 3 TCP/IP)-Lizenz nötig** (für `Tc2_TcpIp` / `FB_SocketUdpCreate`, `FB_SocketUdpSendTo`, `FB_SocketUdpReceiveFrom`) sowie die normale PLC-Lizenz (`TC1200` bzw. 7-Tage-Testlizenz).
  - Der **TwinCAT TCP/IP Server**-Dienst muss laufen (`Get-Service *Tcp*, *TF6310*` → Status `Running`, Starttyp `Automatic`).
- **Windows-Firewall (UDP `5000`):** In PowerShell **als Administrator** auf jedem PC ausführen:
  ```powershell
  New-NetFirewallRule -DisplayName "TwinCAT UDP (Tailscale)" -Direction Inbound -Protocol UDP -LocalPort 5000 -Action Allow -Profile Any
  ```
- **Erreichbarkeit & Port prüfen:**
  - Tailscale-Verbindung prüfen (da `Test-NetConnection -Port` nur TCP testet):
    ```powershell
    tailscale ping <Tailscale-IP-des-anderen-PCs>
    ```
  - Prüfen, ob TwinCAT auf dem Ziel-/eigenen PC wirklich auf UDP-Port `5000` lauscht (sobald die SPS läuft):
    ```powershell
    Get-NetUDPEndpoint -LocalPort 5000
    ```

---

## 2. Routing & Adressierung (Unterschied zu ADS)

- **Keine statischen ADS-Routen / `StaticRoutes.xml` nötig:** Die SPSen kommunizieren direkt per **UDP-Unicast** auf Port `5000` (`GVL_Sync.cUDP_PORT`).
- **Keine Broadcasts über Tailscale:** Da Tailscale keinen Layer-2-Broadcast weiterleitet, sendet `FB_UdpSync` das 70-Byte-Datenpaket gezielt einzeln an jede eingetragene Tailscale-IP in `GVL_Sync.aPeerIp`.
- `FB_UdpSync` bindet lokal auf `0.0.0.0:5000`, nimmt dadurch Pakete über das Tailscale-Interface entgegen und prüft beim Empfang auf das Magic-Header-Wort `'UDP1'` (`16#55445031`), Paketlänge `70` Bytes sowie `nSenderId <> nLocalId`.

---

## 3. Änderungen im SPS-Code (`Tailscale_Communication_UDP`)

### `SPS\GVLs\GVL_Sync.TcGVL`
- **`nLocalId` pro PC eindeutig setzen:**
  - PC 1: `nLocalId := 1;`
  - PC 2: `nLocalId := 2;`
  - PC 3: `nLocalId := 3;`
- **`aPeerIp` anpassen:**
  - Echte Tailscale-IPs (`100.x.y.z`) der beteiligten PCs eintragen (keine lokalen `192.168...`-IPs).
  - **Bei Test mit weniger als 3 PCs:** Nicht vorhandene Peers auf Leerstring `''` setzen, dann überspringt `FB_UdpSync` diesen Peer beim Senden:
    ```iecst
    aPeerIp : ARRAY[1..cMAX_PLCS] OF T_IPv4Addr := [
        '<Tailscale-IP-PC1>',
        '<Tailscale-IP-PC2>',
        ''                    (* SPS 3 aktuell nicht vorhanden -> wird uebersprungen *)
    ];
    ```
- *(Optional)* Falls Port `5000` auf einem PC bereits anderweitig belegt ist, `cUDP_PORT` auf allen 3 SPSen einheitlich ändern (z. B. `5001`) und die Firewall-Regel anpassen.

### `SPS\POUs\MAIN.TcPOU`
- Jede SPS schreibt nur in ihren eigenen Slot (`GVL_Sync.aBool[GVL_Sync.nLocalId, ...]`, `GVL_Sync.aInt[GVL_Sync.nLocalId, ...]`).
- `fbSync(...)` zyklisch aufrufen (`tSendInterval := T#200ms`, `tPeerTimeout := T#3s`).
- Remote-Signale immer mit `GVL_Sync.abOnline[i]` absichern; beim 2-PC-Test ggf. die gelesenen Indizes in `MAIN` auf `[1]` bzw. `[2]` anpassen.

---

## 4. Aktivieren & Fehlerdiagnose

1. Auf allen PCs **Activate Configuration** ausführen (wichtig, damit der `TF6310` TCP/IP-Server mit der Konfiguration aktiv ist).
2. TwinCAT in den **Run Mode** (grün) schalten, SPS einloggen und starten (**F5**).
3. Im Online-Monitoring prüfen: `fbSync.bReady` wird `TRUE`, `fbSync.bError` bleibt `FALSE`, `GVL_Sync.abOnline[...]` wird `TRUE` und die Werte in `GVL_Sync.aBool` / `GVL_Sync.aInt` aktualisieren sich.

### Typische Fehlerbilder & Diagnose
- **`fbSync.bReady = FALSE` und `fbSync.bError = TRUE` (`fbSync.nErrId <> 0`):**
  - Fehler kommt von `FB_SocketUdpCreate` (wird alle `2 s` automatisch neu versucht).
  - Häufigste Ursachen: `TF6310`-Lizenz fehlt/abgelaufen, TwinCAT TCP/IP Server-Dienst läuft nicht oder UDP-Port `5000` ist bereits durch ein anderes Programm belegt.
- **`fbSync.bReady = TRUE`, aber `GVL_Sync.abOnline[i]` bleibt `FALSE`:**
  - Windows-Firewall blockiert UDP `5000` eingehend (auf **beiden** PCs prüfen).
  - Falsche Tailscale-IP in `GVL_Sync.aPeerIp` eingetragen oder Ziel-SPS nicht im Run Mode.
  - `nLocalId` auf zwei PCs identisch vergeben (Pakete mit `nSenderId = nLocalId` werden beim Empfang verworfen) oder `nLocalId` außerhalb `1..3`.
  - Meldung `'Tcp/Ip Server' (10201): Keine Lizenz vorhanden!` im TwinCAT-Log → Testlizenz für `TF6310` aktivieren.
