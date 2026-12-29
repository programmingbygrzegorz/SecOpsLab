# Plan wdrożenia — Shuffle / SOAR

Plan na **osobną sesję** (poza ćwiczeniami Securitum — nasza własna roadmapa).
Cel: dołożyć do labu warstwę **orkiestracji i automatyzacji reakcji** (SOAR) ponad
tym, co już mamy (Wazuh + Active Response).

> **Status:** plan — jeszcze nie wdrożone. Realny czas: ~3–5 h na sensowny start
> (instalacja + integracja + pierwszy playbook).

---

## 1. Po co to (cel)

- **Active Response** (mamy): odruch lokalny na jednym agencie (kwarantanna, YARA).
- **SOAR / Shuffle** (dokładamy): „mózg" spinający wiele narzędzi w jeden scenariusz —
  wzbogacanie alertu, decyzja, powiadomienie, blokada, zgłoszenie.

Przepływ docelowy:
```
Wazuh (alert) ──▶ Shuffle (workflow / playbook) ──▶ akcje:
                                                     • wzbogacenie (VirusTotal: IP/plik)
                                                     • powiadomienie (ntfy / Slack / e-mail)
                                                     • blokada (Active Response / firewall)
                                                     • zgłoszenie (ticket)
```

## 2. Architektura — gdzie postawić Shuffle

Shuffle to kilka kontenerów (frontend, backend, orborus, opensearch) — **nie** stawiać
na `wazuh-srv` (tam już działa pełny stos Wazuha, konflikt o OpenSearch i RAM).

| Wariant | Opis | Rekomendacja |
|---|---|---|
| **A. Osobna VM „shuffle"** | nowa VM w sieci labu (np. 192.168.180.60), Docker + Shuffle | ✅ **zalecane** — izolacja, czysto |
| B. Docker na artexie | obok agenta | tylko jeśli brak zasobów na nową VM; artex to „cel", mieszanie ról |
| C. Na stacji hosta | Docker Desktop | do szybkiego testu, nie „produkcyjnie" |

**Zasoby VM (wariant A):** 2 vCPU, **4–6 GB RAM**, 30 GB dysk, Ubuntu Server 24.04/26.04.

## 3. Wymagania wstępne

- Nowa VM `shuffle` w sieci labu (stały IP, np. `192.168.180.60`).
- Docker + Docker Compose (`sudo apt install docker.io docker-compose-plugin`).
- Dostęp sieciowy: `wazuh-srv` → `shuffle` (webhook, port 3443/HTTPS).
- (Opcjonalnie) konto **VirusTotal** (darmowy klucz API) do wzbogacania.
- Mamy już z Sesji 3: **ntfy** (powiadomienia) i scenariusz **bruteforce SSH** — baza pod pierwszy playbook.

## 4. Kroki instalacji Shuffle (na VM `shuffle`)

1. **System + Docker:**
   ```bash
   sudo apt update && sudo apt install -y docker.io docker-compose-plugin git
   sudo usermod -aG docker $USER   # przeloguj się
   # wymóg OpenSearch:
   sudo sysctl -w vm.max_map_count=262144
   echo 'vm.max_map_count=262144' | sudo tee /etc/sysctl.d/99-shuffle.conf
   ```
2. **Pobranie i start Shuffle:**
   ```bash
   git clone https://github.com/Shuffle/Shuffle
   cd Shuffle
   # wg oficjalnego README: ustawienie uprawnień katalogu opensearch, potem:
   docker compose up -d
   ```
3. **Pierwsze logowanie:** `https://<IP_shuffle>:3443` → utworzenie konta admina (hasło wpisuje użytkownik).
4. **Weryfikacja:** wszystkie kontenery `Up` (`docker compose ps`), panel się ładuje.

> ⚠️ Skrypt/compose z internetu — przejrzeć przed uruchomieniem (jak zawsze w labie).

## 5. Integracja Wazuh → Shuffle (webhook)

1. W Shuffle: utwórz **workflow**, dodaj trigger **Webhook** → skopiuj jego URL.
2. Na `wazuh-srv` w `ossec.conf` dodaj integrację:
   ```xml
   <integration>
     <name>shuffle</name>
     <hook_url>https://<IP_shuffle>:3443/api/v1/hooks/<ID_webhooka></hook_url>
     <level>7</level>              <!-- wysyłaj alerty od poziomu 7 w górę -->
     <alert_format>json</alert_format>
   </integration>
   ```
3. Restart managera: `sudo systemctl restart wazuh-manager`.
4. Test: wygeneruj alert ≥L7 → sprawdź, czy dotarł do webhooka w Shuffle (Executions).

> `level` dobieramy świadomie (jak w tuningu): za nisko = zalew, za wysoko = cisza.
> Start od 7–10, potem kalibracja.

## 6. Pierwszy playbook (nauka) — „bruteforce SSH → VirusTotal → ntfy"

Idealny na start, bo komponenty już znamy:
1. **Trigger:** webhook z Wazuha, filtr na regułę bruteforce (np. 5712 / grupy `authentication_failures`).
2. **Wyciągnij** `data.srcip` (źródłowy IP atakującego) z alertu.
3. **Wzbogać:** zapytaj VirusTotal o reputację IP (app VirusTotal w Shuffle + klucz API).
4. **Decyzja (if):** jeśli IP „złośliwy" → priorytet wysoki.
5. **Powiadom:** wyślij podsumowanie na **ntfy** (IP, kraj, werdykt VT, liczba prób).
6. *(Opcjonalnie, krok dalej)* **Reakcja:** wywołaj Active Response na Wazuhu → blokada IP (firewall-drop).

## 7. Weryfikacja (pomiar — jak w etapie G)

- Odpal bruteforce z artexa (mamy gotowy scenariusz z Sesji 3).
- W Shuffle: **Executions** → workflow wykonany, kroki zielone.
- Na telefonie: powiadomienie ntfy z werdyktem VirusTotal.
- (Jeśli krok 6) sprawdź, że IP faktycznie zablokowane.

## 8. Mapowanie na nasz lab

| Rola | Host | Uwaga |
|---|---|---|
| SIEM / źródło alertów | `wazuh-srv` (192.168.180.142) | dodajemy `<integration>` |
| SOAR | **nowa VM `shuffle`** (np. 192.168.180.60) | do utworzenia |
| Źródło ataku (test) | `artex` (192.168.180.50) | bruteforce SSH |
| Powiadomienia | ntfy (temat z Sesji 3) | już działa |
| Wzbogacanie | VirusTotal (API) | darmowy klucz |

## 9. Ryzyka / uwagi

- **Zasoby:** Shuffle + OpenSearch są pamięciożerne — nie dokładać do `wazuh-srv`.
- **Sekrety:** klucz VirusTotal i URL webhooka to dane wrażliwe — **nie** commitować do repo.
- **Kolejność:** najpierw sama integracja (alert dociera do Shuffle), potem dopiero playbook.
- **Kalibracja `level`:** zacznij wysoko, obniżaj świadomie (unikaj zalewu webhooka).

## 10. Definicja „gotowe"

- [ ] VM `shuffle` z działającym Shuffle (panel + kontenery Up).
- [ ] Alert z Wazuha dociera do Shuffle (webhook, widoczny w Executions).
- [ ] Pierwszy playbook: bruteforce → VirusTotal → ntfy, zweryfikowany testem.
- [ ] Udokumentowane w dzienniku (`docs/Wazuh/`), sekrety poza repo.

---

*Dalsze kroki roadmapy po Shuffle: OpenVAS/Greenbone (skan podatności), OWASP ZAP (testy aplikacji web).*
