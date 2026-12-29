# SecOpsLab

Prywatne, odizolowane laboratorium bezpieczeństwa IT: Red Team, Blue Team,
Purple Team i lokalna AI. Służy do nauki administracji systemami, analizy
incydentów, testów bezpieczeństwa i automatyzacji pracy SOC.

Pełna koncepcja: [Cyber Security AI Lab — koncepcja i architektura](./Cyber_Security_AI_Lab_Koncepcja_i_Architektura_VMware.pdf).

## Założenie

VMware Workstation Pro na hoście Windows. Maszyny podatne **nie mają dostępu do
sieci domowej ani Internetu**. AI wykonuje wyłącznie zatwierdzone scenariusze w
dozwolonym zakresie adresów laboratoryjnych.

## Model działania

| Zespół | Narzędzia | Rola |
|---|---|---|
| Red Team | **ARTEX** (autonomiczny napastnik AI na lokalnej Ollamie), Nmap, Metasploit; Kali opcjonalnie | symuluje napastnika na wskazanym celu |
| Blue Team | Wazuh, Suricata, Sysmon | zbiera logi, wykrywa aktywność, klasyfikuje alerty |
| Purple Team + AI | Python, Ollama + LLM, RAG | porównuje działania Red z detekcjami Blue, wskazuje luki |

Rolę napastnika pełni **ARTEX** — agent AI sterowany lokalnym modelem (Ollama
`qwen3:14b` na GPU hosta). Kali Linux jest tylko opcjonalnym dodatkiem do ręcznego
ataku „dla porównania z AI". Szczegóły: [docs/Purple-ARTEX.md](./docs/Purple-ARTEX.md).

Przepływ: człowiek wybiera scenariusz i zakres → Red Team (ARTEX) testuje → czujniki
zbierają telemetrię → AI zestawia działania z alertami → raport rekomenduje
usprawnienia obrony.

## Maszyny

| VM / rola | vCPU | RAM | Dysk | Status |
|---|---|---|---|---|
| Ubuntu ARTEX — Red Team (napastnik AI, Docker) | 4 | 6 GB | 60 GB | ✅ działa |
| Metasploitable 2 — cel | 1 | 1 GB | 20 GB | ✅ działa |
| Ubuntu Wazuh — SIEM | 4 | 10 GB | 120 GB | ✅ działa |
| Windows Server 2025 — AD (`DC01`) | 2 | 4 GB | 60 GB | ✅ działa |
| Windows 11 — endpoint (`lab-win`) | 4 | 6 GB | 80 GB | ✅ działa |
| Ubuntu Suricata — NIDS | 2 | 4 GB | 40 GB | ⏳ planowane (Faza 6) |
| OpenVAS / Greenbone — skaner podatności | 4 | 8 GB | 40 GB | ⏳ planowane (Faza 6b) |
| Kali Linux — Red Team (opcjonalnie) | 4 | 6 GB | 60 GB | ⏳ opcjonalnie |
| Ubuntu Security AI — automatyzacja SOC | 6 | 16 GB | 100 GB | ⏳ planowane |

## Sieć — izolacja stref

Faktyczna topologia (uproszczona względem pierwotnego planu VMnet2–5): **dwa
segmenty**.

| Segment | Podsieć | Przeznaczenie |
|---|---|---|
| **VMnet8 (NAT)** — zarządzanie / AI | `192.168.180.0/24` | host+Ollama `.1`, Wazuh `.142`, ARTEX `.50`, `DC01` `.10`, k3s-worker `.52`; `lab-win` z DHCP |
| **host-only (izolowany)** — atak | `192.168.16.0/24` | Metasploitable `.128`, druga karta ARTEX-a `.129`; **bez NAT/bramy/Internetu** |

Segment ataku nie ma routingu do sieci domowej ani Internetu. Metasploitable
**nigdy** na bridged ani NAT — tylko w izolowanym segmencie `192.168.16.0/24`.

## Plan wdrożenia

| Etap | Zakres | Kryterium ukończenia |
|---|---|---|
| I. Fundament | VMware, segment ataku host-only, Metasploitable, snapshoty | ping i Nmap w wydzielonej sieci, brak wyjścia do LAN/Internetu |
| II. Blue Team | Wazuh, agenty, Sysmon, reguły, Suricata | alert z kontrolowanego testu widoczny w SIEM |
| III. AI asystent | lokalny LLM na GPU, API, analiza logów | AI tworzy spójny raport z materiału z labu |
| IV. Purple Team | scenariusze MITRE ATT&CK, pomiar detekcji | raport: kroki, alerty, luki, działania naprawcze |
| V. Ograniczona autonomia | playbooki, allowlista, zgody, audyt, kill switch | agent kończy test bez wyjścia poza zakres |

## Dokumentacja robocza

