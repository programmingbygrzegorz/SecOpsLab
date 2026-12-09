# AI Security Automation — plan techniczny (RAG + Agentic AI + n8n)

Plan budowy lokalnego systemu **AI Security Analyst**: agent analizuje alerty Wazuh,
korzysta z własnej bazy wiedzy (RAG) i automatyzuje raportowanie — spięty w n8n,
na lokalnym modelu (Ollama + Qwen3:14b, GPU hosta). To rozwinięcie **Fazy 9** z
[Purple-ARTEX.md](./Purple-ARTEX.md) (Blue Team Agentic AI) do pełnej wersji.

> ⚠️ **Zakres i etap.** To **plan techniczny**, nie instrukcja z gotowymi configami.
> Budujemy **po rdzeniu ARTEX → Wazuh** (agent potrzebuje realnych alertów). Nic nie
> instalujemy na istniejących maszynach bez akceptacji. Wyniki AI = **rekomendacje do
> weryfikacji przez człowieka**, nigdy autonomiczne akcje ofensywne/blokujące.

---

## 1. Cel i trzy filary portfolio

System, nie zbiór instalacji. Trzy najmocniejsze funkcje:

1. **RAG** — AI odpowiada o Wazuh / CVE / MITRE na bazie własnej dokumentacji (z cytowaniem źródeł).
2. **Agentic AI** — agent sam prowadzi wieloetapową analizę alertu, używając kilku narzędzi.
3. **Security Automation** — po teście ARTEX na Metasploitable system analizuje dane i tworzy raport.

**Decyzja architektoniczna (potwierdzona):** najpierw **jeden** dobry agent Security
Analyst → dopiero potem rozbicie na wyspecjalizowanych (Incident / Vulnerability /
Threat Intel). Nie komplikujemy przed pierwszym działającym przepływem.

---

## 2. Ocena architektury i usprawnienia

Koncepcja jest **spójna i sensowna**. Moje korekty:

| Obszar | Uwaga / usprawnienie |
|---|---|
| **Kolejność** | Budować **po** działającej pętli ARTEX → Wazuh — bez realnych alertów agent nie ma czego analizować. |
| **Dysk nowej VM** | Stawiać na **`C:` (wewnętrzny NTFS)**, nie na zewnętrznym USB-SSD (exFAT) — po incydencie rozłączenia to konieczność, nie preferencja. |
| **Jeden agent na start** | Zgoda — specjalizacja agentów to etap „na bogato", później. |
| **Embeddingi** | `nomic-embed-text` (768 wymiarów) — **wymiar kolekcji Qdrant musi się zgadzać** (768), inaczej import padnie. |
| **Wazuh na Metasploitable 2** | Nowoczesny agent się nie postawi (stary OS) → **agentless / syslog**, detekcja po stronie managera + (później) Suricata. |
| **Sprzęt (do poprawy w dok.)** | Realnie **RTX 4070 SUPER** (nie Ti) i **i7-14700KF** — sprawdzone w labie. |

---

## 3. Wydajność — jedyne realne wąskie gardło: VRAM

CPU i RAM mają **ogromny zapas** (28 wątków, 64 GB). Problemem jest **jedno GPU 12 GB**:

- Qwen3:14b zajmuje **~9–11 GB VRAM** (zmierzone: 11,4/12,3 GB, `100% GPU`).
- Dokładany **model embeddingowy** `nomic-embed-text` jest mały (~300 MB) i zmieści się obok,
  ale **LLM + embedding + duży kontekst naraz** mogą przelać się > 12 GB → część spada
  na CPU (wolno, `ollama ps` przestaje pokazywać `100% GPU`).

**Mitigacje:**
- Embeddingi licz **wsadowo przy imporcie** dokumentów (nie równolegle z analizą).
- Kontekst analizy trzymaj rozsądny (nie wrzucaj całych dużych dokumentów — od tego jest RAG: podajesz tylko trafione fragmenty).
- n8n/PostgreSQL/Qdrant to obciążenie **CPU/RAM/dysk**, nie GPU — tu zapas jest duży.
- Monitoruj: `ollama ps` (kolumna PROCESSOR) + `nvidia-smi` podczas pracy.

---

## 4. Weryfikacja komunikacji Ollama (host) ↔ Ubuntu (VM)

Model **zostaje na hoście** (GPU). Nowa VM gada z nim po API — **dokładnie tak, jak już
działa ARTEX** (sprawdzone). Zasada:

