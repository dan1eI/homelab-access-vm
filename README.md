# Homelab: Segmentierter Remote-Access zu einer isolierten Windows-VM

**Status: ✅ Produktiv im Einsatz** – VPN-Verbindung, RDP-Session und die
Zielanwendung wurden erfolgreich mit einem externen Nutzer getestet.

Ein Praxisprojekt zum Aufbau einer selbst gehosteten Virtualisierungsumgebung mit
kontrolliertem, geringstmöglich privilegiertem Fernzugriff für einen externen Nutzer.

## Motivation

Ziel war es, einem externen Kollegen Zugriff auf eine einzelne Windows-Anwendung
(DeepCharts Desktop) zu geben, **ohne** ihm Zugriff auf das restliche Heimnetzwerk
oder den Hypervisor-Host zu gewähren. Das Projekt demonstriert praktisch das
Prinzip der **geringsten Rechtevergabe (Least Privilege)** auf Netzwerkebene.

## Architektur

```
Internet
   │
   │  UDP 51820 (WireGuard, Portforwarding)
   ▼
Vodafone EasyBox 805 (Router, DynDNS via DuckDNS)
   │
   ▼
Proxmox VE Host (Debian-basiert, HPE ProLiant DL380p Gen8)
   ├─ WireGuard-Server (wg0, Subnetz 10.10.10.0/24)
   │    └─ iptables-Regeln: nur TCP/3389 zu einer einzigen Ziel-IP erlaubt,
   │       alles andere im FORWARD-Chain wird gedroppt
   │
   └─ VM "DeepCharts" (Windows 11 Pro, feste IP via DHCP-Reservierung)
        └─ RDP (Port 3389), DeepCharts Desktop installiert
```

## Umgesetzte Komponenten

### 1. Hypervisor
- **Proxmox VE 9.2** auf HPE ProLiant DL380p Gen8 (bare metal)
- Kostenlose No-Subscription-Repositories konfiguriert (Enterprise- und
  Ceph-Repository deaktiviert, da kein Support-Abo vorhanden)
- Hardware-Diagnose über iLO 4 (Lüfterverhalten, Device Inventory, CPU-Erkennung)

### 2. Windows-VM
- UEFI/OVMF-BIOS mit vTPM 2.0 (Windows-11-Voraussetzung)
- VirtIO-SCSI-Controller und VirtIO-Netzwerkadapter für bessere Performance
  (Treiber-Einbindung während der Windows-Installation)
- Feste interne IP-Adresse per DHCP-Reservierung (MAC-Adress-Bindung im Router)

### 3. Netzwerk-Segmentierung mit WireGuard
- WireGuard-Server direkt auf dem Proxmox-Host (nicht in einer VM), um zentral
  administrierbar zu bleiben
- Eigenes VPN-Subnetz (`10.10.10.0/24`), getrennt vom internen LAN
- **iptables-Firewall-Regeln**, die den VPN-Peer ausschließlich auf einen
  einzigen Port einer einzigen internen IP zugreifen lassen:

```bash
# Nur RDP zur Ziel-VM erlauben
iptables -A FORWARD -i wg0 -d <VM-IP> -p tcp --dport 3389 -j ACCEPT
# Alles andere aus dem VPN-Tunnel verwerfen
iptables -A FORWARD -i wg0 -j DROP
# NAT für Rückverkehr
iptables -t nat -A POSTROUTING -o vmbr0 -j MASQUERADE
```

### 4. Erreichbarkeit von außen
- **DynDNS via DuckDNS**, aktualisiert per Cronjob (alle 5 Minuten) direkt vom
  Proxmox-Host aus – unabhängig vom (teils veralteten) DynDNS-Client des Routers
- Portweiterleitung (UDP 51820) nur für den WireGuard-Port, kein direktes
  Exponieren von RDP ins Internet

## Sicherheitsentscheidungen (Design Rationale)

| Entscheidung | Begründung |
|---|---|
| WireGuard statt direktem RDP-Port-Forward | RDP ist ein häufiges Angriffsziel für automatisierte Scans; VPN reduziert die Angriffsfläche auf einen einzigen, kryptographisch abgesicherten Endpunkt |
| Firewall-Regel statt VPN-Client in der VM | Zentrale Durchsetzung der Segmentierung auf Host-Ebene, unabhängig vom Zustand/der Konfiguration des Gast-Betriebssystems |
| `AllowedIPs`/`DROP`-Kombination | Verhindert horizontale Bewegung ("lateral movement") des Peers im internen Netz, selbst wenn dessen Zugangsdaten kompromittiert würden |
| DHCP-Reservierung für die VM | Firewall-Regeln, die auf feste IPs referenzieren, dürfen nicht durch eine IP-Änderung nach VM-Neustart unterlaufen werden |
| DynDNS-Update per Skript statt Router-Client | Vermeidet Abhängigkeit von veralteten/eingestellten Diensten (z. B. TwoDNS, das im Router noch gelistet, aber Ende 2024 abgeschaltet wurde) |

## Troubleshooting: Systematische Fehlersuche bei der VPN-Inbetriebnahme

Der Verbindungsaufbau lief nicht auf Anhieb. Statt Symptome zu raten, wurde die
Ursache schichtweise von außen nach innen eingegrenzt – das Vorgehen ist hier
dokumentiert, weil der Denkprozess wiederverwendbar ist:

