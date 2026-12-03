# Wazuh — instrukcja krok po kroku (dla początkującego)

Praktyczny przewodnik: **jak od zera postawić Wazuha i podłączyć agentów**,
z każdym poleceniem opisanym tak, żeby dało się je powtórzyć bez wcześniejszego
doświadczenia. Teorię (czym są komponenty, event, EPS, shard) wyjaśnia osobny
dokument: [Wazuh-Podstawy.md](./Wazuh-Podstawy.md).

Konwencja:
- Polecenia z `sudo` / na Linuksie uruchamiasz **na serwerze Wazuh** (przez SSH).
- Polecenia PowerShell uruchamiasz na wskazanej maszynie Windows.
- `<WAZUH_IP>` zastępujesz adresem swojego serwera (u nas `192.168.180.142`).
- Każdy blok ma pod spodem wyjaśnienie, co robi.

> Dokument żywy — dopisujemy kolejne kroki w trakcie ćwiczenia.

---

## Zanim zaczniesz (wymagania)

- Maszyna wirtualna z Ubuntu (serwer Wazuh), min. ~4 vCPU / 8 GB RAM / 50 GB dysk.
- Karta sieciowa w trybie **NAT** (w labie), żeby serwer i agenci się widzieli
  i miał on dostęp do internetu do pobrania pakietów.
- Dostęp do serwera przez **SSH** (patrz pułapki w [Wazuh.md](./Wazuh.md)).

---

## Krok 1 — maszyna i adres

1. Ustaw kartę sieciową VM na **NAT** i uruchom maszynę (pełny power off/on, nie
   sam restart gościa — inaczej karta może się nie przepiąć).
2. Sprawdź adres serwera:
   ```bash
   ip a
   ```
   `ip a` = wypisz adresy wszystkich interfejsów. Szukasz adresu przy karcie
   `ens33` (np. `192.168.180.142`). Zapisz go jako `<WAZUH_IP>`.
3. Sprawdź synchronizację czasu (ważne dla certyfikatów i korelacji zdarzeń):
   ```bash
   timedatectl
   ```
   W wyniku ma być `System clock synchronized: yes`.

---

## Krok 2 — instalacja serwera (all-in-one)

### (opcjonalnie) usunięcie starej instalacji

Jeśli stawiasz od nowa na maszynie, gdzie Wazuh już był:

```bash
sudo bash wazuh-install.sh --uninstall
```
`--uninstall` usuwa manager, indexer, dashboard i Filebeat oraz czyści pakiety.
Jeśli pojawi się `wazuh-install.sh: No such file or directory`, znaczy to, że
skryptu nie ma na serwerze — najpierw pobierz go (niżej), potem powtórz uninstall.

> Przed usuwaniem działającej instalacji zrób **snapshot VM** — to przycisk
> „cofnij", gdyby coś poszło nie tak.

### Pobranie skryptu instalacyjnego

```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh
```
- `curl` — pobiera plik z internetu.
- `-s` — „silent", bez paska postępu.
- `-O` — zapisz pod oryginalną nazwą (`wazuh-install.sh`).
- `4.14` w adresie to gałąź wersji — dobierz do wersji, którą stawiasz.

Sprawdź, że plik się pobrał:
```bash
ls -l wazuh-install.sh
```
`ls -l` = pokaż plik z rozmiarem i uprawnieniami (powinien mieć ~200 kB).

### Instalacja

```bash
sudo bash wazuh-install.sh -a -o
```
- `-a` — tryb **all-in-one**: manager + indexer + dashboard + Filebeat na jednej
  maszynie.
- `-o` — **overwrite**: nadpisz, gdyby zostały resztki po wcześniejszej próbie.
- Instalacja trwa ~10–20 min. Po drodze zobaczysz m.in.:
  - `Created wazuh-install-files.tar` — powstało archiwum z **hasłami,
    certyfikatami i kluczem CA** (zajmiemy się nim w kroku 3),
  - kolejno: indexer → manager → Filebeat → dashboard,
  - na końcu `INFO: Installation finished` oraz login i **hasło admina**.

> ⚠️ Hasło admina z końcówki instalacji to sekret — nie wrzucaj go do repo i nie
> wklejaj w czat. Odczytamy je bezpiecznie z archiwum w kroku 3.

Po instalacji dashboard jest dostępny pod `https://<WAZUH_IP>` (port 443).

---

## Krok 3 — backup archiwum, hasła, wyłączenie repo

