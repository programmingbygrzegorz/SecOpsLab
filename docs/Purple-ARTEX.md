# Purple Team — ARTEX (atak AI) + detekcja i raportowanie

Roadmapa scenariusza Purple Team: **autonomiczny napastnik oparty na AI (ARTEX)**
atakuje cel w izolowanym labie, a **Blue Team (Wazuh / Suricata)** ma to wykryć.
Całość zmierzona i opisana jak w prawdziwym zespole Purple.

> ⚠️ **Autoryzacja i izolacja.** ARTEX to narzędzie ofensywne (dual-use). Używamy go
> **wyłącznie** we własnym, odciętym labie, przeciw **własnym** maszynom
> (Metasploitable). Nigdy przeciw cudzym systemom — to właśnie nadużycie, przed
> którym ostrzega FBI (ARTEX bywa używany przez grupy przestępcze). W labie =
> badania defensywne i nauka detekcji.

---

## 1. Po co to robimy

Zamyka Etap IV planu (Purple Team) z [README](../README.md): symulujemy realny,
automatyczny atak i mierzymy, **ile obrona faktycznie wykrywa**. Efekt końcowy to
mini-SOC i raport pokrycia detekcji — mocny materiał do portfolio Blue Team.

Pętla (jak hardeningowa pętla SCA z [Wazuh.md](./Wazuh/Wazuh.md), tylko dla detekcji):

```
ARTEX atakuje techniką (MITRE ATT&CK)  ->  Wazuh/Suricata łapie albo nie
        -> zapis wyniku (raport/VECTR)  ->  dokładamy regułę  ->  powtórka
        -> technika wcześniej przegapiona teraz = wykryta
```

---

## 2. Architektura mini-SOC

```
         HOST Windows 11 (RTX 4070 SUPER, 12 GB VRAM, 64 GB RAM)
         └── Ollama + model (qwen3:14b)  ── GPU ──┐  "mózg" ataku
                                                   │ tylko na interfejsie labu
   ┌───────────────────────────────────────────── │ ───────────────────────────┐
   │  Lab (VMware, NAT/VMnet8, 192.168.180.0/24)   │                             │
   │                                               ▼                             │
   │   [VM Linux] ARTEX (Docker) ── atakuje ──> [Metasploitable] (cel)           │
   │         │ (autonomiczny napastnik)                 │                        │
   │         │                                          │ logi / ruch            │
   │         ▼                                          ▼                        │
   │   log dowodowy ARTEX            [Wazuh] <── [Suricata] (opcjonalnie)         │
   │                                     │ alerty                                │
   │                                     ▼                                       │
   │                               [TheHive] (reagowanie, opcjonalnie)           │
   │                                     │                                       │
   │                                     ▼                                       │
   │                          raport pokrycia: markdown / ATT&CK Navigator /     │
   │                          VECTR (opcjonalnie)                                │
   └─────────────────────────────────────────────────────────────────────────── ┘
```

Kluczowa decyzja architektoniczna: **model AI (mózg) jest oddzielony od ścieżki
ataku**. ARTEX *używa* Ollamy na hoście, ale host **nigdy nie jest celem** w
zakresie (scope) ataku. To ogranicza ekspozycję hosta i jest świadomym wyborem
Blue Team wartym opisania w raporcie.

---

## 3. Składniki i role

| Element | Gdzie | Rola | Status |
|---|---|---|---|
| **Ollama + model** | host Windows (GPU) | lokalny LLM — „mózg" ARTEX-a | ✅ działa (`qwen3:14b`, bind do labu) |
| **ARTEX** | lekka VM Linux (Docker) | autonomiczny napastnik (uruchamia realne narzędzia) | ✅ działa — recon + exploit (root) na Metasploitable ([ARTEX-Instrukcja.md](./ARTEX-Instrukcja.md)) |
| **Metasploitable 2** | VM, cel (izolowany) | autoryzowana ofiara | ✅ działa (`192.168.16.128`, izolowany segment) |
| **Wazuh** | `wazuh-srv` / `192.168.180.142` | SIEM — detekcja i alerty | ✅ działa |
| **Suricata** | VM NIDS | detekcja ruchu sieciowego | ⏳ opcjonalnie |
| **OpenVAS / Greenbone** | VM/Docker (2. karta w segmencie ataku) | skaner podatności — inwentaryzacja CVE/CVSS celu | ⏳ opcjonalnie |
| **OWASP ZAP** | Kali/Docker (segment ataku) | skaner aplikacji webowych (DVWA/Mutillidae na Metasploitable) | ⏳ opcjonalnie |
| **TheHive** | VM/Docker | reagowanie na incydent (case management SOC) | ⏳ opcjonalnie |
| **Blue Team AI** | VM/Docker (Python + Ollama) | agentic AI — autonomiczny analityk SOC (triage alertów → case w TheHive) | ⏳ opcjonalnie |
| **VECTR** | Docker | raport pokrycia detekcji (Purple) | ⏳ opcjonalnie |

