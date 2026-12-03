# Wazuh — formularz ćwiczenia (Sesja 1)

Formularze z ćwiczenia Securitum, wypełniane na bieżąco. Dziennik przebiegu:
[docs/Wazuh.md](./Wazuh.md).

Legenda: `—` jeszcze nie wypełnione, `TODO` do zrobienia.

---

## 3.1 Instalacja serwera

| # | Pole | Wartość |
|---|---|---|
| 1 | Ścieżka i system | A (all-in-one, `wazuh-install.sh -a`), Ubuntu `TODO wersja` |
| 2 | Zasoby (vCPU, RAM, dysk; karta) | `TODO` vCPU / `TODO` RAM / `TODO` dysk; karta **NAT (VMnet8)** |
| 3 | Adres serwera | `192.168.180.142` — **dynamiczny (DHCP)**, może się zmienić po restarcie |
| 4 | Wersja (`wazuh-control info`) | `v4.14.11` (REVISION rc2, TYPE server) |
| 5 | Czas instalacji | — (serwer był już postawiony) |
| 6 | Hasła (gdzie zapisane) | menedżer haseł |
| 7 | Problemy | Maszyna była **Bridged** w starej sieci 192.168.100.0/24; po zmianie sieci hosta stała się nieosiągalna. Naprawa: karta → **NAT**, pełny power off/on, nowy adres 192.168.180.142 |

## 3.2 Weryfikacja serwera

| Nr | Kontrola | Polecenie | Oczekiwane | U mnie |
|---|---|---|---|---|
| 01 | usługi | `systemctl is-active wazuh-manager wazuh-indexer wazuh-dashboard filebeat` | 4× active | ✔ 4× active |
| 02 | Filebeat → indexer | `filebeat test output` | talk to server... OK | ✔ talk to server... OK (7.10.2) |
| 03 | stan indexera | `_cluster/health` | green | ✔ green, 1 węzeł, 23 shardy, 100% aktywnych |
| 04 | indeks alertów | `_cat/indices/wazuh-alerts-*` | dzisiejsza data | ✔ wazuh-alerts-4.x-2026.12.02 (green, 236 dok., 3 shardy) |
| 05 | API | token, GET / | api_version | ✔ token JWT zwrócony — API działa (po rotacji mamy hasło `wazuh-wui`) |
| 06 | certyfikat | `openssl x509 -enddate` | data ważności | ✔ notAfter Nov 29 2036 (~10 lat) |
| 07 | rejestracja z hasłem | `grep 'Accepting connections'` | Using password specified | ✔ Accepting connections on port 1515. Using password specified on file: etc/authd.pass |
| 08 | porty | `ss -tlnp` | 9200 tylko na 127.0.0.1 | 9200 ✔ 127.0.0.1; 1514/1515/443 na 0.0.0.0 (OK); 55000 (API) na 0.0.0.0 — **zablokowany z sieci przez ufw** (potwierdzone w kroku F: deny incoming) |
| 09 | czas | `timedatectl` | synchronized: yes | ✔ synchronized: yes; NTP active |

### Zrzuty weryfikacji (po reinstalacji; hasła zakryte/wycięte)

![Stan klastra — green](./screeny/sesja1/weryfikacja-health-green.png)

![Indeks alertów z dzisiejszą datą](./screeny/sesja1/weryfikacja-indeks-alertow.png)

![Certyfikat ważny do 2036](./screeny/sesja1/weryfikacja-cert-2036.png)

![Porty nasłuchujące](./screeny/sesja1/weryfikacja-porty.png)

![Czas zsynchronizowany](./screeny/sesja1/weryfikacja-czas.png)

## 3.3 Agenty i zdarzenia testowe

| Agent | ID | Grupa | Wersja | Stan | Reguła testu | Poziom | W dashboardzie |
|---|---|---|---|---|---|---|---|
| lab-linux (k3s-master) | 001 | linux | 4.14.11 | Active | 5710 | 5 | ✔ Threat Hunting |
| lab-win (Windows 11) | 002 | windows | 4.14.11 | Active | 60122 | 5 | ✔ Threat Hunting |

> **Zdarzenia testowe (krok T).**
> - **lab-linux:** `ssh secopslab_zlyuser@localhost` (nieistniejący użytkownik) →
>   reguła **5710** „sshd: Attempt to login using a non-existent user", poziom 5,
>   `data.srcip 127.0.0.1`. Widoczne w Threat Hunting → Events (`agent.name: lab-linux`).
> - **lab-win:** nieudane logowanie (`Start-Process -Credential` dla nieistniejącego
>   użytkownika) → zdarzenie Windows **4625**, reguła **60122** „Logon Failure -
>   Unknown user or bad password", poziom 5. Widoczne w Threat Hunting
>   (`agent.name: lab-win and rule.id: 60122`).
> - Na serwerze skorelowane próby dały też regułę **2502** (level 10) „User missed
>   the password more than one time" — Wazuh sam podniósł wagę przy wielu próbach.

![Krok T — lab-linux (reguła 5710) w Threat Hunting](./screeny/sesja1/krok-t-linux-events.png)

![Krok T — lab-win (reguła 60122) w Threat Hunting](./screeny/sesja1/krok-t-windows-events.png)

