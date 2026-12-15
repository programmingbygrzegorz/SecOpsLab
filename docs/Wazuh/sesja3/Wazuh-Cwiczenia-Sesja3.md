# Wazuh — Sesja 3: Bezpieczeństwo serwera i platformy Wazuh

**Karta ćwiczeń** (własne opracowanie na bazie szkolenia Wazuh Expert — Rewolucje,
sesja 3). Temat: jak zabezpieczyć **samego Wazucha** — uprawnienia, hasła, API,
zaporę, SELinux/AppArmor i backup.

> **Kontekst labu.** Instalacja **all-in-one** na `wazuh-srv` (`192.168.180.142`),
> agenci: `lab-linux` (k3s-master), `lab-win`, `DC01`. W all-in-one wszystkie
> komponenty gadają po `localhost`, więc część ćwiczeń „sieciowych" jest
> teoretyczna — opisana pod przyszły klaster.
>
> **Zasada przewodnia (powtarzana przez prowadzącego):** minimalizacja powierzchni
> ataku i **zero trust** — Wazuh to „zlepek" usług (OpenSearch/Elastic + manager +
> dashboard), każda ma swoje porty, konta i interfejsy.

---

## Pojęcia na start

- **Trzy rodzaje tożsamości:** operator dashboardu, konta techniczne (indexer ↔
  dashboard ↔ filebeat), klient **API**.
- **Dwa niezależne systemy uprawnień:**
  1. **Server management → Security** — role w **dashboardzie/API** Wazucha
     (użytkownicy `wazuh`, `wazuh-wui`, role, polityki, role mapping, `run_as`).
  2. **Indexer management → Security** — role w **indeksie** (internal users, roles,
     permissions) — czyli dostęp do samych danych.
- **DLS / FLS:** Document Level Security (które **wiersze/alerty** widać) i Field
  Level Security (które **pola**). Egzekwowane na indekserze.
- **Porty:** `443` dashboard, `1514` agent→manager (logi), `1515` enrollment
  (rejestracja), `55000` API Wazucha, `9200` indexer (OpenSearch/Elastic).

---

## Ćw.1 — Przegląd i reset haseł platformy

**Cel:** zobaczyć wszystkie konta techniczne i bezpiecznie zmienić hasło.

**Kroki:**
1. Rozpakuj `wazuh-install-files.tar` (powstaje przy instalacji) i wylistuj konta:
   skrypt `wazuh-passwords.*` pokazuje m.in. `admin`, `kibanaserver`, `kibanaro`,
   `logstash`, `wazuh`, `wazuh-wui`.
2. Znajdź narzędzie `wazuh-passwords-tool.sh` (zwykle w
   `/usr/share/wazuh-indexer/...`). Zobacz `--help`.
3. Zmień hasło **jednego** użytkownika (np. `wazuh-wui`) albo wygeneruj wszystkie:
   `-A` / `--change-all`.
4. Restart dashboardu.

**Weryfikacja:** logowanie do dashboardu działa po zmianie; stare hasło odrzucone.

> **Zasada:** konta `admin` **nie usuwamy** (psuje się platforma) — zostawiamy z
> długim hasłem, a do pracy tworzymy konto imienne (Ćw.2).

---

## Ćw.2 — Konto imienne analityka SOC (read-only)

**Cel:** oddzielny, imienny użytkownik, który **tylko czyta** alerty.

**Kroki:**
1. **Indexer management → Security → Internal users:** utwórz `soc-analityk`
   (login + hasło).
2. **Roles:** utwórz rolę `soc-ro` z uprawnieniem tylko do odczytu indeksów
   `wazuh-alerts-*`.
3. **Role mapping:** zmapuj `soc-analityk` → `soc-ro`.
4. Zaloguj się nowym kontem.

**Weryfikacja:** `soc-analityk` widzi alerty, ale nie może nic zmieniać ani
wejść w Dev Tools z komendami zapisu.

> Konfigurację ról trzymaj w formie **JSON** (eksport/import) — łatwiej wersjonować
> niż przeklikiwać menu.

---

## Ćw.3 — `run_as: true` (dashboard podszywa się pod użytkownika)

**Cel:** żeby API działało w kontekście zalogowanego użytkownika, a nie zawsze admina.

**Kroki:**
1. Edytuj `/usr/share/wazuh-dashboard/data/wazuh/config/wazuh.yml`.
2. Ustaw `run_as: true`.
3. Restart dashboardu.