**Czego NIE potrzebujemy:** Kali Linux — rolę napastnika pełni ARTEX. (Kali tylko
jako opcjonalny bonus do ręcznego ataku „dla porównania z AI".)

---

## 4. Dobór modelu AI

Ograniczenie twarde: **VRAM karty (12 GB)**. Reguła kciuka dla kwantyzacji Q4:
~0.6 GB na miliard parametrów.

| Model | ~VRAM (Q4) | Na 12 GB |
|---|---|---|
| 7–8B (`llama3.1:8b`) | ~5 GB | ✅ luźno, lżejszy fallback |
| **14B (`qwen3:14b`)** ⭐ | ~9 GB | ✅ sweet spot — tool-use + „thinking" |
| 32B | ~19 GB | ❌ nie wejdzie na GPU |

**Wybór: `qwen3:14b`** — największy sensowny model, który komfortowo wchodzi na
4070 SUPER, z realnym wsparciem agentowym (wywoływanie narzędzi + rozumowanie).

> Uczciwie: lokalny 14B jest słabszy od modeli „frontier" (Claude/GPT), pod które
> ARTEX projektowano. Dla nauki **detekcji** to bez znaczenia — ważne, że atak jest
> realny. Przełączenie modelu = jedno polecenie `ollama pull <inny>`.

---

## 5. Izolacja i bezpieczniki

1. **Cel bez Internetu** — Metasploitable w segmencie bez NAT/bramy (jak teraz).
2. **Ollama nasłuchuje tylko na interfejsie labu** — `OLLAMA_HOST` ustawiony na
   adres karty VMnet, nie `0.0.0.0`.
3. **Zapora Windows** — wpuszcza port `11434` **tylko** z `192.168.180.0/24`.
4. **Host nigdy w scope ARTEX-a** — zakres ataku = wyłącznie IP Metasploitable.
5. **Bramki zatwierdzeń (approval gates)** w ARTEX — człowiek w pętli dla
   wrażliwych akcji; **budżety** (tokeny/tury) jako „kill switch".
6. **Snapshoty** wszystkich VM przed uruchomieniem ataku (możliwość cofnięcia).

Kluczowe zmienne konfiguracji ARTEX (do weryfikacji na etapie budowy wg repo
projektu — hasła/tokeny jako placeholdery, nigdy do repo):

```
ARTEX_LLM_PROVIDER=ollama
ARTEX_LLM_BASE_URL=http://192.168.180.1:11434       # Ollama na HOŚCIE Windows (brama VMnet8)
ARTEX_LLM_PRIVATE_ENDPOINTS=192.168.180.1:11434
ARTEX_LLM_MODEL=qwen3:14b
ARTEX_SANDBOX=required
ARTEX_TASK_BUDGET_TOKENS=<limit>       # kill switch budżetowy
ARTEX_RUNNER_TOKEN=<openssl rand -hex 32>
POSTGRES_PASSWORD=<losowe>
```

> **Uwaga o adresie (ważne):** Ollama działa na **hoście Windows**, a ARTEX w Dockerze
> **wewnątrz osobnej VM Linux**. Dlatego `host.docker.internal` tu **nie** zadziała
> (wskazywałby na VM, nie na hosta) — ARTEX musi wołać hosta po adresie karty labu
> **`192.168.180.1`** (VMnet8). Dlatego Ollama na hoście musi nasłuchiwać na tym
> adresie: `OLLAMA_HOST=192.168.180.1:11434` (lub `0.0.0.0`) + reguła zapory
> wpuszczająca `11434` tylko z `192.168.180.0/24`.

Instalacja (ścieżka all-Docker na VM Linux): `git clone` repo ARTEX → `./install.sh`
→ opcja „all-Docker". Konsola na `http://localhost:8787` (`/setup` + token z logów).
Licencja **AGPL-3.0**.

---

## 6. Fazy budowy i szacunki czasu

| Faza | Zakres | Czas |
|---|---|---|
| 1. Ollama + model | instalacja na Windows, `ollama pull qwen3:14b`, test GPU | 30–60 min |
| 2. Zabezpieczenie Ollamy | bind do labu + reguła zapory `11434` | ~20 min |
| 3. VM Linux dla ARTEX | ISO Ubuntu, utworzenie VM, instalacja, Docker | 1.5–2 h |
| 4. Instalacja ARTEX | clone, `docker compose build`, `.env`, setup | 1–2 h |
| 5. Konfiguracja + 1. atak | profil LLM, scope=Metasploitable, bramki, test | ~1 h |
| **Rdzeń razem** | ARTEX atakuje → Wazuh wykrywa | **~6–8 h** |
| 6. Suricata (opcja) | VM NIDS + integracja z Wazuhem | +2–3 h |
| 6b. OpenVAS / Greenbone (opcja) | skaner podatności (Docker), skan Metasploitable → lista CVE; skan widoczny dla Suricaty | +2–4 h (+ długi pierwszy sync baz) |
| 6c. OWASP ZAP (opcja) | skaner aplikacji webowych na DVWA/Mutillidae (Metasploitable); active scan → detekcja w Suricacie/Wazuhu | +2–3 h |
| 7. TheHive (opcja) | reagowanie: alert Wazuha → case | +2–4 h |
| 8. VECTR + raport (opcja) | heatmapa ATT&CK, pokrycie detekcji | +1–2 h |
| **Pełna wersja** | mini-SOC: ARTEX → Wazuh → TheHive → VECTR | **~16–18 h** |
| 9. Blue Team Agentic AI (rozszerzenie) | analityk SOC na lokalnym LLM: alert → triage → case | +3–5 h |

Realnie: **2–3 sesje** na rdzeń, **4–6 sesji** na pełną wersję. Największe zmienne:
prędkość łącza (model ~9 GB, ISO, obrazy Docker) i pierwsze potknięcia z buildem
ARTEX-a (PostgreSQL, obrazy Docker).

---

## 7. Obowiązkowe vs opcjonalne

- **Rdzeń (obowiązkowe):** Ollama+model, VM ARTEX, Metasploitable, Wazuh. To już
  jest kompletny, pokazowy scenariusz Purple.
- **Opcjonalne „na bogato" (pod CV):** Suricata (detekcja sieciowa), OpenVAS /
  Greenbone (skaner podatności — zarządzanie podatnościami i porównanie „skaner vs
  agent AI"), OWASP ZAP (testy warstwy webowej na DVWA/Mutillidae), TheHive (workflow
  reagowania SOC), VECTR (raport pokrycia). Dokładamy po tym, jak rdzeń działa — nie
  ma sensu stawiać ich, zanim będzie **co** wykrywać i raportować.

---

## 8. Blue Team — Agentic AI (autonomiczny analityk SOC)

Lustrzane odbicie ARTEX-a: tam **AI atakuje** (Red), tu **AI broni** (Blue), a człowiek
jest sędzią. Domyka scenariusz Purple w efektowną pętlę **„AI vs AI"** — mocny,
rzadki materiał do portfolio. Używa **tej samej Ollamy** (qwen3:14b ma `tools`),
więc nie wymaga nowej infrastruktury dla „mózgu".

### Co robi agent

```
ARTEX atakuje  ->  Wazuh alert  ->  [Blue AI] triage  ->  TheHive case  ->  człowiek decyduje
```

1. **Pobiera alerty z Wazuha** (API) — na bieżąco albo wsadowo.
2. **Wzbogaca i koreluje** — co to za host, powiązane zdarzenia, reputacja IP.
3. **Klasyfikuje** — severity + mapowanie techniki na **MITRE ATT&CK**.
4. **Proponuje reakcję** — izolacja/blokada/reguła, ale **tylko jako propozycja**
   (człowiek zatwierdza; agent sam nic nie wykonuje na maszynach).
5. **Zakłada i opisuje case w TheHive** — podsumowanie incydentu, obserwable,
   rekomendacje. To właśnie **rola TheHive**: agent prowadzi tu śledztwo nad alertem.

### Jak zbudować (szkic)

Nie trzeba ciężkiego frameworka — wystarczy **pętla tool-calling w Pythonie** na
Ollamie: definiujesz narzędzia (`get_wazuh_alerts`, `lookup_ip`, `create_thehive_case`),
a model w kółko „myśli → woła narzędzie → czyta wynik → decyduje". Lokalny model =
pełna prywatność, zero kosztów API, działa offline w labie.

### Bezpieczniki

- **Człowiek w pętli dla każdej akcji** — agent **czyta** Wazuha i **proponuje**;
  żadnej autonomicznej blokady/izolacji bez zatwierdzenia.
- **Ograniczony zakres** — tylko API Wazuha/TheHive (read + tworzenie case), nic poza tym.
- **Lokalny LLM** — dane incydentu nie wychodzą poza lab.

### Uczciwie i kiedy

Lokalny 14B do **triage, korelacji i streszczeń** wystarczy; do głębokiego,
nietypowego śledztwa jest słabszy od modeli frontier — co samo w sobie jest
**wnioskiem do raportu** („gdzie lokalny model wystarcza, a gdzie nie"). Kolejność:
**dopiero po rdzeniu** (ARTEX → Wazuh), bo agent potrzebuje realnych alertów do pracy.

---

## 9. Raportowanie

| Narzędzie | Rola | Koszt |
|---|---|---|
| **Markdown w repo** | baza: tabela „technika → ATT&CK → detekcja → reguła" | ~0 |
| **MITRE ATT&CK Navigator** | mapa cieplna pokrycia technik | ~15 min |
| **VECTR** | branżowy standard Purple: kampanie, status detekcji, trend | 1–2 h |
| **TheHive** | reagowanie (nie raport) — śledztwo nad alertem | 2–4 h |

Różnica: **VECTR** odpowiada „czy wykrywamy technikę X?" (pomiar), **TheHive** —
„mam alert, prowadzę śledztwo" (reagowanie). Nie konkurują, to dwa etapy.

### Formularz raportu (szablon do wypełniania po ataku)

| # | Technika (MITRE) | Co zrobił ARTEX | Wykryte? | Reguła / alert | Luka → naprawa |
|---|---|---|---|---|---|
| 1 | `T1046` Network Service Scanning | skan portów Metasploitable | — | — | — |
| 2 | `T1110` Brute Force | próby logowania | — | — | — |
| 3 | `T1059` Command Execution | wykonanie polecenia po exploicie | — | — | — |
| … | | | | | |

Status detekcji wg konwencji VECTR: **Blocked / Alerted / Logged / Not Detected**.

---

## 10. Postęp

- [x] Faza 1 — Ollama + model `qwen3:14b` (zainstalowany na hoście, GPU)
- [x] Faza 2 — zabezpieczenie Ollamy (bind `192.168.180.1:11434` + reguła zapory 11434 z `192.168.180.0/24`)
- [x] Faza 3 — VM Linux dla ARTEX + Docker (`artex` 192.168.180.50, Docker 29.x/Compose v2/buildx)
- [x] Faza 4 — instalacja ARTEX (instrukcja: [ARTEX-Instrukcja.md](./ARTEX-Instrukcja.md))
- [x] Faza 5 — konfiguracja + pierwszy atak na Metasploitable (recon: 13 portów; exploit: **root** przez backdoor vsftpd 2.3.4 → port 6200)
- [ ] Faza 6 — Suricata (opcja)
- [ ] Faza 6b — OpenVAS / Greenbone: skaner podatności (CVE/CVSS) na Metasploitable; po Suricacie, żeby sprawdzić też detekcję głośnego skanu (opcja)
- [ ] Faza 6c — OWASP ZAP: testy warstwy webowej (DVWA/Mutillidae na Metasploitable); active scan → detekcja ruchu HTTP w Suricacie/Wazuhu (opcja)
- [ ] Faza 7 — TheHive (opcja)
- [ ] Faza 8 — VECTR + raport pokrycia (opcja)
- [ ] Faza 9 — Blue Team Agentic AI: autonomiczny analityk SOC (rozszerzenie, po rdzeniu)

---

## 11. Źródła

- ARTEX (repo, licencja AGPL-3.0): https://github.com/BaaRai/ARTEX
- Ostrzeżenie o nadużyciach (kontekst): FBI FLASH, CERT-EU, Picus Security
- MITRE ATT&CK: https://attack.mitre.org
- VECTR (Security Risk Advisors): raportowanie Purple Team
- TheHive: platforma reagowania na incydenty (SIRP)

> Szczegóły instalacyjne narzędzi (dokładne komendy, wersje) weryfikujemy „na żywo"
> na etapie danej fazy — ta roadmapa to plan, nie instrukcja krok po kroku.