## 3.4 Diagnoza awarii enrollment

| Nr | Komunikat na agencie | Komunikat na serwerze | Przyczyna | Naprawa |
|---|---|---|---|---|
| E1 (zły adres) | `ERROR: (1208): Unable to connect to enrollment service at '[192.168.180.199]:1515'` | **brak wpisu** (żądanie nie dotarło) | zły/nieosiągalny adres managera (albo zapora na 1515 / manager nie działa) | poprawny `-m 192.168.180.142`; sprawdzić drogę `nc -zv 192.168.180.142 1515` |
| E2 (złe hasło) | `ERROR: Invalid password. Unable to add agent (from manager)` | odrzucenie (authd, `/var/ossec/logs/ossec.log`) — potwierdza to `(from manager)` | błędne hasło rejestracji vs `authd.pass` | użyć właściwego hasła z `/var/ossec/etc/authd.pass` |
| E3 (zła grupa) | `ERROR: Invalid group: grupa-ktorej-nie-ma. Unable to add agent (from manager)` | odrzucenie (authd) — `(from manager)` | grupa nie istnieje na managerze | utworzyć grupę `sudo /var/ossec/bin/agent_groups -a -g <grupa> -q` albo podać istniejącą (`linux`/`windows`) |

> **Reguła diagnostyczna.** *Serwer milczy* → problem w drodze do niego (adres,
> sieć, port 1515, zapora, manager down) = **E1**, kod **1208**. *Serwer
> odpowiada `(from manager)`* → żądanie dotarło, ale zostało świadomie odrzucone
> = **E2/E3** (hasło / grupa). Testy robione `agent-auth` pod nazwą `lab-linux-test`
> (żaden nie zarejestrował agenta — wszystkie padły, nic do sprzątania).

![E1 — zły adres (kod 1208, serwer milczy)](./screeny/sesja1/krok-e1-zly-adres.png)

![E3 — nieistniejąca grupa (odrzucone from manager)](./screeny/sesja1/krok-e3-zla-grupa.png)

## 3.5 Checklista bezpiecznego uruchomienia

| Nr | Kontrola | Status |
|---|---|---|
| 01 | wersja managera zgodna, agenty nie nowsze | ✔ manager v4.14.11 (agenty przypięte) |
| 02 | archiwum instalacyjne usunięte z hosta; hasła unikalne (ścieżka A) | ✔ (dodatkowo wykonana pełna rotacja `wazuh-passwords-tool.sh -a -A`) |
| 03 | kopia klucza root CA poza serwerem | ✔ `wazuh-install-files.tar` w `backup\` (host, poza serwerem), zawiera `root-ca.key` |
| 04 | certyfikaty ważne, SAN zgodny z adresem | ⚠ certy ważne (do 2036) ✔, ale **SAN = tylko `127.0.0.1`** (brak `192.168.180.142`) → ostrzeżenie w przeglądarce przy wejściu po IP. Agentów nie dotyczy (1514 na `client.keys`, nie tych certach). Naprawa: regen certów z IP/nazwą w SAN |
| 05 | rejestracja agentów tylko z hasłem (`authd.pass`) | ✔ (krok R) |
| 06 | zapora: 1514, 1515, 443; 9200 i 55000 zamknięte z sieci | ✔ ufw active: 22/443/1514:1515 ALLOW; 55000 i 9200 zablokowane z sieci (krok F) |
| 07 | imienne konta zamiast wspólnego admina | ⚠ świadoma decyzja labu: konta domyślne (`admin`, `wazuh`, `wazuh-wui`) — w środowisku jednoosobowym wystarczą. Produkcyjnie: konta imienne + RBAC, ograniczenie wspólnego admina |
| 08 | NTP na serwerze i agentach | ✔ serwer (3.2/09); lab-linux `synchronized: yes`, NTP active (CET +0100); lab-win W32Time → `time.windows.com`, stratum 5 (po starcie usługi) |
| 09 | repozytorium wyłączone, agent Linux `hold` | ✔ repo wyłączone; `lab-linux` przypięty (`apt-mark hold wazuh-agent`) |

### Zrzuty 3.5 (weryfikacja)

![SAN certów = 127.0.0.1](./screeny/sesja1/weryfikacja-san-certow.png)

![NTP lab-linux — synchronized: yes](./screeny/sesja1/weryfikacja-ntp-linux.png)

![NTP lab-win — time.windows.com, stratum 5](./screeny/sesja1/weryfikacja-ntp-windows.png)

## 3.6 Notatki do kolejnych sesji

| # | Pole | Wartość |
|---|---|---|
| 1 | Adresy i nazwy | serwer `wazuh-srv` / `192.168.180.142`; agenty: `lab-linux` (k3s worker), `lab-win` (Windows 11); grupy: `linux`, `windows` |
| 2 | Gdzie są sekrety | menedżer haseł (`admin`, `wazuh-wui`); kopia archiwum `wazuh-install-files.tar` z `root-ca.key` w `backup\` na hoście |
| 3 | Co było trudne | Sieć: maszyny były w różnych/mostkowanych sieciach i się nie widziały. Rozwiązanie — wszystkie labowe VM na NAT (VMnet8) |
