# Wazuh — podstawy (dla początkujących)

Ten dokument tłumaczy od zera, **czym jest Wazuh i jak działa** — tak, żeby
zrozumiała to osoba, która nie miała z nim wcześniej do czynienia. Diagramy
poniżej renderują się bezpośrednio na GitHubie.

Kontekst projektu: [README](../../README.md) · dziennik wdrożenia: [Wazuh.md](./Wazuh.md).

---

## 1. Czym jest Wazuh (w jednym zdaniu)

**Wazuh to otwarty system bezpieczeństwa (SIEM + XDR), który zbiera logi i
zdarzenia z wielu komputerów, analizuje je regułami i pokazuje alerty w jednym
panelu.** Mówiąc obrazowo: to „centrum monitoringu", do którego każdy
obserwowany komputer wysyła raport o tym, co się u niego dzieje.

Typowe zastosowania:
- wykrywanie włamań i podejrzanych działań (logowania, uruchomienia programów),
- kontrola integralności plików (czy ktoś podmienił ważny plik),
- zbieranie i przeszukiwanie logów z wielu maszyn w jednym miejscu,
- sprawdzanie zgodności konfiguracji z dobrymi praktykami (hardening).

---

## 2. Z czego się składa — komponenty

Wazuh to nie jeden program, tylko **cztery współpracujące części** na serwerze
plus **agenci** na monitorowanych komputerach.

```mermaid
flowchart TB
    A1["Agent Linux"]
    A2["Agent Windows"]
    subgraph SRV["Serwer Wazuh — all-in-one"]
        M["Wazuh Manager<br/>dekodery, reguły, alerty"]
        F["Filebeat<br/>przesyła alerty dalej"]
        I[("Wazuh Indexer<br/>przechowuje i wyszukuje")]
        D["Wazuh Dashboard<br/>interfejs webowy"]
        M --> F --> I --> D
    end
    U["Analityk w przeglądarce"]
    A1 -->|"port 1514"| M
    A2 -->|"port 1514"| M
    U -->|"https / 443"| D
```

### Kto za co odpowiada

| Komponent | Rola | Prosta analogia |
|---|---|---|
| **Agent** | Działa na monitorowanym komputerze. Zbiera logi, zdarzenia, zmiany plików i wysyła je do Managera. | Czujnik / kamera w pokoju |
| **Manager** | Mózg systemu. Odbiera dane od agentów, **dekoduje** je i porównuje z **regułami**. Gdy coś pasuje — tworzy **alert**. | Ochroniarz oglądający obraz z kamer |
| **Filebeat** | Lekki „przenośnik". Zabiera alerty utworzone przez Managera i wysyła je do Indexera. | Kurier między ochroniarzem a archiwum |
| **Indexer** | Baza danych zoptymalizowana pod wyszukiwanie (OpenSearch). Przechowuje alerty i pozwala je błyskawicznie przeszukiwać. | Archiwum z superszybką wyszukiwarką |
| **Dashboard** | Interfejs webowy (przeglądarka). Pokazuje alerty, wykresy, raporty. | Ekran dyżurnego z podsumowaniem |

> Zapamiętaj przepływ: **Agent → Manager → Filebeat → Indexer → Dashboard.**
> Wszystko inne to szczegóły tego jednego łańcucha.

---

## 3. Jak płyną dane — od zdarzenia do alertu

Prześledźmy jedną drogę: ktoś loguje się na serwer, Wazuh ma to wychwycić.

```mermaid
flowchart LR
    E["Zdarzenie<br/>log, logowanie, zmiana pliku"] --> AG["Agent<br/>zbiera i wysyła"]
    AG -->|"1514/tcp"| DEC["Manager: dekoder<br/>wyciąga pola z logu"]
    DEC --> RUL["Manager: reguły<br/>czy to coś ważnego?"]
    RUL -->|"nie pasuje"| DROP["Pomijane"]
    RUL -->|"pasuje"| AL["Alert"]
    AL --> FB["Filebeat"]
    FB -->|"9200"| IDX[("Indexer")]
    IDX --> DB["Dashboard"]
```

Krok po kroku:
1. **Zdarzenie** powstaje na komputerze (wpis w logu, zmiana pliku, logowanie).
2. **Agent** je zbiera i wysyła do Managera (port `1514`).
3. **Dekoder** w Managerze rozbiera surowy log na pola (kto, skąd, kiedy).
4. **Reguły** sprawdzają, czy to coś istotnego. Większość zdarzeń to normalny
   ruch i jest pomijana — tylko dopasowane stają się **alertem**.
5. **Filebeat** przenosi alert do **Indexera**.
6. **Dashboard** czyta z Indexera i pokazuje alert analitykowi.

---

## 4. Modele wdrożenia

Wazuh można postawić na różne sposoby, zależnie od skali.

```mermaid
flowchart TB
    subgraph SA["Standalone — all-in-one (lab, mało agentów)"]
        s1["Manager + Indexer + Dashboard<br/>na jednej maszynie"]
    end
    subgraph DI["Distributed — produkcja (dużo agentów)"]
        d1["Manager node<br/>(jeden lub kilka)"]
        d2[("Indexer cluster<br/>3+ węzły")]
        d3["Dashboard"]
        d1 --> d2 --> d3
    end
```

