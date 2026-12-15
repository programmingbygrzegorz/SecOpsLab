# Wazuh — Sesja 2

Zaawansowana detekcja: rozbudowa Wazuha o **własną logikę wykrywania** —
monitoring bez agenta, odbiór syslog, pisanie dekoderów i reguł, FIM w czasie
rzeczywistym i logowanie PowerShell.

Ćwiczenie Securitum (Sesja 2). **Cel:** samodzielnie skonfigurować i zweryfikować
w dashboardzie każdy mechanizm — od surowego logu do alertu.

## Materiał źródłowy

- [Wazuh_cwiczenia_sesja_2.pdf](./Wazuh_cwiczenia_sesja_2.pdf) — karta ćwiczeń
  (własne opracowanie na bazie szkolenia).

## Rozwiązanie (na czym pracowaliśmy)

- **Dziennik przebiegu:** [../Wazuh.md](../Wazuh.md) — sekcja *Sesja 2* (pełny opis
  każdego ćwiczenia, dekodery, reguły, weryfikacje w dashboardzie).
- **Ściąga poleceń:** [../Wazuh-Komendy-Linux.md](../Wazuh-Komendy-Linux.md).

## Co zrobione

- [x] Ćw.1 — agentless (SSH integrity check) na `k3s-worker-1` (`192.168.180.52`)
- [x] Ćw.2 — odbiór syslog na porcie `514/tcp`
- [x] Ćw.3 — własny dekoder `example` (program_name + pola)
- [x] Ćw.4 — własne reguły: `100337`, `100338` (rodzic–dziecko), nadpisanie `5710`
- [x] Ćw.5 — syslog end-to-end (realny log przez sieć → alert w dashboardzie)
- [x] Ćw.6 — FIM realtime na `lab-win` (added / modified / deleted)
- [x] Ćw.7 — PowerShell Script Block Logging (4104) — reguła `91837`
- [x] Ćw.8 — SCA / benchmark CIS — pełna pętla Blue Team (wykrycie → hardening w AD → ponowny skan)
