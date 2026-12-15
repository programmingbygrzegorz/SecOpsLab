# Wazuh — Sesja 1

Środowisko bazowe: Wazuh all-in-one + dwa agenty, zdarzenia testowe i diagnoza
trzech celowo zepsutych rejestracji (enrollment).

Ćwiczenie Securitum. **Cel:** dwa agenty w stanie Active, alerty testowe w
dashboardzie, opisane trzy awarie enrollment.

## Materiał źródłowy

Brak pliku w repo — Sesja 1 opierała się na opisie ćwiczenia (Securitum), bez
osobnej karty PDF. Pełny przebieg i polecenia są w rozwiązaniu poniżej.

## Rozwiązanie (na czym pracowaliśmy)

- **Dziennik przebiegu:** [../Wazuh.md](../Wazuh.md) — sekcja *Sesja 1*.
- **Formularze 3.1–3.6:** [../Wazuh-Formularz.md](../Wazuh-Formularz.md).
- **Ściąga poleceń:** [../Wazuh-Komendy-Linux.md](../Wazuh-Komendy-Linux.md).
- **Zrzuty ekranu:** [../screeny/sesja1/](../screeny/sesja1/).

## Co zrobione

- [x] R — hasło rejestracji (`authd.pass`) i grupy `linux`, `windows`
- [x] Weryfikacja serwera (formularz 3.2)
- [x] F — zapora: porty 22, 443, 1514, 1515 (55000/9200 zamknięte)
- [x] L — agent Linux `lab-linux` na węźle k3s-master
- [x] W — agent Windows `lab-win` na Windows 11
- [x] K — oba agenty Active (`001 lab-linux`, `002 lab-win`)
- [x] T — zdarzenia testowe i alerty (reguła 5710 na lab-linux, 60122 na lab-win)
- [x] E — awarie enrollment E1 (adres), E2 (hasło), E3 (grupa)