| Model | Opis | Kiedy używać |
|---|---|---|
| **All-in-one (standalone)** | Wszystkie komponenty na jednej maszynie. | Lab, nauka, małe środowiska, do kilkuset agentów. **Tak stawiamy w tym projekcie.** |
| **Distributed (rozproszony)** | Manager, Indexer (klaster) i Dashboard na osobnych maszynach. | Produkcja, tysiące agentów, wysoka dostępność i wydajność. |
| **Multi-node indexer** | Sam Indexer rozbity na 3+ węzły (klaster), by uniosł duży ruch i nie zgubił danych. | Gdy alertów jest bardzo dużo (wysokie EPS). |

---

## 5. Opcje instalacji

| Metoda | Na czym polega | Dla kogo |
|---|---|---|
| **Skrypt all-in-one** (`wazuh-install.sh -a`) | Jedno polecenie stawia komplet na jednej maszynie. | Najszybszy start, lab. **Używamy tej.** |
| **Instalacja krok po kroku** | Ręczne stawianie Indexera, Managera i Dashboardu osobno. | Wdrożenia rozproszone, pełna kontrola. |
| **Multi-node (skrypt + config)** | Skrypt z plikiem konfiguracyjnym opisującym wiele węzłów. | Produkcja, klaster. |
| **Docker / Kubernetes** | Gotowe obrazy kontenerów. | Środowiska konteneryzowane, CI/CD. |

W tym labie świadomie wybieramy **all-in-one**: minimum zasobów, a wszystkie
pojęcia (agent, reguły, alerty, enrollment) ćwiczy się tak samo jak w dużym
wdrożeniu.

---

## 6. Kluczowe pojęcia

### Event (zdarzenie)
Pojedyncza informacja z monitorowanego systemu — wpis w logu, logowanie,
uruchomienie programu, zmiana pliku. To **surowy materiał**, zanim Wazuh go
oceni. Większość zdarzeń jest nieszkodliwa.

### Alert
Zdarzenie, które **dopasowało się do reguły** i uznano je za warte uwagi. Alert
ma przypisany **poziom** (0–15) — im wyższy, tym poważniejszy. To alerty, nie
surowe zdarzenia, trafiają do Indexera i na Dashboard.

### Decoder (dekoder) i Rule (reguła)
- **Dekoder** rozbiera surowy log na pola (np. z linii logu SSH wyciąga adres IP
  i nazwę użytkownika).
- **Reguła** to warunek: „jeśli pole X wygląda tak — podnieś alert poziomu N".
  Wazuh ma tysiące gotowych reguł; można dopisywać własne.

### EPS (Events Per Second)
**Liczba zdarzeń na sekundę**, którą przyjmuje system. To główna miara
obciążenia Wazuha — im więcej agentów i im gadatliwsze, tym wyższe EPS, i tym
mocniejszy musi być Indexer.

```mermaid
flowchart TB
    EV["Strumień zdarzeń<br/>np. 300 na sekundę = 300 EPS"]
    EV --> DEC["Dekodery<br/>rozbierają zdarzenie na pola"]
    DEC --> RUL["Reguły<br/>dopasowanie wzorców"]
    RUL -->|"większość"| NO["Brak alertu<br/>(normalny ruch)"]
    RUL -->|"nieliczne"| ALERT["Alert<br/>trafia do indeksu"]
```

Lejek: do systemu wpływa **dużo zdarzeń** (wysokie EPS), a wychodzi
**mało alertów** — tylko te, które pasują do reguł.

### Index (indeks) i Shard
- **Indeks** to „worek" na dane w Indexerze. Wazuh zakłada **nowy indeks na każdy
  dzień**, np. `wazuh-alerts-4.x-2026.12.02`.
- **Shard** to kawałek indeksu. Indeks dzieli się na shardy, żeby wyszukiwać
  szybciej i rozłożyć dane (w klastrze — na różne węzły).

```mermaid
flowchart TB
    subgraph IDX["Wazuh Indexer"]
        subgraph INDEX["Indeks dnia: wazuh-alerts-4.x-2026.12.02"]
            SH1["Shard 1"]
            SH2["Shard 2"]
            SH3["Shard 3"]
        end
    end
```

Dzięki podziałowi na dzienne indeksy łatwo usuwać stare dane (np. „trzymaj
alerty 90 dni") i szybciej szukać w konkretnym zakresie dat.

### Agent i Enrollment (rejestracja)
- **Agent** to program na monitorowanym komputerze, który wysyła dane do
  Managera.
- **Enrollment** to jednorazowa **rejestracja** agenta u Managera — agent
  dostaje swój klucz (`client.keys`) i od tej pory Manager go rozpoznaje.
  Rejestrację można zabezpieczyć **hasłem**, żeby nie podłączył się byle kto.

### Porty, które warto znać
| Port | Do czego |
|---|---|
| `1514/tcp` | Agent → Manager: strumień zdarzeń |
| `1515/tcp` | Enrollment (rejestracja nowego agenta) |
| `443/tcp` | Dashboard (przeglądarka) |
| `9200/tcp` | Indexer (zwykle tylko lokalnie) |
| `55000/tcp` | Wazuh API (zwykle tylko lokalnie) |

---

## 7. Podsumowanie w trzech zdaniach

1. Wazuh zbiera zdarzenia z komputerów przez **agentów**, analizuje je
   **regułami** w **Managerze** i zamienia część z nich w **alerty**.
2. Alerty trafiają przez **Filebeat** do **Indexera** (baza + wyszukiwarka) i są
   widoczne w **Dashboardzie**.
3. W labie stawiamy wszystko w modelu **all-in-one**; w produkcji rozbija się to
   na wiele maszyn, by unieść wysokie **EPS**.
