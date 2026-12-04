# Active Directory — instrukcja krok po kroku (Windows Server 2025)

Runbook dla początkującego: jak postawić **kontroler domeny** w VMware i awansować
serwer na DC. Każde polecenie i wybór opisane — tak, żeby ktoś robiący to pierwszy
raz wiedział **co** robi i **dlaczego**.

Powiązane: [README](../README.md) · dziennik Wazuh [docs/Wazuh.md](./Wazuh.md).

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

---

## Co dalej (kolejne sesje)

- **OU i użytkownicy** — struktura w stylu firmowym (OU: Users/Computers/Groups).
- **Dołączenie Windows 11** do domeny (`lab.secops.net.pl`).
- **Integracja z Wazuhem** — agent Wazuh + Sysmon na DC i endpoincie, logowania 4624/4625
  i zdarzenia AD widoczne w SIEM.