**Weryfikacja:** zalogowany `soc-analityk` w widoku agentów/API widzi tylko to, na
co pozwala jego rola; przy `run_as: false` każdy działałby jako admin.

---

## Ćw.4 — DLS i FLS: ograniczenie po grupie i ukrycie pola

**Cel:** operator widzi alerty **tylko swojej grupy** i bez wybranego pola.

**Kroki:**
1. Dodaj agentowi etykietę w `agent.conf` (lub w grupie), np.
   `agent.labels.group = team-A` — **alert musi nieść tę etykietę**, samo
   przypisanie do grupy w menedżerze nie wystarcza.
2. W indekserze utwórz rolę `team-a-ro` z **DLS**:
   filtr `agent.labels.group: "team-A"`.
3. Dodaj **FLS**: wyklucz np. pole `agent.name`.
4. Zmapuj testowego użytkownika na tę rolę.

**Weryfikacja:** użytkownik widzi tylko alerty `team-A`, a pole `agent.name` jest
ukryte.

---

## Ćw.5 — Zabezpieczenie rejestracji agentów (`authd.pass`)

**Cel:** nie przyjmować „z ulicy" każdego agenta.

**Kroki:**
1. Na managerze w `/var/ossec/etc/ossec.conf`, sekcja `<auth>`: ustaw
   `<use_password>yes</use_password>`.
2. Wpisz hasło do `/var/ossec/etc/authd.pass` (standardowo pusty/nieaktywny).
3. Na agencie podaj to samo hasło (Linux: `authd.pass`; Windows:
   `ossec-agent\authd.pass`; Mac: `/Library/Ossec/etc/authd.pass`).
4. Restart managera i agenta.

**Weryfikacja:** agent z poprawnym hasłem rejestruje się, bez hasła — odrzucony.

> **Lepsze niż hasło:** ogranicz port `1515` na **zaporze** do znanych adresów.
> Bez hasła wrogi agent zaciągnie domyślny config (`merged.mg`) i pozna fragment
> Twojej konfiguracji (zwiększa powierzchnię ataku). W Wazuh 5 rejestracja
> przechodzi na TLS.

---

## Ćw.6 — Grupy agentów i dystrybucja konfiguracji

**Cel:** zrozumieć `agent_groups`, `agent.conf` i `merged.mg`.

**Kroki:**
1. Wylistuj grupy i przypisania: `/var/ossec/bin/agent_groups -l`.
2. Utwórz grupę `team-A` i dodaj do niej np. `lab-win`.
3. W `/var/ossec/etc/shared/team-A/agent.conf` dodaj drobny check (np. `<wodle>`
   sprawdzający, czy działa Defender/usługa).
4. Na agencie podejrzyj zaciągnięty `merged.mg` (katalog `shared`).

**Weryfikacja:** agent z `team-A` zaczyna wysyłać dodatkowe informacje; agent w
`default` ich nie ma.

---

## Ćw.7 — Proaktywny monitoring + powiadomienia na Slack

**Cel:** monitor per query → trigger → akcja (webhook), z progiem i bez „alert fatigue".

**Kroki:**
1. **Incoming webhook:** na Slacku utwórz aplikację, włącz *Incoming Webhooks*,
   skopiuj URL `https://hooks.slack.com/services/...`.
2. Test z serwera: `curl -X POST -H 'Content-type: application/json'
   --data '{"text":"test z Wazucha"}' <WEBHOOK_URL>` → wiadomość wpada na kanał.
3. W dashboardzie (**Alerting**): utwórz **Notification channel** (Slack) i
   **Per query monitor** na indeksie `wazuh-alerts-*`.
4. **Trigger** z progiem, np. „≥ 5 trafień w 10 s" dla ważnej reguły; **Action** →
   kanał Slack.
5. Dodaj **drugi kanał** (np. `ntfy.sh`) jako zapas.

**Weryfikacja:** sztuczny alert wywołuje wiadomość; błahe zdarzenia **nie** krzyczą.

> **Alert fatigue:** za dużo powiadomień = nikt ich nie czyta. Wazuh ma być „cichy"
> — to monitoring **bezpieczeństwa**, nie aplikacji (logi webowe → WAF, nie Wazuh).
> Rozważ `action throttling` (akcja max raz na X) i `composite monitors`.

---

## Ćw.8 — API Wazucha (token bearer) i Dev Tools

**Cel:** uwierzytelnić się do API i wykonać operację; poznać konsolę OpenSearch.

**Kroki:**
1. Pobierz token:
   `curl -u <user>:<pass> -k -X POST "https://<WAZUH_IP>:55000/security/user/authenticate"`.
