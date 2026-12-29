# Wazuh — Sesja 4

Endpoint security dla Windows i Linux: rozszerzona telemetria (Sysmon, PowerShell
4104, polityka audytu, auditd, journald), FIM w czasie rzeczywistym z treścią zmian
(diff) i whodata (kto/jakim procesem), monitorowanie rejestru, własna polityka SCA
z hardeningiem oraz wykrycie → kwarantanna → usunięcie nieautoryzowanego narzędzia
(IT hygiene). Rezultat: profil endpoint security dla obu systemów z udokumentowanym
tuningiem.

Na bazie szkolenia Wazuh Expert — Rewolucje (sesja 4, Ćwiczenie 4). **Cel:** zbudować
profil wykrywania na samych endpointach i domknąć wątki SCA / whodata / Sysmon /
Active Response liźnięte wcześniej.

## Materiał / ćwiczenia

- [Wazuh-Cwiczenia-Sesja4.md](./Wazuh-Cwiczenia-Sesja4.md) — **nasza karta**
  (etapy P–G), zaadaptowana do naszego labu (artex, wazuh-srv, lab-win).

> Oryginalna karta i prezentacja Securitum (PDF) oraz paczka `materialy.zip`
> **nie trafiają do repo** (prawa autorskie / materiał szkoleniowy). Leżą lokalnie
> poza repozytorium (`C:\Szkolenie\Wazuh\Sesja4`).

## Mapowanie na nasz lab

| Rola (karta) | Nasz host | Uwaga |
|---|---|---|
| manager | **wazuh-srv** (192.168.180.142) | Wazuh 4.14.11 — pasuje wprost |
| lab-ubuntu | **artex** (agent 004, Ubuntu 26.04 VM) | realna VM → auditd/whodata działają |
| lab-win11 | **lab-win** (Win11, w domenie) + **DC01** (serwer) | telemetria wdrożona przez AD/GPO |
| — | lab-linux (k3s, 001) | pomijamy — kontener, auditd nie wystartuje |

## Rozwiązanie (na czym będziemy pracować)

Przerabiamy etapy po kolei; postęp i notatki trafią do dziennika
[../Wazuh.md](../Wazuh.md) jako sekcja *Sesja 4* (tak jak Sesje 1–3). Screeny w
[../screeny/sesja4/](../screeny/sesja4/).

Kolejność (najpierw rdzeń na Linuksie — artex gotowy, ~2–3 h; Windows osobno):

## Zakres (skrót)

- [x] P — paczka na hostach + funkcje pomocnicze + sprawdzenie agentów
- [x] A — 4 grupy (linux/windows + linux-ext/windows-ext), agent.conf, reguły, dekoder YARA, lista CDB, Active Response
- [x] B — Windows: Sysmon + PowerShell 4104 + audyt + FIM, wdrożone przez **AD/GPO** (JOWISZ + DC01)
- [x] C — Linux: auditd + reguły, skrypty AR (kwarantanna, YARA), test sudo/SSH
- [x] D — FIM realtime z diff + whodata, wykluczenia *(rejestr Windows — w bloku B)*
- [x] E — SCA: własna polityka YAML + hardening (50% → 83% → 100%)
- [x] F — IT Hygiene: kwarantanna po nazwie (100110) + skan YARA po treści (108001)
- [x] G — tuning: metodyka pomiar → zmiana → pomiar (60137 Logoff w 3 iteracjach + sdbinst/runc)

Sesja 4 **ukończona** — wszystkie etapy (P/A/B/C/D/E/F/G) udokumentowane w dzienniku
[../Wazuh.md](../Wazuh.md) (sekcja *Sesja 4*). Screeny w [../screeny/sesja4/](../screeny/sesja4/).