- Ollama nasłuchuje na interfejsie labu: `OLLAMA_HOST=192.168.180.1:11434` (już ustawione).
- Zapora Windows: port `11434` tylko z `192.168.180.0/24` (już jest reguła `Ollama LAB 11434`).
- Test z nowej VM (jak przy ARTEX):

```bash
curl http://192.168.180.1:11434/api/tags          # lista modeli -> qwen3:14b
curl http://192.168.180.1:11434/api/embeddings \
  -d '{"model":"nomic-embed-text","prompt":"test"}'   # po pobraniu modelu embed
```

> Uwaga: `nomic-embed-text` trzeba najpierw pobrać na hoście: `ollama pull nomic-embed-text`.
> Endpoint OpenAI-compatible (dla n8n/klientów): baza URL `http://192.168.180.1:11434/v1`.

---

## 5. Diagram architektury

```
        HOST Windows 11 (RTX 4070 SUPER 12 GB, i7-14700KF, 64 GB)
        └── Ollama :11434  ── GPU ──┐  Qwen3:14b (analiza) + nomic-embed-text (embeddingi)
                                     │  nasłuch 192.168.180.1, zapora: tylko lab
  ┌──────────────────────────────── │ ───────────────────────────────────────────────┐
  │ LAB VMware (VMnet8 / NAT, 192.168.180.0/24)   │                                    │
  │                                               ▼                                    │
  │  [AI-AUTOMATION VM]  Ubuntu 24.04 (Docker)                                          │
  │     n8n ──┬── PostgreSQL (historia, alerty, raporty)                                │
  │           ├── Qdrant (baza wektorowa / RAG)                                         │
  │           └── AI Security Analyst (agent) ── API ──► Ollama (host)                  │
  │                    ▲                                                                │
  │                    │ Wazuh API (read-only)                                          │
  │              [Wazuh 192.168.180.142]  ◄── alerty ── [Suricata] (później)            │
  │                    ▲ telemetria                                                     │
  │   ─────────────────┼──────────────────────────────────────────────────────────    │
  │   Segment ataku (host-only, izolowany, BEZ internetu):                             │
  │     [ARTEX 192.168.180.50]* ── atakuje ──► [Metasploitable 2] (cel)                 │
  └────────────────────────────────────────────────────────────────────────────────────┘
   * ARTEX: zarządzanie na VMnet8, atak na odizolowanym segmencie (druga karta).
```

---

## 6. Szkielet Docker Compose (usługi — bez pełnych configów)

Na VM `AI-AUTOMATION` (model i embeddingi **nie** są kontenerem — żyją na hoście):

```
services:
  postgres     # baza: historia analiz, alerty, raporty, stany workflow
  qdrant       # baza wektorowa: embeddingi dokumentacji (RAG)
  n8n          # orkiestracja: Wazuh -> Ollama -> Qdrant -> PostgreSQL -> raport
  # open-webui # opcjonalnie: wygodny front do rozmowy z modelem/RAG
```

Zasady:
- Sekrety w `.env` (hasła DB, tokeny Wazuh API) — **nigdy do repo**.
- Wymiar embeddingów Qdrant = **768** (pod `nomic-embed-text`).
- n8n i agent wołają Ollamę po `http://192.168.180.1:11434` (host, nie `localhost`).
- Wolumeny na trwałe dane (PostgreSQL, Qdrant) + backup.

---

## 7. Plan adresacji sieci VMware

| Segment | Podsieć | Kto | Internet |
|---|---|---|---|
| **VMnet8 (NAT)** — płaszczyzna AI/zarządzania | `192.168.180.0/24` | host/Ollama `.1`, Wazuh `.142`, ARTEX `.50`, **AI-AUTOMATION `.60`** | tak (NAT, do setupu) |
| **Host-only izolowany** — płaszczyzna ataku | np. `10.77.10.0/24` (bez NAT/DHCP/bramy) | **Metasploitable 2**, druga karta ARTEX-a | **NIE** |

Zasady:
- **Metasploitable tylko na segmencie izolowanym** — zero internetu, zero sieci domowej.
- **ARTEX ma dwie karty**: `.50` na VMnet8 (zarządzanie/model) + karta na segmencie ataku (żeby widzieć cel).
- **AI-AUTOMATION** na VMnet8 — widzi Ollamę (host) i Wazuh API; **nie** musi widzieć segmentu ataku (dane dostaje przez Wazuh/n8n).
- Snapshoty wszystkich VM przed eksperymentem.

---

