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
| Red Team | Kali Linux, Nmap, Metasploit | symuluje napastnika na wskazanym celu |
| Blue Team | Wazuh, Suricata, Sysmon | zbiera logi, wykrywa aktywność, klasyfikuje alerty |
| Purple Team + AI | Python, Ollama + LLM, RAG | porównuje działania Red z detekcjami Blue, wskazuje luki |

Przepływ: człowiek wybiera scenariusz i zakres → Red Team testuje → czujniki
zbierają telemetrię → AI zestawia działania z alertami → raport rekomenduje
usprawnienia obrony.

## Maszyny

| VM / rola | vCPU | RAM | Dysk |
|---|---|---|---|
| Kali Linux — Red Team | 4 | 6 GB | 60 GB |
| Metasploitable 2 — cel | 1 | 1 GB | 20 GB |
| Ubuntu Wazuh — SIEM | 4 | 10 GB | 120 GB |
| Ubuntu Suricata — NIDS | 2 | 4 GB | 40 GB |
| Windows Server — AD | 2 | 4 GB | 60 GB |
| Windows 11 — endpoint | 4 | 6 GB | 80 GB |
| Ubuntu Security AI (opcja) | 6 | 16 GB | 100 GB |

## Sieć — izolacja stref

| VMnet | Podsieć | Przeznaczenie |
|---|---|---|
| VMnet2 (host-only, bez adaptera hosta) | 10.77.10.0/24 | Kali + Metasploitable, bez NAT/DHCP |
| VMnet3 (host-only) | 10.77.20.0/24 | monitoring i SIEM |
| VMnet4 (host-only) | 10.77.30.0/24 | AD, Windows endpoint, testowa domena |
| VMnet5 (host-only) | 10.77.40.0/24 | usługi integracyjne i API AI |

Na starcie segmenty bez routingu między sobą. Metasploitable **nigdy** na bridged
ani NAT.

## Plan wdrożenia

| Etap | Zakres | Kryterium ukończenia |
|---|---|---|
| I. Fundament | VMware, VMnet2, Kali, Metasploitable, snapshoty | ping i Nmap w wydzielonej sieci, brak wyjścia do LAN/Internetu |
| II. Blue Team | Wazuh, agenty, Sysmon, reguły, Suricata | alert z kontrolowanego testu widoczny w SIEM |
| III. AI asystent | lokalny LLM na GPU, API, analiza logów | AI tworzy spójny raport z materiału z labu |
| IV. Purple Team | scenariusze MITRE ATT&CK, pomiar detekcji | raport: kroki, alerty, luki, działania naprawcze |
| V. Ograniczona autonomia | playbooki, allowlista, zgody, audyt, kill switch | agent kończy test bez wyjścia poza zakres |

## Dokumentacja robocza

- [docs/Wazuh-Podstawy.md](./docs/Wazuh-Podstawy.md) — **Wazuh od zera**: architektura, komponenty, modele wdrożenia i pojęcia (EPS, eventy, shardy) z diagramami.
- [docs/Wazuh-Instrukcja.md](./docs/Wazuh-Instrukcja.md) — **instrukcja krok po kroku**: jak postawić Wazuha i agentów, każde polecenie opisane dla początkującego.
- [docs/Wazuh.md](./docs/Wazuh.md) — dziennik wdrożenia i ćwiczeń z Wazuh (Blue Team): **Sesja 1** (środowisko, agenty, enrollment) i **Sesja 2** (agentless, syslog, dekodery, reguły, FIM, PowerShell 4104).
- [docs/Wazuh-Komendy-Linux.md](./docs/Wazuh-Komendy-Linux.md) — **ściąga poleceń Linux** z ćwiczeń Wazuh: instalacja, weryfikacja, enrollment, zapora, agentless, syslog, dekodery, diagnostyka (`tcpdump`, `wazuh-logtest`, `ufw`, `agent-auth`).
- [docs/Purple-ARTEX.md](./docs/Purple-ARTEX.md) — **roadmapa Purple Team**: autonomiczny atak AI (ARTEX + lokalna Ollama/GPU) na izolowany cel, detekcja w Wazuh/Suricata, reagowanie (TheHive) i raport pokrycia (VECTR / MITRE ATT&CK). Architektura mini-SOC, bezpieczniki, szacunki czasu.
- [docs/ARTEX-Instrukcja.md](./docs/ARTEX-Instrukcja.md) — **instalacja ARTEX krok po kroku** (Faza 4–5): warunki wstępne, `.env` (podłączenie lokalnej Ollamy `qwen3:14b`), build Docker Compose, setup token, konsola przez tunel SSH, zakres ataku i bezpieczniki.
- [docs/AI-Automation-Plan.md](./docs/AI-Automation-Plan.md) — **plan techniczny AI Security Automation** (RAG + Agentic AI + n8n): analityk SOC na lokalnym LLM analizuje alerty Wazuh, korzysta z bazy wiedzy (Qdrant/RAG) i automatyzuje raporty. Architektura, adresacja sieci, szkielet Docker Compose, integracja Wazuh API, plan wdrożenia etapami.
- [docs/Wazuh-Formularz.md](./docs/Wazuh-Formularz.md) — formularze ćwiczenia Sesji 1 (3.1–3.6).
- [docs/Wazuh-materialy/](./docs/Wazuh-materialy/) — materiały do ćwiczeń (własne opracowanie na bazie szkolenia): karta ćwiczeń Sesji 2.
- [docs/AD-Instrukcja.md](./docs/AD-Instrukcja.md) — **Active Directory krok po kroku**: instalacja Windows Server 2025, awans na kontroler domeny `lab.secops.net.pl`, weryfikacja — każdy wybór opisany dla początkującego.
- [docs/osint/narzedzia-osint.md](./docs/osint/narzedzia-osint.md) — **narzędzia OSINT** (biały wywiad): Shodan, crt.sh, DNSDumpster, HIBP, WhatsMyName i inne, z zasadami prawnymi i przykładowym przebiegiem rekonesansu.
- [docs/osint/narzedzia-pentest.md](./docs/osint/narzedzia-pentest.md) — **narzędzia pentesterskie i rekonesansu**: wyszukiwarki urządzeń, fuzzing webowy (Burp, ffuf, feroxbuster), skanery podatności, exploity — notatki ze szkolenia.

## Status

Dokument koncepcyjny i środowisko w budowie. Systemy podatne i automatyczne testy
przeznaczone **wyłącznie** do autoryzowanego środowiska laboratoryjnego.