- [docs/Wazuh/Wazuh-Podstawy.md](./docs/Wazuh/Wazuh-Podstawy.md) — **Wazuh od zera**: architektura, komponenty, modele wdrożenia i pojęcia (EPS, eventy, shardy) z diagramami.
- [docs/Wazuh/Wazuh-Instrukcja.md](./docs/Wazuh/Wazuh-Instrukcja.md) — **instrukcja krok po kroku**: jak postawić Wazuha i agentów, każde polecenie opisane dla początkującego.
- [docs/Wazuh/Wazuh.md](./docs/Wazuh/Wazuh.md) — dziennik wdrożenia i ćwiczeń z Wazuh (Blue Team): **Sesja 1** (środowisko, agenty, enrollment), **Sesja 2** (agentless, syslog, dekodery, reguły, FIM, PowerShell 4104), **Sesja 3** (RBAC, API, zapora, SELinux/AppArmor, backup) i **Sesja 4** (endpoint security: telemetria Windows przez AD/GPO + Linux auditd, FIM/whodata, SCA, IT hygiene, tuning).
- [docs/Wazuh/Wazuh-Komendy-Linux.md](./docs/Wazuh/Wazuh-Komendy-Linux.md) — **ściąga poleceń Linux** z ćwiczeń Wazuh: instalacja, weryfikacja, enrollment, zapora, agentless, syslog, dekodery, diagnostyka (`tcpdump`, `wazuh-logtest`, `ufw`, `agent-auth`).
- [docs/Purple-ARTEX.md](./docs/Purple-ARTEX.md) — **roadmapa Purple Team**: autonomiczny atak AI (ARTEX + lokalna Ollama/GPU) na izolowany cel, detekcja w Wazuh/Suricata, reagowanie (TheHive) i raport pokrycia (VECTR / MITRE ATT&CK). Architektura mini-SOC, bezpieczniki, szacunki czasu.
- [docs/ARTEX-Instrukcja.md](./docs/ARTEX-Instrukcja.md) — **instalacja ARTEX krok po kroku** (Faza 4–5): warunki wstępne, `.env` (podłączenie lokalnej Ollamy `qwen3:14b`), build Docker Compose, setup token, konsola przez tunel SSH, zakres ataku i bezpieczniki.
- [docs/AI-Automation-Plan.md](./docs/AI-Automation-Plan.md) — **plan techniczny AI Security Automation** (RAG + Agentic AI + n8n): analityk SOC na lokalnym LLM analizuje alerty Wazuh, korzysta z bazy wiedzy (Qdrant/RAG) i automatyzuje raporty. Architektura, adresacja sieci, szkielet Docker Compose, integracja Wazuh API, plan wdrożenia etapami.
- [docs/Wazuh/plan-shuffle-soar.md](./docs/Wazuh/plan-shuffle-soar.md) — **plan wdrożenia Shuffle / SOAR**: orkiestracja i automatyzacja reakcji ponad Wazuhem (alert → playbook → wzbogacenie VirusTotal → ntfy → blokada). Architektura, instalacja (Docker), integracja webhook, pierwszy playbook (bruteforce SSH), mapowanie na lab.
- [docs/Wazuh/Wazuh-Formularz.md](./docs/Wazuh/Wazuh-Formularz.md) — formularze ćwiczenia Sesji 1 (3.1–3.6).
- [docs/Wazuh/sesja1/](./docs/Wazuh/sesja1/), [docs/Wazuh/sesja2/](./docs/Wazuh/sesja2/), [docs/Wazuh/sesja3/](./docs/Wazuh/sesja3/), [docs/Wazuh/sesja4/](./docs/Wazuh/sesja4/) — **materiały i rozwiązania per sesja**: w każdym folderze materiał źródłowy (karta ćwiczeń, w tym PDF) + README z podsumowaniem i linkiem do dziennika. Sesja 3 = bezpieczeństwo platformy Wazuh (RBAC, API, zapora, SELinux, backup); Sesja 4 = endpoint security (telemetria Windows/Linux, FIM/whodata, SCA, IT hygiene, tuning).
- [docs/AD-Instrukcja.md](./docs/AD-Instrukcja.md) — **Active Directory krok po kroku**: instalacja Windows Server 2025, awans na kontroler domeny `lab.secops.net.pl`, weryfikacja — każdy wybór opisany dla początkującego.
- [docs/osint/narzedzia-osint.md](./docs/osint/narzedzia-osint.md) — **narzędzia OSINT** (biały wywiad): Shodan, crt.sh, DNSDumpster, HIBP, WhatsMyName i inne, z zasadami prawnymi i przykładowym przebiegiem rekonesansu.
- [docs/osint/narzedzia-pentest.md](./docs/osint/narzedzia-pentest.md) — **narzędzia pentesterskie i rekonesansu**: wyszukiwarki urządzeń, fuzzing webowy (Burp, ffuf, feroxbuster), skanery podatności, exploity — notatki ze szkolenia.

## Status

Dokument koncepcyjny i środowisko w budowie. Systemy podatne i automatyczne testy
przeznaczone **wyłącznie** do autoryzowanego środowiska laboratoryjnego.
