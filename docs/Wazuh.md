# Wazuh — dziennik pracy

Dokumentacja wdrożenia i ćwiczeń z Wazuh w laboratorium SecOpsLab.
Rolę Wazuha w całości projektu opisuje [README](../README.md).

> Dokument żywy — uzupełniamy go w trakcie kolejnych ćwiczeń. Pola `<...>` i `TODO`
> wypełniamy rzeczywistymi wartościami z labu.

---

## Środowisko

| Parametr | Wartość |
|---|---|
| Wersja managera | `TODO` (`wazuh-control info`) |
| Host serwera | `grzegorz@wazuh-srv` |
| Adres serwera `<WAZUH_IP>` | `192.168.180.142` (ens33, NAT/VMnet8) |
| Sieć | `192.168.180.0/24` (NAT) |
| Ścieżka instalacji | all-in-one (`wazuh-install.sh -a`) |
| Dashboard | `https://<WAZUH_IP>` |

### Maszyny

| Rola | Maszyna | System | Nazwa agenta | Grupa |
|---|---|---|---|---|
| Manager | Wazuh VM | Linux | — | — |
| Agent Linux | k3s worker | `TODO` | `lab-linux` | `linux` |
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
- [x] L — agent Linux `lab-linux` na k3s workerze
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
