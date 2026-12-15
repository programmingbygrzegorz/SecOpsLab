# Active Directory — instrukcja krok po kroku (Windows Server 2025)

Runbook dla początkującego: jak postawić **kontroler domeny** w VMware i awansować
serwer na DC. Każde polecenie i wybór opisane — tak, żeby ktoś robiący to pierwszy
raz wiedział **co** robi i **dlaczego**.

Powiązane: [README](../README.md) · dziennik Wazuh [docs/Wazuh.md](./Wazuh/Wazuh.md).

---

## 0. Parametry (ustalone na start)

| Parametr | Wartość | Dlaczego |
|---|---|---|
| Sieć (VMnet8 / NAT) | `192.168.180.0/24` | ta sama co Wazuh — DC będzie mógł słać logi do SIEM |
| Brama | `192.168.180.2` | brama NAT VMware |
| Pula DHCP (zajęta) | `.128 – .254` | tu łapią adresy inne maszyny (np. Wazuh `.142`) |
| **Statyczny IP kontrolera** | **`192.168.180.10`** | **poza pulą DHCP** — DC jako serwer DNS musi mieć stały adres |
| Nazwa serwera (hostname) | `DC01` | „Domain Controller 1" — od razu wiadomo, co to |
| **Domena AD** | **`lab.secops.net.pl`** | poddomena — zostawia główną domenę wolną, bez split-brain (patrz niżej) |
| NetBIOS | `LAB` | krótka nazwa domeny (z pierwszego członu) |
| Wazuh (istnieje) | `192.168.180.142` | cel logów w przyszłej integracji |

> **Dlaczego poddomena `lab.secops.net.pl`, a nie `secops.net.pl`?**
> Gdyby domena AD nazywała się tak samo jak prawdziwa domena w internecie, maszyny
> w labie przestałyby widzieć publiczną stronę pod tym adresem — kontroler „przejmuje"
> tę nazwę wewnątrz sieci. To klasyczny problem **split-brain DNS**. Poddomena `lab.`
> zostawia główną domenę wolną. To wzorzec z firm: strona na `firma.pl`, AD na
> `corp.firma.pl` / `ad.firma.pl` / `lab.firma.pl`.

---

## 1. Maszyna wirtualna

W VMware: `File → New Virtual Machine → Custom`:

| Pole | Wartość |
|---|---|
| Install source | **„I will install the OS later"** (szkielet teraz, ISO podłączymy ręcznie) |
| Guest OS | **Windows Server 2025** (jeśli nie ma na liście — 2022, też działa) |
| Firmware | **UEFI** |
| Procesory | **2** |
| RAM | **6 GB** (AD lżej dyszy niż na 4 GB) |
| Sieć | **NAT (VMnet8)** ← ta sama co Wazuh |
| Dysk | **80 GB**, single file, thin |

Potem `VM → Settings → CD/DVD` → **Use ISO image file** → wskaż obraz
`...SERVER_EVAL_x64FRE_en-us.iso` → **Connect at power on** ✔.

### ⚠️ Pułapka: boot z CD przy UEFI

Po pierwszej instalacji UEFI ustawia „Windows Boot Manager" **przed** CD, więc
maszyna wczytuje dysk, zanim zdążysz nacisnąć klawisz na „Press any key to boot
from CD…". Pewny sposób wymuszenia boota z płyty:

1. `VM → Power → Power Off` (twarde wyłączenie)
2. `VM → Power → **Power On to Firmware**` — wejście prosto do UEFI
3. **Boot Manager** → wybierz pozycję **CDROM / DVD** → Enter

---

## 2. Instalacja Windows Server 2025

### ⚠️ NAJWAŻNIEJSZY WYBÓR — edycja

Na ekranie edycji są **cztery** pozycje. Wybierz:

> **Windows Server 2025 Standard (Desktop Experience)**

- **„(Desktop Experience)"** = wersja z **pulpitem i GUI** (Server Manager, ADUC, GPMC) — do nauki AD.
- Sama **„Standard"** (bez tych słów) = **Server Core**: tylko konsola `sconfig`, **brak pulpitu**.
- **Server 2019+ nie pozwala przełączyć Core ↔ GUI po instalacji** — pomyłka = reinstalacja.

![Pułapka: Server Core (sconfig) — brak pulpitu](./screeny/ad/ad-01-core-sconfig-pulapka.png)