2. Użyj `Authorization: Bearer <token>` do operacji, np. zmiana hasła:
   `PUT /security/users/<id>` z ciałem JSON `{"password":"<nowe>"}`.
3. W dashboardzie **Dev Tools**: `GET _cat/indices`, potem wyszukaj alert:
   `GET wazuh-alerts-*/_search` z filtrem po `rule.id: 5710`.

**Weryfikacja:** API zwraca dane; w Dev Tools widać indeksy i konkretny alert.

> Pod spodem to **OpenSearch/Elastic** — dashboard to tylko nakładka. Dlatego port
> `9200` i API `55000` traktujemy ostrożnie (Ćw.9).

---

## Ćw.9 — Zapora (nftables): deny-all, potem whitelist

**Cel:** wpuścić tylko to, co konieczne. (Na nowym Debianie jest **nftables**, nie iptables.)

**Model ruchu do opisania przed konfiguracją:**

| Kto | Port | Dokąd | Reguła |
|---|---|---|---|
| admin (sieć wewn.) | TCP 443 | dashboard | whitelist IP/VLAN |
| agent | TCP 1514 | manager (logi) | whitelist, jeśli znamy sieci |
| nowy agent | TCP 1515 | enrollment | wąsko; port można otwierać na czas |
| integracja | TCP 55000 | API Wazucha | **silny** whitelist lub nie wystawiać |
| filebeat/dashboard | TCP 9200 | indexer | nie wystawiać na zewnątrz |

**Kroki:**
1. Zasada: **najpierw zablokuj wszystko**, potem dopuszczaj.
2. Dopuść 443 z sieci admina, 1514 z sieci agentów, 1515 wąsko.
3. `55000` i `9200` ogranicz do niezbędnego minimum (w all-in-one i tak localhost).

**Weryfikacja:** agenci dalej się łączą; `9200`/`55000` niedostępne z zewnątrz.

> **Dlaczego to ważne:** klasyczny błąd to wystawiony `9200` (OpenSearch/Elastic)
> bez uwierzytelniania → wyciek/nadpisanie danych. Rozważ overlay **WireGuard** dla
> ruchu agentów (zero trust).

---

## Ćw.10 — SELinux / AppArmor (świadomość) + Backup + Zgodność

**Cel:** zrozumieć izolację procesu i zrobić sprawdzalny backup.

**Kroki:**
1. **MAC:** sprawdź status `AppArmor` (Debian/Ubuntu) lub `SELinux` (RHEL/Fedora)
   — `aa-status` / `sestatus`. Idea: zakładamy, że agent **może zostać przejęty**,
   więc polityka ogranicza, co binarka może czytać/uruchamiać/zapisywać.
   (Dla zainteresowanych: `Landlock` — sandbox w user space.)
2. **Backup** wg guidebooka Wazucha: zabezpiecz konfigurację i dane (manager:
   `/var/ossec` + certy/konfigi indexera/dashboardu; agent: `/var/ossec`).
   Użyj **Borg/Restic/rdiff/rclone** (przyrostowy, szyfrowany), nie samego `rsync`.
3. **Test restore:** odtwórz kopię i **uruchom** Wazucha — backup liczy się dopiero,
   gdy odtworzenie działa.
4. **Zgodność:** w agencie zobacz zakładkę zgodności (CIS/PCI DSS) — Wazuh daje to
   „out of the box"; pod NIS2/UKSC pomaga zbierać dowody (ale to nie plug-and-play).

**Weryfikacja:** backup odtwarza działającą instancję; widok zgodności pokazuje
kontrolki.

---

## Dla chętnych (teoria / przyszły klaster)

- **mTLS** między komponentami i do integracji wystawionych na zewnątrz.
- **SSO / katalog:** integracja z LDAP/AD, Google, Entra ID, Okta, **Keycloak** przez
  `opensearch-security` (`config.yml`) + SAML; na końcu `indexer-security-init` i
  `role mapping`. Pamiętaj: centralne logowanie to też **koszt utrzymania**.
- **Własny dekoder** dla „dziwnego" softu (log niestandardowy) — test w
  `/var/ossec/bin/wazuh-logtest`, reguła w `local_rules.xml`.

---

## Następna sesja (zapowiedź)

Reagowanie na incydenty, symulacja ataków vs agenci, reguły wykluczeń, więcej SCA,
wykrywanie podatności, **CTI** i bezpieczeństwo kontenerów.
