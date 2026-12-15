# Wazuh — Sesja 3

Bezpieczeństwo serwera i platformy Wazuh: uprawnienia i RBAC, hasła, DLS/FLS,
zabezpieczenie rejestracji agentów, proaktywny monitoring i powiadomienia (Slack/
webhook), API, zapora (nftables), SELinux/AppArmor, backup i zgodność.

Na bazie szkolenia Wazuh Expert — Rewolucje (sesja 3). **Cel:** zahardenować samą
platformę Wazuh i dodać alertowanie.

## Materiał / ćwiczenia

- [Wazuh-Cwiczenia-Sesja3.md](./Wazuh-Cwiczenia-Sesja3.md) — **karta ćwiczeń**
  (Ćw.1–Ćw.10 + teoria), dopasowana do labu.
- [Wazuh-Cwiczenia-Sesja3.pdf](./Wazuh-Cwiczenia-Sesja3.pdf) — ta sama karta do
  druku/odczytu (jak PDF z Sesji 2).

> Napisy źródłowe (`.srt`/`.txt`/`.vtt`) **nie trafiają do repo** (materiał
> szkoleniowy, `.gitignore`). Leżą lokalnie poza repozytorium.

## Rozwiązanie (na czym będziemy pracować)

Przerobimy ćwiczenia po kolei; postęp i notatki trafią do dziennika
[../Wazuh.md](../Wazuh.md) jako sekcja *Sesja 3* (tak jak Sesje 1–2).

## Zakres (skrót)

- [ ] Ćw.1 — przegląd i reset haseł (`wazuh-passwords-tool.sh`)
- [ ] Ćw.2 — konto imienne analityka SOC (read-only)
- [ ] Ćw.3 — `run_as: true`
- [ ] Ćw.4 — DLS / FLS (ograniczenie po grupie + ukrycie pola)
- [ ] Ćw.5 — zabezpieczenie rejestracji agentów (`authd.pass`)
- [ ] Ćw.6 — grupy agentów i `merged.mg`
- [ ] Ćw.7 — monitory + powiadomienia na Slack (webhook)
- [ ] Ćw.8 — API Wazucha (token bearer) + Dev Tools
- [ ] Ćw.9 — zapora nftables (deny-all → whitelist)
- [ ] Ćw.10 — SELinux/AppArmor + backup + zgodność (CIS/PCI DSS)
