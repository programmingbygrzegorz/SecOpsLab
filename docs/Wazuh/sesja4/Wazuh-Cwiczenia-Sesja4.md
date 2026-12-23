# Wazuh — Sesja 4: karta ćwiczeń (adaptacja do naszego labu)

> Nasze robocze streszczenie etapów P–G, w naszych słowach i pod nasz lab. Oryginalna
> karta Securitum (część 1–5) leży lokalnie poza repo. Oczekiwane ID reguł pochodzą
> z labu sesji 4 (Wazuh 4.14.11) — u nas mogą się różnić, weryfikujemy `wazuh-logtest`.

## Oznaczenia hostów
- **[M]** — manager, **wazuh-srv** (192.168.180.142), powłoka root (`sudo -i`).
- **[L]** — VM Linux, **artex** (192.168.180.50), konto `grzegorz` z sudo (nie root).
- **[W]** — **lab-win** / **DC01**, PowerShell jako administrator (etap po Linuksie).

Zasada: **profil = grupa**. Bazowy (`linux`, `windows`) ma każdy agent; rozszerzony
(`linux-ext`, `windows-ext`) dokładamy jako drugą grupę. Przy konflikcie wygrywa grupa
dodana później → etykieta `profil` w alertach pokazuje profil rozszerzony. Każdy
`agent.conf` sprawdzaj przed zapisem (`verify-agent-conf`).

---

## P — paczka i funkcje pomocnicze
**Cel:** materiały na 3 hostach, funkcje pomocnicze na managerze, potwierdzone agenty.
- [M] rozpakuj `materialy.zip` do `/root/materialy`, `source .../manager/pomocnicze.sh`
  (pyta o hasło konta API `wazuh`). Daje funkcje: `api`, `alerty 'ID|ID'`, `ile <agent>`, `agenty`.
- [L] rozpakuj paczkę do `~/materialy`.
- [W] rozpakuj do `C:\Lab`, `Unblock-File C:\Lab\*.ps1`.
- **Sprawdź:** `agenty` → artex i lab-win `active`, wersja 4.14.11, grupy. Zapisz ID agentów.

## A — profile i grupy (manager) [M]
**Cel:** 4 grupy + ich `agent.conf`, reguły lokalne, dekoder YARA, lista CDB, Active Response — jeden restart.
- `agent_groups -a -g {linux,linux-ext,windows,windows-ext}`; wgraj `agent.conf` każdej grupy.
- `rules/local_rules.xml` → reguły 100100–100140, 100300/301, 108000/001, 100114–116, 100500/501.
- `decoders/local_decoder.xml` → dekoder wyniku YARA.
- `lists/narzedzia-zakazane` → lista CDB; `ossec-fragment.xml` → `<list>` w `<ruleset>` + blok `<command>`/`<active-response>`/`<white_list>`.
- Przypisz artexa do `linux`(+`linux-ext` w C), lab-win do `windows`(+`windows-ext` w B). **Uwaga:** artex jest też w `sensors` (Faza 6/Suricata) — zostawiamy, dokładamy nowe grupy.
- Restart managera. **Rezultat:** etykieta `profil` w alertach.

## B — Windows: telemetria *(po Linuksie)* [W]
**Cel:** Sysmon + PowerShell 4104 + polityka audytu, grupa `windows-ext`, zdarzenia testowe.
- `przygotuj-windows.ps1` (Sysmon z SwiftOnSecurity, Script Block Logging, `C:\Lab\Dane`, `HKLM\Software\Lab`).
- dodaj agenta do `windows-ext`; `testy-windows.ps1 -Modul telemetria|fim|defender`.
- **Rezultat:** alerty Sysmon, 4104, Defender.

## C — Linux: auditd, Active Response [L]
**Cel:** auditd z regułami, skrypty AR, grupa `linux-ext`, test sudo i SSH.
- `linux/wazuh.rules` → `/etc/audit/rules.d/wazuh.rules` (reguły auditd).
- `linux/kwarantanna`, `linux/yara.sh` → `/var/ossec/active-response/bin/` (root:wazuh, 750).
- `linux/lab.yar` → `/opt/yara-rules/lab.yar`.
- dodaj artexa do `linux-ext`; test sudo i SSH. **Oczekiwane ID:** 80792, 80784, 5402, 100105.

## D — FIM: realtime, diff, whodata [L]/[W]
**Cel:** zmiany plików z treścią (diff) i whodata (kto/jakim procesem), wykluczenia, rejestr Windows.
- FIM realtime z `report_changes` → **550** z diff; whodata → kto zmienił. **ID:** 550, 100130, 752.
- D1–D2 na Linuksie (rdzeń), D3 eBPF (opcja), D5 Windows/rejestr (po Linuksie).

## E — SCA: własna polityka i hardening [L]/[W]
**Cel:** wynik CIS, własna polityka YAML, hardening, ponowny skan (przed/po).
- E2–E3 [L]: `sca/lab_linux_baseline.yml` + `sca-linux-ext.xml` → grupa `linux-ext`; hardening SSH; nowy skan (restart agenta). **ID:** 19010.
- E4 [W]: `lab_windows_baseline.yml` + `sca-windows-ext.xml` (po Linuksie).

## F — IT Hygiene: narzędzie z listy zakazanych [L]
**Cel:** wykrycie → kwarantanna → usunięcie nieautoryzowanego narzędzia.
- instalacja pakietu z listy CDB → **100100**; plik na dysku + kwarantanna (Active Response) → **100110**; usunięcie → **100140**. F1–F2 rdzeń, F5 opcja.

## G — tuning
**Cel:** zmierz liczbę alertów (`ile <agent>`), wprowadź ≥2 zmiany strojenia, zmierz ponownie, opisz w tabeli (formularz 3.6).

---

## Sprzątanie (X, na końcu)
Artefakty testowe (wpisy w `sudoers.d`, `cron.d`, autostart, `C:\Lab`) **usuwamy**;
profil (grupy + reguły) **zostawiamy**. `sprzatanie-windows.ps1` na Windows.