Po instalacji wszystkie sekrety są w jednym pliku `/root/wazuh-install-files.tar`
(hasła, certyfikaty, **klucz prywatny root CA**). Hardening: skopiuj go poza
serwer, zapisz hasła, usuń kopie z serwera i wyłącz repozytorium.

### 3a. Backup archiwum poza serwer (NAJPIERW, zanim cokolwiek skasujesz)

Na serwerze skopiuj archiwum do swojego katalogu i przejmij na własność (inaczej
`scp` zwróci „Permission denied" — plik należy do root):

```bash
sudo cp /root/wazuh-install-files.tar /home/grzegorz/
sudo chown grzegorz:grzegorz /home/grzegorz/wazuh-install-files.tar
```

Na hoście Windows pobierz plik do siebie:

```powershell
scp grzegorz@<WAZUH_IP>:/home/grzegorz/wazuh-install-files.tar C:\Projekty\SecOpsLab\backup\
```

Sprawdź, że dotarł (i co zawiera), zanim przejdziesz dalej:

```powershell
dir C:\Projekty\SecOpsLab\backup\
```

> Folder `backup\` jest w `.gitignore` — archiwum nie trafi na GitHub.

### 3b. Zapisz hasła w menedżerze haseł

```bash
sudo tar -O -xf /root/wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt
```
`tar -O -xf` wypisuje wskazany plik na ekran. Zapisz co najmniej `admin`
(dashboard/indexer) i `wazuh-wui` (API). **Hasła trzymaj w menedżerze haseł, nie
w repo.**

### 3c. Usuń kopie z serwera (dopiero gdy backup u Ciebie jest potwierdzony)

```bash
sudo shred -u /home/grzegorz/wazuh-install-files.tar
sudo shred -u /root/wazuh-install-files.tar
```
`shred -u` nadpisuje plik losowymi danymi i usuwa (bez możliwości odzyskania).

### 3d. Wyłącz repozytorium Wazuh

```bash
sudo sed -i "s/^deb /#deb /" /etc/apt/sources.list.d/wazuh.list
sudo apt update
```
Zakomentowanie repo zapobiega przypadkowej aktualizacji managera/agentów (wersje
mają być przypięte). Po `apt update` repo Wazuha nie jest już pobierane.

### 3e. (opcjonalnie) Dosprzątanie

```bash
sudo shred -u /var/log/wazuh-install.log
sudo rm /root/wazuh-install.sh
```
Log instalacji może zawierać wrażliwe dane → `shred`. Sam skrypt instalacyjny
**nie jest sekretem** (publiczny instalator), więc jego usunięcie jest opcjonalne.

> **Pułapki:**
> - `scp` → „Permission denied" lub „No such file or directory": archiwum jest
>   w `/root` i należy do root. Rozwiązanie: `sudo cp` do `/home/grzegorz` +
>   `chown` (krok 3a).
> - **Nigdy** nie rób `shred` archiwum, zanim nie potwierdzisz kopii na hoście —
>   inaczej bezpowrotnie tracisz hasła i klucz CA.

---

## Rotacja haseł (opcjonalnie)

Ścieżka A generuje już unikalne, losowe hasła, więc rotacja nie jest konieczna.
Można ją jednak przećwiczyć. Narzędzie:
`/usr/share/wazuh-indexer/plugins/opensearch-security/tools/wazuh-passwords-tool.sh`

### Najważniejsze opcje (`-h`)

| Flaga | Znaczenie |
|---|---|
| `-a, --change-all` | zmienia **wszystkie** hasła (indexer + API) na losowe i wypisuje je na ekran |
| `-A, --api` | zmienia hasło pojedynczego użytkownika API (z `-u`, `-p`, `-au`, `-ap`) |
| `-au, --admin-user` | **użytkownik API** do uwierzytelnienia (nie użytkownik indexera!) |
| `-ap, --admin-password` | hasło tego użytkownika API |
| `-u / -p` | pojedynczy użytkownik / nowe hasło |
| `-c / -k` | ścieżka do certyfikatu admina i jego klucza (gdy nie wykryje automatycznie) |
| `-gf, --generate-file` | wygeneruj plik z losowymi hasłami |
| `-f, --file` | ustaw hasła z podanego pliku |

### Pełna rotacja

```bash
sudo bash /usr/share/wazuh-indexer/plugins/opensearch-security/tools/wazuh-passwords-tool.sh \
  -a -A -au wazuh-wui -ap '<HASŁO_wazuh-wui>'
```

> **Dwie pułapki (obie wyłożyły pierwsze podejścia):**
> 1. Potrzebna jest **`-A`** obok `-a`. Mimo że `-a` ma zmieniać też hasła API,
>    flagi `-au`/`-ap` w help-u są opisane jako „Requires `-A`" — bez `-A`
>    narzędzie wypisuje tylko help i nic nie zmienia.
> 2. `-au` to **użytkownik API** (`wazuh-wui`), nie indexera. `-au admin` kończy
>    się błędem `Invalid admin user credentials`, bo `admin` nie ma dostępu do API.

Po udanej rotacji:
1. Narzędzie wypisze **nowe hasła** na ekran — zapisz je w menedżerze haseł
   (sekrety, nie do repo). Najważniejsze: `admin` (dashboard/indexer) i
   `wazuh-wui` (API). Certyfikaty i klucz CA **nie** zmieniają się przy rotacji,
   więc dotychczasowy backup archiwum pozostaje ważny (ma tylko nieaktualną listę
   haseł).
2. Narzędzie samo aktualizuje `filebeat.yml` (keystore) i hasło `wazuh-wui` w
   dashboardzie oraz robi backup internal users w
   `/etc/wazuh-indexer/internalusers-backup`. Zrestartuj usługi:
   ```bash
   sudo systemctl restart wazuh-manager filebeat wazuh-dashboard
   ```
3. Zweryfikuj — stan klastra nowym hasłem `admin` (ma być `green`) i Filebeat:
   ```bash
   curl -s -k -u admin:'<NOWE_HASŁO_admin>' https://localhost:9200/_cluster/health?pretty
   sudo filebeat test output
   ```
   Na koniec sprawdź logowanie do dashboardu (`https://<WAZUH_IP>`) nowym hasłem.

---

## Krok 4 — weryfikacja serwera (formularz 3.2)

*(wypełniane w trakcie)*

---

## Krok R — hasło rejestracji agentów i grupy

Włącza rejestrację agentów **na hasło** (żeby nie podłączył się byle kto) i tworzy
grupy, do których przypiszemy agentów.

1. Wygeneruj hasło rejestracji (zapis bez wyświetlania — to sekret):
   ```bash
   openssl rand -hex 16 | sudo tee /var/ossec/etc/authd.pass > /dev/null
   ```
2. Ustaw uprawnienia (czyta tylko root i grupa `wazuh`):
   ```bash
   sudo chmod 640 /var/ossec/etc/authd.pass
   sudo chown root:wazuh /var/ossec/etc/authd.pass
   ```
3. Włącz rejestrację na hasło w `ossec.conf` (sekcja `<auth>`):
   ```bash
   sudo sed -i 's|<use_password>no</use_password>|<use_password>yes</use_password>|' /var/ossec/etc/ossec.conf
   ```
4. Zrestartuj managera:
   ```bash
   sudo systemctl restart wazuh-manager
   ```
5. Utwórz grupy agentów:
   ```bash
   sudo /var/ossec/bin/agent_groups -a -g linux -q
   sudo /var/ossec/bin/agent_groups -a -g windows -q
   ```
6. Zweryfikuj:
   ```bash
   sudo grep 'Accepting connections' /var/ossec/logs/ossec.log | tail -1
   sudo /var/ossec/bin/agent_groups -l
   ```
   Oczekiwane: `Accepting connections on port 1515. Using password specified on
   file: etc/authd.pass` oraz grupy `linux` i `windows`.

Hasło rejestracji podejrzysz przez `sudo cat /var/ossec/etc/authd.pass` (zwykły
użytkownik dostanie `Permission denied` — to zamierzone). **Zapisz je w menedżerze
haseł** — będzie potrzebne przy instalacji agentów.

![Krok R — rejestracja i grupy](./screeny/sesja1/r-haslo-i-grupy.png)

---

## Krok F — zapora

Ogranicza dostęp z sieci do niezbędnych portów. ufw jest niezależny od Wazuha i
przeżywa restarty oraz reinstalację.

1. Reguły i włączenie zapory (jeśli jeszcze nieaktywna):
   ```bash
   sudo ufw allow 22/tcp            # SSH
   sudo ufw allow 443/tcp           # dashboard
   sudo ufw allow 1514:1515/tcp     # agenci (1514) + enrollment (1515)
   sudo ufw enable
   ```
2. Zweryfikuj:
   ```bash
   sudo ufw status verbose
   ```
   Oczekiwane: `Status: active`, `Default: deny (incoming)`, reguły `ALLOW` dla
   22/443/1514:1515. Portów **55000** (API) i **9200** (indexer) NIE otwieramy —
   polityka deny-incoming blokuje je z sieci, a lokalnie działają. Dzięki temu
   API nasłuchujące na `0.0.0.0` jest niedostępne z sieci.

![Krok F — ufw status](./screeny/sesja1/krok-f-zapora.png)

---

## Krok L — agent na Linuksie (`lab-linux`)

Instalacja agenta Wazuh na maszynie Linux (u nas węzeł k3s). Wymaga łączności do
managera na portach 1514 (komunikacja) i 1515 (enrollment) oraz hasła rejestracji
z `authd.pass`.

1. Sprawdź łączność do managera:
   ```bash
   nc -zv 192.168.180.142 1515
   nc -zv 192.168.180.142 1514
   ```
   Oba mają dać `succeeded`.
2. Pobierz pakiet agenta w wersji managera (tu 4.14.11, `amd64`):
   ```bash
   curl -so wazuh-agent.deb https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.14.11-1_amd64.deb
   ```
   (dla `arm64` zamień `_amd64.deb` → `_arm64.deb`; architekturę sprawdzisz
   `dpkg --print-architecture`). Zweryfikuj rozmiar (`ls -lh wazuh-agent.deb` ≈ 14 MB
   — kilka KB oznaczałoby stronę błędu).
3. Zainstaluj z parametrami rejestracji (podmień hasło z `authd.pass`):
   ```bash
   sudo WAZUH_MANAGER='192.168.180.142' WAZUH_AGENT_NAME='lab-linux' WAZUH_AGENT_GROUP='linux' WAZUH_REGISTRATION_PASSWORD='<HASLO_REJESTRACJI>' dpkg -i ./wazuh-agent.deb
   ```
4. Uruchom usługę i zablokuj aktualizację (przypięta wersja):
   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable --now wazuh-agent
   sudo apt-mark hold wazuh-agent
   ```
5. Zweryfikuj lokalnie i na serwerze:
   ```bash
   sudo systemctl status wazuh-agent --no-pager     # active (running)
   # na SERWERZE:
   sudo /var/ossec/bin/agent_control -l             # lab-linux ... Active
   ```

> Hasło rejestracji w poleceniu `dpkg` trafia do historii powłoki — wyczyść ją po
> instalacji: `history -c` i `history -w`.

![Krok L — lab-linux Active na serwerze](./screeny/sesja1/krok-l-agent-linux.png)

---

## Krok W — agent na Windows (`lab-win`)

Instalacja agenta na Windows 11. Ta sama logika co na Linuksie (manager, nazwa,
grupa, hasło rejestracji), ale instalatorem jest plik **MSI** uruchamiany przez
`msiexec`. Wszystko w **PowerShell jako Administrator**.

> Jeśli na tej maszynie był już kiedyś agent, najpierw wyczyść go bez śladu —
> patrz [Wazuh.md → Procedury → Czyszczenie agenta Wazuh na Windows](./Wazuh.md).
> Zostawiony `client.keys` ze starego wpisu psuje nową rejestrację.

1. Sprawdź łączność do managera (porty enrollment i danych):
   ```powershell
   Test-NetConnection 192.168.180.142 -Port 1515
   Test-NetConnection 192.168.180.142 -Port 1514
   ```
   Oba mają dać `TcpTestSucceeded : True`.
2. Pobierz instalator MSI w wersji managera (tu 4.14.11):
   ```powershell
   Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.14.11-1.msi -OutFile "$env:TEMP\wazuh-agent.msi"
   ```
   `Invoke-WebRequest` = pobierz plik; `-OutFile` zapisuje go do `%TEMP%`.
3. Zainstaluj cicho (`/q`) z parametrami rejestracji (podmień hasło z `authd.pass`):
   ```powershell
   msiexec.exe /i "$env:TEMP\wazuh-agent.msi" /q WAZUH_MANAGER="192.168.180.142" WAZUH_REGISTRATION_PASSWORD="<HASLO_REJESTRACJI>" WAZUH_AGENT_NAME="lab-win" WAZUH_AGENT_GROUP="windows"
   ```
   `/i` = instaluj, `/q` = bez okienek. Parametry `WAZUH_*` wpisują adres managera,
   hasło rejestracji, nazwę agenta i grupę wprost do konfiguracji — agent zarejestruje
   się sam przy pierwszym starcie.
4. Uruchom usługę agenta:
   ```powershell
   NET START WazuhSvc
   ```
5. Zweryfikuj lokalnie i na serwerze:
   ```powershell
   Get-Service WazuhSvc                                   # Running
   Get-Content "C:\Program Files (x86)\ossec-agent\ossec.log" -Tail 20
   ```
   W logu szukasz `Connected to the server ([192.168.180.142]:1514/tcp)` i
   `Agent is now online`. Potem na **serwerze**:
   ```bash
   sudo /var/ossec/bin/agent_control -l                   # lab-win ... Active
   ```

> **Uwaga — „Never connected".** Zaraz po rejestracji agent może przez kilka
> sekund pokazywać się jako `Never connected`: enrollment (1515) już przeszedł, ale
> połączenie danych (1514) jeszcze nie. Odczekaj chwilę i powtórz `agent_control -l`
> — przeskoczy na `Active`. Jeśli utknie, sprawdź port 1514 (`Test-NetConnection`)
> i log agenta (`Unable to connect`).

> **Pole `IP: any`.** `agent_control -l` w kolumnie IP pokazuje *ograniczenie
> adresu z rejestracji*, nie bieżący adres. `any` = agent może łączyć się z
> dowolnego IP (rejestrowaliśmy bez `WAZUH_AGENT_IP`, wygodne przy DHCP). Żywy
> adres: `agent_control -i <ID>` albo dashboard.

![Krok W — oba agenty (lab-linux, lab-win) Active](./screeny/sesja1/krok-w-agenty-active.png)

---

## Krok T — zdarzenia testowe (czy wykrywanie działa)

Cel: sprawdzić, że zdarzenie z agenta rzeczywiście dojeżdża do managera, staje się
alertem i jest widoczne w dashboardzie. Najprostszy, bezpieczny test to **nieudane
logowanie** — nic nie psuje, a generuje czytelny alert.

### T-Linux (na `lab-linux`)

1. Upewnij się, że jesteś **na agencie**, nie na serwerze:
   ```bash
   hostname        # ma pokazać np. k3s-master, NIE wazuh-srv
   ```
2. Wywołaj nieudane logowanie nieistniejącego użytkownika:
   ```bash
   ssh secopslab_zlyuser@localhost
   ```
   Wpisz byle hasło (logowanie się nie uda), powtórz 2–3 razy, `Ctrl+C`.
3. Weryfikacja na **serwerze**:
   ```bash
   sudo grep -B4 "secopslab_zlyuser" /var/ossec/logs/alerts/alerts.log | grep -A4 "lab-linux"
   ```
   Szukasz `Rule: 5710 (level 5) -> 'sshd: Attempt to login using a non-existent user'`.

### T-Windows (na `lab-win`)

1. W PowerShell **jako Administrator** wywołaj nieudane logowanie (bez blokowania
   ekranu — `Win+L` w VMware przechwytuje host):
   ```powershell
   $u = "secopslab_zlyuser"
   $p = ConvertTo-SecureString "zleHaslo123!" -AsPlainText -Force
   $cred = New-Object System.Management.Automation.PSCredential($u, $p)
   Start-Process cmd.exe -Credential $cred -ErrorAction SilentlyContinue
   ```
   Błąd „Nazwa użytkownika lub hasło są niepoprawne" = sukces (powstało Event 4625).
   Powtórz 2–3 razy.
2. (Diagnostyka) sprawdź, że Windows zapisał zdarzenie:
   ```powershell
   Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625} -MaxEvents 5 | Format-Table TimeCreated, Id -Auto
   ```
   Pusto? Włącz audyt nieudanych logowań i powtórz:
   ```powershell
   auditpol /set /subcategory:"Logon" /failure:enable
   ```
3. Weryfikacja na **serwerze**:
   ```bash
   sudo grep "(lab-win)" /var/ossec/logs/alerts/alerts.log | tail
   ```
   Szukasz `Rule: 60122 (level 5) -> 'Logon Failure - Unknown user or bad password'`.

### Gdzie to zobaczyć w dashboardzie

Menu ☰ → **Threat Hunting** → zakładka **Events**. Ustaw time picker na **Last 1 hour**.
W pasku **Search** (DQL) wpisz np. `agent.name: lab-win` albo `rule.id: 5710`.
W panelu **Available fields** dodaj kolumny `agent.name`, `rule.id`, `rule.description`,
`rule.level` — wtedy od razu widać, z której maszyny i jaka reguła. Kliknij ▸ przy
wierszu, by rozwinąć pełny dokument (`data.srcip`, `agent.name`, mapowania MITRE/PCI/NIST).

> **Pułapki.** `alerts.log` rotuje się o północy (archiwum w
> `/var/ossec/logs/alerts/RRRR/Mies/`). Czas zdarzeń Windows bywa w **UTC** —
> test z `09:09` lokalnie może w logu figurować jako `08:09`. „Pusty" dashboard to
> najczęściej za wąski **zakres czasu** albo zbyt restrykcyjne filtry.

![Krok T — lab-linux (5710)](./screeny/sesja1/krok-t-linux-events.png)
![Krok T — lab-win (60122)](./screeny/sesja1/krok-t-windows-events.png)

---

## Krok E — awarie enrollment (jak czytać błędy rejestracji)

Celowo psujemy rejestrację na trzy sposoby, żeby nauczyć się rozpoznawać błędy.
Używamy `agent-auth` (ręczny enrollment) z nazwą testową `lab-linux-test` — przy
błędzie działający agent `lab-linux` zostaje nietknięty, a nieudana próba niczego
nie rejestruje.

> Narzędzie: `/var/ossec/bin/agent-auth -m <adres> -A <nazwa> -G <grupa> -P <hasło>`.

Dla podglądu reakcji serwera warto w drugiej sesji SSH do **serwera** trzymać:
```bash
sudo tail -f /var/ossec/logs/ossec.log      # Ctrl+C by przerwać
```

### E1 — zły adres managera
Na **lab-linux**:
```bash
sudo /var/ossec/bin/agent-auth -m 192.168.180.199 -A lab-linux-test -P '<HASLO_REJESTRACJI>'
```
Wynik agenta: `ERROR: (1208): Unable to connect to enrollment service at
'[192.168.180.199]:1515'`. Serwer **milczy** (żądanie nie dotarło).
Przyczyna: zły/nieosiągalny adres, albo port 1515 zablokowany, albo manager nie
działa. Naprawa: poprawny `-m`, sprawdzić `nc -zv 192.168.180.142 1515`.

### E2 — złe hasło rejestracji
```bash
sudo /var/ossec/bin/agent-auth -m 192.168.180.142 -A lab-linux-test -P 'tojestzlehaslo'
```
Wynik agenta: `ERROR: Invalid password. Unable to add agent (from manager)`.
Tym razem adres jest dobry, więc żądanie **dociera** — serwer odrzuca uwierzytelnienie.
Przyczyna: hasło inne niż w `/var/ossec/etc/authd.pass`. Naprawa: właściwe hasło.

### E3 — nieistniejąca grupa
Hasło wczytujemy „po cichu" (żeby nie trafiło do historii powłoki):
```bash
read -rs PASS; echo
sudo /var/ossec/bin/agent-auth -m 192.168.180.142 -A lab-linux-test -G grupa-ktorej-nie-ma -P "$PASS"; unset PASS
```
Wynik agenta: `ERROR: Invalid group: grupa-ktorej-nie-ma. Unable to add agent
(from manager)`. Przyczyna: grupa nie istnieje na managerze. Naprawa: utworzyć ją
(`sudo /var/ossec/bin/agent_groups -a -g <grupa> -q`) albo podać istniejącą.

### Reguła diagnostyczna (najważniejsze z całego ćwiczenia)
- **Serwer milczy** → problem **w drodze** do niego: adres, sieć, port 1515,
  zapora, manager nie działa. Na agencie zwykle kod **1208**. = **E1**.
- **Serwer odpowiada `(from manager)`** → żądanie **dotarło**, ale zostało świadomie
  odrzucone: złe hasło (**E2**) lub zła grupa (**E3**).

> Bezpieczeństwo: hasło w `-P '…'` trafia do historii powłoki. Po testach:
> `history -c && history -w`. Dlatego w E3 używamy `read -rs`.

![E1 — zły adres (1208, serwer milczy)](./screeny/sesja1/krok-e1-zly-adres.png)
![E3 — nieistniejąca grupa](./screeny/sesja1/krok-e3-zla-grupa.png)
