# Wazuh — dziennik pracy

Dokumentacja wdrożenia i ćwiczeń z Wazuh w laboratorium SecOpsLab.
Rolę Wazuha w całości projektu opisuje [README](../README.md).

> Dokument żywy — uzupełniamy go w trakcie kolejnych ćwiczeń. Pola `<...>` i `TODO`
> wypełniamy rzeczywistymi wartościami z labu.

---

## Środowisko

| Parametr | Wartość |
|---|---|
| Wersja managera | `TODO` (`wazuh-control info`) |
| Adres serwera `<WAZUH_IP>` | `TODO` |
| Sieć | `TODO` (np. 192.168.100.0/24) |
| Ścieżka instalacji | all-in-one (`wazuh-install.sh -a`) |
| Dashboard | `https://<WAZUH_IP>` |

### Maszyny

| Rola | Maszyna | System | Nazwa agenta | Grupa |
|---|---|---|---|---|
| Manager | Wazuh VM | Linux | — | — |
| Agent Linux | k3s worker | `TODO` | `lab-linux` | `linux` |
| Agent Windows | Windows 11 | Windows 11 Pro | `lab-win` | `windows` |

---

## Sesja 1 — środowisko bazowe, dwa agenty, awarie enrollment

Ćwiczenie Securitum: Wazuh all-in-one + agent Linux + agent Windows rejestrowane
hasłem, zdarzenia testowe i diagnoza trzech celowo zepsutych rejestracji.

Cel: **dwa agenty w stanie Active**, alerty testowe w dashboardzie, opisane trzy
awarie enrollment.

### Postęp

- [ ] R — hasło rejestracji (`authd.pass`) i grupy `linux`, `windows`
- [ ] F — zapora: porty 443, 1514, 1515
- [ ] L — agent Linux `lab-linux` na k3s workerze
- [ ] W — agent Windows `lab-win` na Windows 11
- [ ] K — oba agenty Active
- [ ] T — zdarzenia testowe i alerty
- [ ] E — awarie enrollment E1, E2, E3

### Przebieg

> Tu notujemy, co faktycznie wpisaliśmy i co pokazał system. Kolejne kroki
> dopisujemy w miarę pracy.

#### Krok R — hasło rejestracji i grupy

```text
TODO — polecenia i wynik
```

#### Krok F — zapora

```text
TODO
```

#### Krok L — agent Linux

```text
TODO
```

#### Krok W — agent Windows

```text
TODO
```

#### Krok K — weryfikacja agentów

```text
TODO
```

#### Krok T — zdarzenia testowe

```text
TODO
```

---

## Formularze

### Agenty i zdarzenia testowe

| Agent | ID | Grupa | Wersja | Stan | Reguła testu | Poziom |
|---|---|---|---|---|---|---|
| lab-linux | | linux | | | 5710 | 5 |
| lab-win | | windows | | | 60602 | 9 |

### Diagnoza awarii enrollment

| Nr | Komunikat na agencie | Komunikat na serwerze | Przyczyna | Naprawa |
|---|---|---|---|---|
| E1 (zły adres) | | | | |
| E2 (złe hasło) | | | | |
| E3 (zła grupa) | | | | |

### Checklista bezpiecznego uruchomienia

- [ ] wersja managera zgodna, agenty nie nowsze
- [ ] hasła zmienione, archiwum instalacyjne usunięte z hosta
- [ ] kopia klucza root CA poza serwerem
- [ ] rejestracja agentów tylko z hasłem (`authd.pass`)
- [ ] zapora: 1514, 1515, 443 otwarte; 9200 i 55000 zamknięte z sieci
- [ ] NTP zsynchronizowane na serwerze i agentach
- [ ] repozytorium Wazuh wyłączone, agent Linux `hold`

---

## Notatki i pułapki

> Zapisujemy tu rzeczy, które nas zaskoczyły — to najcenniejsza część dziennika.

- …