Dalej: **Custom: Install only** → zaznacz dysk ~80 GB (skasuj istniejące partycje do
„Unallocated Space", jeśli reinstalujesz) → **Next**. Po instalacji i restarcie
ustaw **hasło Administratora** (mocne, do menedżera haseł — **sekret**, nie do repo).

![Desktop Experience OK — Server Manager z pulpitem](./screeny/ad/ad-02-desktop-experience-ok.png)

---

## 3. Konfiguracja bazowa

Robimy przez **GUI** (brak VMware Tools = brak wspólnego schowka; klikanie jest
mniej podatne na literówki niż przepisywanie długich komend).

### 3a. Statyczny IP
`Start → ncpa.cpl` → prawy klik **Ethernet0** → Properties → **IPv4** → Properties →
„Use the following IP address":

| Pole | Wartość |
|---|---|
| IP address | `192.168.180.10` |
| Subnet mask | `255.255.255.0` |
| Default gateway | `192.168.180.2` |
| **Preferred DNS** | `127.0.0.1` |

> **DNS = `127.0.0.1`** znaczy „pytaj samego siebie" — bo ten serwer za chwilę **sam
> stanie się serwerem DNS** domeny. To warunek awansu na kontroler. (Internet do
> aktywacji ruszy po awansie, gdy dołożymy forwarder.)

### 3b. Nazwa i strefa czasowa
- Server Manager → **Local Server** → kliknij nazwę komputera → **Change** → `DC01` → restart.
- `Start → timedate.cpl` → **Change time zone** → **(UTC+01:00) …Warsaw…** (zgodność czasu z resztą labu — unikamy zamieszania „UTC vs lokalny", które mieliśmy przy logach Wazuha).

![Local Server: DC01 + IP 192.168.180.10](./screeny/ad/ad-03-local-server-dc01.png)

> Ostrzeżenia w Events o DNS/Time-Service na tym etapie są **normalne** — DNS wskazuje
> `127.0.0.1`, który jeszcze nie działa jako serwer. Znikną po awansie.

---

## 4. Rola Active Directory Domain Services

Server Manager → **Manage → Add Roles and Features**:
Role-based → `DC01` → zaznacz **Active Directory Domain Services** → w okienku
**Add Features** (dokłada narzędzia: ADUC, GPMC) → Next × kilka → **Install**.

> To instaluje **oprogramowanie** kontrolera, ale serwer **jeszcze nim nie jest** —
> jak zainstalowany, lecz nieuruchomiony program. Uruchamiamy go w kroku 5 (awans).

---

## 5. Awans na kontroler domeny (promote)

Żółta flaga ⚑ w Server Managerze → **„Promote this server to a domain controller"**.

1. **Deployment Configuration:** **Add a new forest** (pierwszy DC = nowy las) →
   **Root domain name:** `lab.secops.net.pl` → Next
2. **Domain Controller Options:**
   - Forest / Domain functional level: **Windows Server 2025** (najwyższy)
   - ☑ **Domain Name System (DNS) server** ← **musi być zaznaczone** (DC = serwer DNS)
   - ☑ **Global Catalog (GC)** — wymagany dla pierwszego DC (wyszarzony)
   - ☐ RODC — puste
   - **DSRM password** — mocne hasło **odzyskiwania** (osobny sekret, do menedżera haseł)

   ![Domain Controller Options](./screeny/ad/ad-04-dc-options.png)

3. **DNS Options:** ostrzeżenie „a delegation… cannot be created" — **normalne**
   (brak domeny nadrzędnej do delegacji). Zostaw **Create DNS delegation** puste → Next.

   ![DNS Options — ostrzeżenie o delegacji (normalne)](./screeny/ad/ad-05-dns-options-delegacja.png)

4. **Additional Options:** NetBIOS `LAB` → Next
5. **Paths:** domyślne `C:\Windows\NTDS` (baza + logi) i `C:\Windows\SYSVOL` → Next
6. **Review** → **Prerequisites Check** → „All checks passed" → **Install**

Serwer **sam się zrestartuje**. Po restarcie logujesz się jako **`LAB\Administrator`**
(konto domenowe).

### Czym są te foldery (NTDS / SYSVOL)

| Ścieżka | Zawartość |
|---|---|
| `C:\Windows\NTDS` → `ntds.dit` | **baza AD**: użytkownicy, grupy, komputery, hashe haseł |
| `C:\Windows\NTDS` → logi | dzienniki transakcji (odtworzenie spójności po awarii) |
| `C:\Windows\SYSVOL` | folder **replikowany** na wszystkie DC: zasady grupy (GPO) i skrypty |

---

## 6. Weryfikacja

PowerShell **jako administrator** (`Start → powershell` → prawy klik → Run as administrator):

```powershell
Get-ADDomain
```
Szukaj: **DNSRoot: lab.secops.net.pl**, **DomainMode: Windows2025Domain**,
role FSMO (PDCEmulator/RIDMaster/InfrastructureMaster) na `DC01`.

```powershell
dcdiag /q
```
Test „zdrowia" DC. **`/q`** = pokaż tylko problemy. **Pusto = zdrowo.**

```powershell
nslookup lab.secops.net.pl
```
DNS powinien zwrócić **192.168.180.10** (nasz DC).

![Get-ADDomain — zdrowa domena lab.secops.net.pl](./screeny/ad/ad-06-get-addomain.png)

---

## 6b. Pierwsza OU i użytkownik (ADUC)

Server Manager → **Tools → Active Directory Users and Computers (ADUC)**.

1. Prawy klik na domenie `lab.secops.net.pl` → **New → Organizational Unit** → nazwa
   **`Lab-Users`** (zostaw ✔ „Protect from accidental deletion").
2. Prawy klik na `Lab-Users` → **New → User** → `Jan` / `Kowalski`, logon `jan.kowalski`
   → hasło (sekret) → (w labie: odznacz „must change at next logon", zaznacz „password
   never expires") → Finish.

**Czym jest OU (Organizational Unit)?** To „folder z supermocami" — pojemnik na
obiekty (użytkowników, grupy, komputery), który — w przeciwieństwie do zwykłego
kontenera — pozwala na **dwie rzeczy**:
- **podpięcie GPO** (zasad grupy, działających na wszystko w środku) — to główny powód istnienia OU,
- **delegację uprawnień** (ktoś zarządza tylko jedną OU, bez bycia adminem całej domeny).

> Uwaga: domyślne `Users` i `Computers` to **kontenery (CN)**, a nie OU — **nie da się
> do nich podpiąć GPO**. Dlatego dobra praktyka to tworzyć własne OU i tam wkładać konta.

![ADUC — OU Lab-Users w domenie lab.secops.net.pl](./screeny/ad/ad-07-ou-lab-users.png)

---

## 7. Dołączenie Windows 11 do domeny

Na kliencie Windows 11 (`lab-win` / host `Jowisz`), zalogowany lokalnie.

### 7a. Wskaż DNS na kontroler
`Start → ncpa.cpl` → karta sieciowa → Properties → **IPv4** → „Use the following DNS":
**Preferred DNS: `192.168.180.10`** (nasz DC). IP może zostać z DHCP.

> **Dlaczego:** komputer znajduje domenę przez **rekordy SRV w DNS**. Jeśli pyta bramy
> NAT zamiast DC, nie znajdzie `lab.secops.net.pl`.

![Windows 11 — Preferred DNS 192.168.180.10](./screeny/ad/ad-08-win11-dns.png)

### 7b. Sprawdź widoczność domeny
`cmd` → `nslookup lab.secops.net.pl` → powinno zwrócić **192.168.180.10**.

### 7c. Dołącz do domeny
`Start → sysdm.cpl` → zakładka **Nazwa komputera** → **Zmień…** → **Member of → Domain**:
`lab.secops.net.pl` → OK → podaj konto **`LAB\Administrator`** + hasło.

> ⚠️ Do dołączenia używasz **administratora domeny**, nie zwykłego usera — tylko admin
> ma prawo dopisać komputer do domeny. `jan.kowalski` zaloguje się dopiero **po** restarcie.

![Zmiana członkostwa — Domena lab.secops.net.pl](./screeny/ad/ad-09-win11-join-domena.png)

„Welcome to the lab.secops.net.pl domain" → **restart**.

### 7d. Pierwsze logowanie domenowe + weryfikacja
Na ekranie logowania → **„Inny użytkownik"** → `LAB\jan.kowalski` + hasło. Po zalogowaniu:

```cmd
whoami                                  REM -> lab\jan.kowalski
systeminfo | findstr /i "Domena Domain" REM -> Domain: lab.secops.net.pl
```

![whoami: lab\jan.kowalski + Domain: lab.secops.net.pl](./screeny/ad/ad-10-whoami-domena.png)

> Prompt zmienia się na `C:\Users\jan.kowalski>` — Windows utworzył profil dla konta
> **z kontrolera domeny**. To dowód, że AD działa end-to-end: kontroler → użytkownik →
> komputer kliencki w domenie.

---

## 8. Integracja z Wazuhem — logowania domenowe + Sysmon

Cel: maszyny w domenie produkują telemetrię do SIEM. `lab-win` jest już agentem Wazuha.

### 8a. Warstwa A — logowania domenowe (płyną bez dodatkowej konfiguracji)
Agent Wazuha domyślnie czyta kanał **Security**, więc zdarzenia 4624/4625 są zbierane.
Test — nieudane logowanie konta **domenowego** na `lab-win`:

```cmd
runas /user:LAB\jan.kowalski cmd
```
(celowo złe hasło → Event 4625). W Wazuhu (Threat Hunting → Events, **Last 24h**):
```
agent.name: lab-win and rule.id: 60122
```

> ⚠️ Ustaw zakres czasu na **Last 24 hours** — przy wąskim oknie zdarzenie bywa „niewidoczne"
> przez przesunięcie UTC vs czas lokalny (to samo co w Sesji 1 z Wazuhem).

![Nieudane logowanie domenowe (reguła 60122) w Wazuhu](./screeny/ad/ad-11-domena-logon-wazuh.png)

### 8b. Warstwa B — Sysmon (bogata telemetria endpointa)
Na `lab-win`, PowerShell **jako administrator**:

```powershell
cd $env:TEMP
Invoke-WebRequest "https://download.sysinternals.com/files/Sysmon.zip" -OutFile "Sysmon.zip"
Expand-Archive "Sysmon.zip" -DestinationPath "Sysmon" -Force
Invoke-WebRequest "https://raw.githubusercontent.com/SwiftOnSecurity/sysmon-config/master/sysmonconfig-export.xml" -OutFile "Sysmon\sysmonconfig.xml"
cd Sysmon
.\Sysmon64.exe -accepteula -i sysmonconfig.xml
```

> Konfiguracja **SwiftOnSecurity** = sprawdzony, skomentowany baseline (filtruje szum).
> Czerwony `NativeCommandError` to kosmetyka (baner Sysmona na stderr) — instalacja OK.

![Sysmon zainstalowany z konfiguracją SwiftOnSecurity](./screeny/ad/ad-12-sysmon-install.png)

Podłącz kanał Sysmona do agenta Wazuha (dopisuje `<localfile>` do `ossec.conf` i restartuje):

```powershell
$cfg = "C:\Program Files (x86)\ossec-agent\ossec.conf"
$ins = "  <localfile><location>Microsoft-Windows-Sysmon/Operational</location><log_format>eventchannel</log_format></localfile>"
(Get-Content $cfg -Raw).Replace("</ossec_config>", "$ins`r`n</ossec_config>") | Set-Content $cfg
Restart-Service WazuhSvc
```

Weryfikacja w Wazuhu (**Last 24h**):
```
agent.name: lab-win and data.win.system.channel: "Microsoft-Windows-Sysmon/Operational"
```
Rozwiń zdarzenie — pola, których zwykłe logi nie mają: `data.win.eventdata.image`,
`...commandLine`, `...parentImage`, `...hashes`.

![Zdarzenia Sysmona w Wazuhu (alerty level 15)](./screeny/ad/ad-13-sysmon-wazuh.png)

### 8c. Lekcja analityka SOC: alert ≠ incydent
Zaraz po instalacji Wazuh podniósł dziesiątki alertów **level 15** „Executable file dropped
in folder commonly used by malware" (reguła **92213**). To Sysmon **Event 11 (FileCreate)** —
bo rozpakowaliśmy pliki `.exe` Sysmona do `%TEMP%` (folder, którego **naprawdę** używa malware).

To **nasza własna aktywność** = **benign / false positive**. Zadanie analityka: **triage** —
zbadać alert i odrzucić. Reguła jest poprawna (zachowanie faktycznie jest podejrzane), ale
**kontekst** (admin instaluje narzędzie) czyni je nieszkodliwym. To esencja pracy w SOC:
alert to pytanie „sprawdź mnie", nie wyrok.

---

## 9. Monitoring samego kontrolera (DC01 → Wazuh + Sysmon)

`lab-win` już ślał telemetrię. Teraz to samo robimy na **DC01** — kontroler domeny to
najcenniejszy cel w sieci (ma hashe haseł wszystkich kont), więc **musi** być monitorowany.

### 9a. Agent Wazuha na DC01
PowerShell **jako administrator** na DC01:

```powershell
cd $env:TEMP
Invoke-WebRequest -Uri "https://packages.wazuh.com/4.x/windows/wazuh-agent-4.14.11-1.msi" -OutFile "wazuh-agent.msi"
msiexec.exe /i "$env:TEMP\wazuh-agent.msi" /q `
  WAZUH_MANAGER="192.168.180.142" `
  WAZUH_REGISTRATION_PASSWORD="<HASLO_REJESTRACJI>" `
  WAZUH_AGENT_NAME="DC01" `
  WAZUH_AGENT_GROUP="windows"
NET START WazuhSvc
```

> `<HASLO_REJESTRACJI>` to **sekret** z menedżera haseł (na serwerze Wazuha leży w
> `/var/ossec/etc/authd.pass`) — **nie wpisuj go do repo ani nie zostawiaj na zrzutach.**

**Pułapka (zdarzyła się u nas):** jeśli `msiexec` zarejestruje agenta ze **złym hasłem**,
drugie uruchomienie z poprawnym hasłem **nic nie naprawi** (reconfigure to no-op —
rejestracja już „jest"). Ręczna naprawa — wymuś ponowny enrollment:

```powershell
& "C:\Program Files (x86)\ossec-agent\agent-auth.exe" -m 192.168.180.142 -A DC01 -P "<HASLO_REJESTRACJI>"
Restart-Service WazuhSvc
```

Szukaj w logu `Valid key received`. Stan **„Never connected"** po rejestracji = usługa
jeszcze nie nawiązała sesji danych (port 1514) → `Restart-Service WazuhSvc` i po chwili
agent jest **Active**. Sprawdzenie na serwerze Wazuha: `sudo /var/ossec/bin/agent_control -l`.

### 9b. Sysmon na DC01
Identycznie jak na `lab-win` (konfiguracja SwiftOnSecurity) + podpięcie kanału do agenta:

```powershell
cd $env:TEMP
Invoke-WebRequest "https://download.sysinternals.com/files/Sysmon.zip" -OutFile "Sysmon.zip"
Expand-Archive "Sysmon.zip" -DestinationPath "Sysmon" -Force
Invoke-WebRequest "https://raw.githubusercontent.com/SwiftOnSecurity/sysmon-config/master/sysmonconfig-export.xml" -OutFile "Sysmon\sysmonconfig.xml"
cd Sysmon
.\Sysmon64.exe -accepteula -i sysmonconfig.xml

# podpięcie kanału Sysmona do agenta Wazuha:
$cfg = "C:\Program Files (x86)\ossec-agent\ossec.conf"
$ins = "  <localfile><location>Microsoft-Windows-Sysmon/Operational</location><log_format>eventchannel</log_format></localfile>"
(Get-Content $cfg -Raw).Replace("</ossec_config>", "$ins`r`n</ossec_config>") | Set-Content $cfg
Restart-Service WazuhSvc
```

Lokalny podgląd, że Sysmon na DC01 faktycznie loguje (Event 1 = Process Create, 22 = DNS query):

```powershell
Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -MaxEvents 5 |
  Format-Table TimeCreated, Id, Message -AutoSize
```

![DC01 — Sysmon loguje lokalnie (Id 1 Process Create, 22 DNS query)](./screeny/ad/ad-14-dc01-sysmon-winevent.png)

### 9c. Weryfikacja w Wazuhu
Threat Hunting → Events, **Last 24h**:
```
agent.name: DC01 and data.win.system.channel: "Microsoft-Windows-Sysmon/Operational"
```
U nas: **35 trafień** z DC01 — m.in. reguły **92205** „Powershell process created an
executable file in Windows root folder" (level 9) i **92031** „Discovery activity executed".
To znów **nasza** aktywność (instalacja Sysmona) — ten sam triage co w 8c. Ważne, że
**telemetria kontrolera dociera do SIEM**: od teraz realny atak na DC (np. `92205`
uruchomiony nie przez nas) będzie widoczny.

![DC01 — 35 zdarzeń Sysmona w Wazuhu](./screeny/ad/ad-15-dc01-sysmon-wazuh.png)

---

## 10. Pierwsza GPO na OU `Lab-Users`

GPO (Group Policy Object) = zasada grupy nakładana na wszystko w OU. Robimy klasyczny,
łatwy do sprawdzenia przykład: **blokada Panelu sterowania** dla użytkowników z `Lab-Users`.

### 10a. Utwórz i podepnij GPO
Na DC01: Server Manager → **Tools → Group Policy Management** (GPMC).

1. **Forest → Domains → `lab.secops.net.pl`** → OU **`Lab-Users`**.
2. Prawy klik na `Lab-Users` → **„Create a GPO in this domain, and Link it here…"**
3. Nazwa: **`Lab - Blokada Panelu sterowania`** → OK.

> Ta opcja robi dwie rzeczy naraz: **tworzy** GPO i **podpina** ją (link) do OU. W panelu
> `Lab-Users` → zakładka **Linked Group Policy Objects** powinno być: **Link Enabled: Yes**,
> **GPO Status: Enabled**.

![GPMC — GPO podpięta do OU Lab-Users (Link Enabled, Enabled)](./screeny/ad/ad-16-gpo-link-lab-users.png)

### 10b. Ustaw regułę
Prawy klik na nowej GPO → **Edit** → **User Configuration → Policies → Administrative
Templates → Control Panel** → **„Prohibit access to Control Panel and PC settings"** →
**Enabled** → OK.

> **Dlaczego User Configuration?** `jan.kowalski` to **użytkownik** w `Lab-Users`, więc
> reguła „użytkownika" zadziała na niego **na każdym komputerze** w domenie. „Computer
> Configuration" działałoby na komputery umieszczone w OU.

### 10c. Zastosuj i sprawdź (na `lab-win`)
Zalogowany jako **`LAB\jan.kowalski`**:

```cmd
gpupdate /force
```
Próba otwarcia Panelu sterowania / Ustawień → **zablokowana**:

![GPO działa — Panel sterowania zablokowany dla jan.kowalski](./screeny/ad/ad-17-gpo-blokada-panel.webp)

Weryfikacja, że GPO się zastosowała — `gpresult /r` → w **„Applied Group Policy Objects"**
(konfiguracja użytkownika) powinna być **`Lab - Blokada Panelu sterowania`**.

> **Pełny łańcuch AD w akcji:** domena → OU `Lab-Users` → GPO → użytkownik `jan.kowalski`
> → endpoint `lab-win`. Dokładnie tak firmy zarządzają setkami komputerów centralnie.

---

## Notatki / pojęcia (dla zapamiętania)

- **Server Core vs Desktop Experience** — najczęstsza pomyłka przy instalacji. Dla
  nauki AD przez GUI wybieraj **Desktop Experience**. Przełączenia po fakcie brak.
- **Split-brain DNS** — nie nazywaj domeny AD tak jak realnej domeny w internecie;
  użyj poddomeny (`lab.firma.pl`).
- **Global Catalog (GC)** — „indeks całego lasu": częściowa kopia wszystkich obiektów
  z wszystkich domen, do szybkiego wyszukiwania i logowania przez UPN.
- **DSRM password** — awaryjne hasło do trybu naprawy AD; osobne od hasła Administratora.
- **GPO = GPC + GPT** — reguła ma dwie części: **GPC** (metadane i powiązania z OU w
  bazie AD) + **GPT** (pliki ustawień w SYSVOL), spięte przez GUID. **Samo skopiowanie
  SYSVOL nie przeniesie reguł** — brak powiązań z AD. Do migracji: `Backup-GPO`/`Import-GPO`
  lub GPMC (Backup/Import), nigdy `copy`/`xcopy`.
- **SYSVOL replikuje się sam** między DC tej samej domeny (DFS-R) — nie kopiuj ręcznie.
- **Dołączenie do domeny** = czynność administracyjna: autoryzuje ją **admin** (`LAB\Administrator`),
  a zwykły user (`jan.kowalski`) loguje się dopiero po restarcie. Klient musi mieć **DNS = DC**.
- **`nslookup` „DNS request timed out / Server: UnKnown"** przy poprawnym wyniku to kosmetyka —
  brak **strefy odwrotnej (PTR)**. Nie wpływa na działanie; liczy się zwrócony `Address`.

---

## Co dalej (kolejne sesje)

- **Reguły Kerberos/AD w Wazuhu** — dedykowane alerty dla DC01: 4768/4769 (Kerberos TGT/TGS),
  4720 (utworzenie konta), 4728/4732 (dodanie do grupy uprzywilejowanej), 4625 na kontrolerze.
- **Reverse lookup zone** w DNS (rekordy PTR) — czystsza diagnostyka (`nslookup` bez „timed out").
- **Scenariusz Purple Team** — atak z Kali na `lab-win`, detekcja w Sysmon/Wazuh, mapowanie na MITRE ATT&CK.
- **Więcej GPO** — polityka haseł, blokada USB, baner logowania; GPO „Computer" na OU komputerów.
- Więcej OU i kont w stylu firmowym (OU per dział/lokalizacja).