## 8. Bezpieczna integracja Wazuh API

- **Dedykowane konto API tylko do odczytu** (nie `admin`) — minimalne uprawnienia.
- Agent pobiera: **alerty, reguły, informacje o agentach**. Koniec.
- **Zakaz akcji**: żadnego automatycznego blokowania IP/kont ani zmian konfiguracji bez wyraźnej zgody człowieka (active-response zostaje po stronie człowieka).
- Token/hasło API w `.env` VM `AI-AUTOMATION`, nie w repo.
- Komunikacja po HTTPS do Wazuh API (port `55000`), weryfikacja certyfikatu.
- Rate-limit / cache po stronie n8n, żeby nie zasypać managera zapytaniami.

---

## 9. Technologia agenta

**Rekomendacja: na start pętla tool-calling bez ciężkiego frameworka.**

- Qwen3:14b ma `tools` (sprawdzone) → definiujesz narzędzia jako funkcje:
  `get_wazuh_alerts`, `get_rule_info`, `search_rag`, `lookup_cve`, `save_result`, `create_report`.
- Pętla: *model myśli → woła narzędzie → czyta wynik → decyduje → …→ raport*.
- Realizacja: **n8n** (wizualnie, mocne do portfolio) albo **Python** (czytelniej do nauki
  mechaniki agenta). Na start proponuję **n8n jako orkiestrator + Python/HTTP dla logiki
  narzędzi** — łączy automatyzację z kontrolą.
- Dopiero gdy jeden agent działa: rozważyć framework multi-agent (specjalizacja).

---

## 10. Plan wdrożenia etapami (testuj po każdym)

| Etap | Zakres | „Gotowe" = |
|---|---|---|
| 0 | **Rdzeń ARTEX → Wazuh działa** (warunek wstępny) | ARTEX atakuje, Wazuh łapie alert |
| 1 | VM `AI-AUTOMATION` (Ubuntu 24.04 na **C:**) + Docker | `docker run hello-world` OK |
| 2 | Połączenie z Ollamą (host) | `curl .../api/tags` z VM zwraca `qwen3:14b` |
| 3 | n8n + PostgreSQL (compose) | n8n UI działa, zapis do DB OK |
| 4 | Qdrant + embeddingi (`nomic-embed-text`) | kolekcja 768-wym., testowy embedding zapisany |
| 5 | RAG (import → chunking → embed → wyszukiwanie) | pytanie o Wazuh zwraca trafny fragment ze źródłem |
| 6 | **AI Security Analyst** (jeden agent, narzędzia) | agent analizuje przykładowy alert i pisze wynik |
| 7 | Integracja Wazuh API (read-only) | agent pobiera realny alert z Wazuha |
| 8 | Scenariusz Metasploitable + ARTEX → analiza | test ARTEX → alert → analiza AI → raport |
| 9 | Testy, raporty, dokumentacja GitHub | repo/moduł z diagramem, instrukcją, przykładami |

**Nie przechodzić dalej, zanim poprzedni etap nie jest przetestowany.** Po każdym:
sprawdź konfigurację → pokaż komendy → wyjaśnij działanie → test połączenia → opisz błędy → Markdown.

---

## 11. Bezpieczeństwo (twarde zasady)

- Oddzielna sieć laboratoryjna, **zero wystawiania usług na internet**.
- Zapora dla API Ollama; dostęp **tylko z zaufanych maszyn** labu (już jest).
- Sekrety w `.env`, nie w repo; ograniczone uprawnienia kontenerów i API Wazuh.
- Backup PostgreSQL i konfiguracji; snapshoty przed eksperymentami.
- **Brak autonomicznych działań ofensywnych/blokujących** — AI tylko rekomenduje.
- **VM-y na dysku wewnętrznym `C:`** (po incydencie z zewnętrznym USB-SSD).

---

## 12. Powiązanie z resztą labu

- To **rozszerzenie Fazy 9** ([Purple-ARTEX.md](./Purple-ARTEX.md)) — strona „reagowania/analizy".
- Domyka pętlę Purple: **ARTEX atakuje → Wazuh wykrywa → AI analizuje i raportuje → człowiek decyduje**.
- Może być osobnym repo `local-ai-security-lab` albo modułem SecOpsLab — decyzja przy etapie 9.

> Następny krok praktyczny: **dokończyć rdzeń ARTEX → Wazuh**, potem Etap 1 (VM `AI-AUTOMATION` na `C:`). Dopiero wtedy configi.
