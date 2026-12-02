# Wazuh — instrukcja krok po kroku (dla początkującego)

Praktyczny przewodnik: **jak od zera postawić Wazuha i podłączyć agentów**,
z każdym poleceniem opisanym tak, żeby dało się je powtórzyć bez wcześniejszego
doświadczenia. Teorię (czym są komponenty, event, EPS, shard) wyjaśnia osobny
dokument: [Wazuh-Podstawy.md](./Wazuh-Podstawy.md).

Konwencja:
- Polecenia z `sudo` / na Linuksie uruchamiasz **na serwerze Wazuh** (przez SSH).
- Polecenia PowerShell uruchamiasz na wskazanej maszynie Windows.
- `<WAZUH_IP>` zastępujesz adresem swojego serwera (u nas `192.168.180.142`).
- Każdy blok ma pod spodem wyjaśnienie, co robi.

> Dokument żywy — dopisujemy kolejne kroki w trakcie ćwiczenia.

---

## Zanim zaczniesz (wymagania)

- Maszyna wirtualna z Ubuntu (serwer Wazuh), min. ~4 vCPU / 8 GB RAM / 50 GB dysk.
- Karta sieciowa w trybie **NAT** (w labie), żeby serwer i agenci się widzieli
  i miał on dostęp do internetu do pobrania pakietów.
- Dostęp do serwera przez **SSH** (patrz pułapki w [Wazuh.md](./Wazuh.md)).

---

## Krok 1 — maszyna i adres

1. Ustaw kartę sieciową VM na **NAT** i uruchom maszynę (pełny power off/on, nie
   sam restart gościa — inaczej karta może się nie przepiąć).
2. Sprawdź adres serwera:
   ```bash
   ip a
   ```
   `ip a` = wypisz adresy wszystkich interfejsów. Szukasz adresu przy karcie
   `ens33` (np. `192.168.180.142`). Zapisz go jako `<WAZUH_IP>`.
3. Sprawdź synchronizację czasu (ważne dla certyfikatów i korelacji zdarzeń):
   ```bash
   timedatectl
   ```
   W wyniku ma być `System clock synchronized: yes`.

---

## Krok 2 — instalacja serwera (all-in-one)

### (opcjonalnie) usunięcie starej instalacji

Jeśli stawiasz od nowa na maszynie, gdzie Wazuh już był:

```bash
sudo bash wazuh-install.sh --uninstall
```
`--uninstall` usuwa manager, indexer, dashboard i Filebeat oraz czyści pakiety.
Jeśli pojawi się `wazuh-install.sh: No such file or directory`, znaczy to, że
skryptu nie ma na serwerze — najpierw pobierz go (niżej), potem powtórz uninstall.

> Przed usuwaniem działającej instalacji zrób **snapshot VM** — to przycisk
> „cofnij", gdyby coś poszło nie tak.

### Pobranie skryptu instalacyjnego

```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh
```
- `curl` — pobiera plik z internetu.
- `-s` — „silent", bez paska postępu.
- `-O` — zapisz pod oryginalną nazwą (`wazuh-install.sh`).
- `4.14` w adresie to gałąź wersji — dobierz do wersji, którą stawiasz.

Sprawdź, że plik się pobrał:
```bash
ls -l wazuh-install.sh
```
`ls -l` = pokaż plik z rozmiarem i uprawnieniami (powinien mieć ~200 kB).

### Instalacja

```bash
sudo bash wazuh-install.sh -a -o
```
- `-a` — tryb **all-in-one**: manager + indexer + dashboard + Filebeat na jednej
  maszynie.
- `-o` — **overwrite**: nadpisz, gdyby zostały resztki po wcześniejszej próbie.
- Instalacja trwa ~10–20 min. Po drodze zobaczysz m.in.:
  - `Created wazuh-install-files.tar` — powstało archiwum z **hasłami,
    certyfikatami i kluczem CA** (zajmiemy się nim w kroku 3),
  - kolejno: indexer → manager → Filebeat → dashboard,
  - na końcu `INFO: Installation finished` oraz login i **hasło admina**.

> ⚠️ Hasło admina z końcówki instalacji to sekret — nie wrzucaj go do repo i nie
> wklejaj w czat. Odczytamy je bezpiecznie z archiwum w kroku 3.

Po instalacji dashboard jest dostępny pod `https://<WAZUH_IP>` (port 443).

---

## Krok 3 — hasło admina, logowanie, backup archiwum, wyłączenie repo

*(wypełniane w trakcie)*

---

## Krok 4 — weryfikacja serwera (formularz 3.2)

*(wypełniane w trakcie)*

---

## Krok R — hasło rejestracji agentów i grupy

*(wypełniane w trakcie)*

---

## Krok F — zapora

*(wypełniane w trakcie)*

---

## Krok L — agent na Linuksie (`lab-linux`)

*(wypełniane w trakcie)*

---

## Krok W — agent na Windows (`lab-win`)

*(wypełniane w trakcie)*

---

## Krok 9–12 — weryfikacja agentów, zdarzenia testowe, awarie enrollment, checklista

*(wypełniane w trakcie)*