| # | Hypothese | Prüfmethode | Ergebnis |
|---|---|---|---|
| 1 | Verbindungstest aus dem eigenen LAN ist nicht aussagekräftig | Test aus dem eigenen Netz vs. Erwartungshaltung geprüft | Bestätigt: NAT-Hairpinning wird vom Consumer-Router nicht unterstützt; kein Rückschluss auf echten Fehler möglich |
| 2 | Kommen die Pakete überhaupt am Host an? | `tcpdump -ni any udp port 51820` während eines Verbindungsversuchs | Ja – Pakete von der öffentlichen IP des Peers waren sichtbar. Grenzt das Problem auf Host-intern ein |
| 3 | Blockiert die zusätzliche Proxmox-eigene Firewall-Schicht? | `pve-firewall status` / `systemctl status pve-firewall` | Ausgeschlossen – Dienst lief zwar, war aber nicht scharf geschaltet |
| 4 | Verwirft der Kernel Pakete wegen Reverse-Path-Filtering? | `sysctl net.ipv4.conf.*.rp_filter` | Ausgeschlossen – bereits auf "loose" (2) konfiguriert |
| 5 | Was genau verwirft WireGuard? | Kernel-Debug-Logging aktiviert: `echo module wireguard +p > /sys/kernel/debug/dynamic_debug/control`, dann `dmesg -w` | Treffer: `Invalid handshake initiation` – zeigt einen kryptografischen Mismatch, keinen Netzwerkfehler |
| 6 | Passen Private Key (Client) und Public Key (Server-seitig hinterlegt) überhaupt zusammen? | Rechnerische Gegenprobe: `echo "<privatekey>" \| wg pubkey` und Ergebnis mit dem hinterlegten Peer-Key verglichen | Ursache gefunden: einzelnes Zeichen beim Abtippen/Fotografieren vertauscht (großes `I` statt kleines `i`) |
| 7 | Nach Schlüsselkorrektur: Handshake erfolgreich, aber RDP-Port nicht erreichbar | Portcheck via `nc -zv`, parallel Packet-Counter der Firewall-Regel per `iptables -L FORWARD -v -n` beobachtet | Counter blieb bei 0 trotz erfolgreichem Handshake → Paket wurde nach der Entschlüsselung nicht weitergeleitet |
| 8 | IP-Forwarding im Kernel aktiv? | `cat /proc/sys/net/ipv4/ip_forward` | Ursache: stand auf `0` (nach einem Server-Neustart nicht persistent gespeichert) |

**Kernaussage:** Ein grüner "Status: Aktiv"-Haken in einer VPN-App bestätigt nur,
dass der lokale Tunnel-Prozess läuft – nicht, dass eine Ende-zu-Ende-Verbindung
funktioniert. Erst Transfer-Zähler (`received`/`sent`) bzw. ein "latest handshake"
mit Zeitstempel beweisen eine tatsächliche Verbindung.

## Was noch offen / als Nächstes geplant ist

- [ ] `net.ipv4.ip_forward=1` und `rp_filter=2` dauerhaft in `/etc/sysctl.conf`
      verifizieren (nicht nur zur Laufzeit gesetzt), damit sie einen Neustart
      zuverlässig überstehen
- [ ] Getrenntes Schlüsselpaar + eigene VPN-IP pro Nutzer (aktuell: ein Peer)
- [ ] Monitoring/Logging der WireGuard- und Firewall-Aktivität (z. B. via
      Grafana/Prometheus oder einfaches `journalctl`-Log-Forwarding)
- [ ] Automatisiertes Patch-Management für Proxmox-Host und Windows-VM
- [ ] iLO-Advanced-Trial-Lizenz evaluieren für vollwertigen Remote-Console-Zugriff

## Gelernte Lektionen

- iLO-Standardlizenzen blockieren die Remote Console nach dem POST – für eine
  vollständig "headless" Ersteinrichtung ist entweder eine Advanced-Lizenz oder
  ein direkt angeschlossener Monitor/Tastatur notwendig.
- WireGuard-Konfigurationsdateien sind syntaktisch strikt: `PostUp`/`PostDown`
  gehören ausschließlich in den `[Interface]`-Block, nicht in `[Peer]`.
- NAT-Loopback (Hairpinning) wird nicht von jedem Consumer-Router unterstützt –
  Verbindungstests zu einer über Portforwarding erreichbaren eigenen Adresse
  sollten aus einem fremden Netzwerk (z. B. Mobilfunk-Hotspot) erfolgen, nicht
  aus dem eigenen LAN heraus.
- Base64-kodierte Schlüssel sind beim manuellen Übertragen (Foto, Abtippen)
  extrem fehleranfällig – einzelne Zeichen wie `I`/`i` oder `0`/`O` sind visuell
  kaum unterscheidbar, führen aber zu einem stillen, schwer diagnostizierbaren
  Fehlschlag. Schlüssel/Configs sollten nach Möglichkeit als Datei übertragen
  oder direkt kopiert werden, nie abgetippt.
- Ein aktiver VPN-Tunnel ist kein Beweis für eine funktionierende Route dahinter:
  `ip_forward` und Firewall-Regeln sind unabhängige Voraussetzungen, die nach
  jedem Host-Neustart erneut greifen müssen (persistente Konfiguration, nicht
  nur Laufzeit-Werte).
- Bei mehrschichtigen Netzwerkproblemen lohnt sich ein Bottom-up-Vorgehen:
  Physische Ankunft der Pakete (`tcpdump`) vor Kernel-Filter (`rp_filter`) vor
  Anwendungsebene (WireGuard-Kryptografie) vor Ziel-Erreichbarkeit (Firewall,
  `ip_forward`) – jede Schicht einzeln bestätigen, statt mehrere Fehlerquellen
  gleichzeitig zu vermuten.

---

*Hinweis: Alle IP-Adressen, Domainnamen und Schlüssel in diesem Dokument sind
Platzhalter bzw. anonymisiert. Diese Dokumentation beschreibt die Architektur
und Vorgehensweise, nicht die tatsächlichen Zugangsdaten des Systems.*
