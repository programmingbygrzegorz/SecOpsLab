# ARTEX — instrukcja instalacji krok po kroku (Faza 4–5)

Instalacja autonomicznego napastnika **ARTEX** na maszynie `artex` (Ubuntu, Docker),
podłączenie go do **lokalnego modelu Ollama** (qwen3:14b na hoście Windows) i
pierwsza konfiguracja. Kontekst, architektura i bezpieczniki: [Purple-ARTEX.md](./Purple-ARTEX.md).

> ⚠️ **Autoryzacja i izolacja.** ARTEX to narzędzie ofensywne (dual-use).
> Uruchamiamy go **wyłącznie** we własnym, odciętym labie, przeciw **własnym**
> maszynom (Metasploitable). Nigdy przeciw cudzym systemom. Licencja **AGPL-3.0**;
> opiekunowie dokładają warunek: tylko systemy, które posiadasz lub masz prawo testować.

Konwencje:
- `<...>` = wartość do podstawienia. **Hasła/tokeny nigdy nie trafiają do repo** —
  w komendach są placeholderami, realne wartości trzymasz w menedżerze haseł.
- Adresy labu: host (Ollama) `192.168.180.1`, VM `artex` `192.168.180.50`,
  podsieć `192.168.180.0/24`.
- Wszystkie polecenia wykonujesz **na `artex`** (przez `ssh artex`), chyba że napisano inaczej.

---

## 0. Warunki wstępne (co musi być gotowe)

| Wymóg | Jak sprawdzić | Oczekiwane |
|---|---|---|
| Docker Engine + Compose v2 | `docker --version` / `docker compose version` | 2x wersja, Compose ≥ 2 |
| buildx (BuildKit) | `docker buildx version` | wersja (bez tego build pada) |
| użytkownik w grupie `docker` | `docker ps` (bez `sudo`) | lista kontenerów, nie „permission denied" |
| Model w Ollamie (host) | *na hoście:* `ollama list` | `qwen3:14b` |
| Ollama osiągalna z `artex` | `curl http://192.168.180.1:11434` | `Ollama is running` |
| Lista modeli z `artex` | `curl http://192.168.180.1:11434/api/tags` | JSON z `qwen3:14b` |

Jeśli dwa ostatnie **nie** działają — wróć do Fazy 2 (zabezpieczenie Ollamy:
`OLLAMA_HOST=192.168.180.1:11434` na hoście + reguła zapory na port 11434 z
`192.168.180.0/24`). ARTEX nie ruszy bez „mózgu".

> **Dlaczego `192.168.180.1`, a nie `host.docker.internal`?** Dokumentacja ARTEX
> podaje w przykładzie `host.docker.internal:11434` — ale ona zakłada Ollamę na tym
> **samym** hoście, co Docker. U nas Ollama jest na **hoście Windows**, a ARTEX w
> Dockerze **wewnątrz VM Linux**. `host.docker.internal` wskazałby VM, nie Windows.
> Dlatego ARTEX musi wołać hosta Windows po adresie karty labu **`192.168.180.1`** (VMnet8).

---

## 1. Pobranie / aktualizacja repo

Repo jest już sklonowane (`~/ARTEX`). Upewnij się, że jest aktualne:

```bash
cd ~/ARTEX
git pull
```

Jeśli katalogu nie ma:

```bash
git clone https://github.com/BaaRai/ARTEX.git
cd ARTEX
```

---

## 2. Konfiguracja `.env`

ARTEX czyta ustawienia z pliku `.env`. Zrób go z przykładu:

```bash
cd ~/ARTEX
cp .env.example .env
nano .env
```

Ustaw poniższe (resztę zostaw jak w przykładzie):

```ini
# --- dostęp / sieć ---
ARTEX_BIND_ADDR=127.0.0.1                  # UI tylko lokalnie w VM (dostęp przez tunel SSH, patrz krok 5)

# --- baza danych ---
POSTGRES_USER=artex
POSTGRES_PASSWORD=<LOSOWE_HASLO_DB>        # wygeneruj: openssl rand -hex 16
POSTGRES_DB=artex

# --- token runnera (łączy komponenty) ---
ARTEX_RUNNER_TOKEN=<TOKEN>                 # wygeneruj: openssl rand -hex 32

# --- piaskownica (zostaw required) ---
ARTEX_SANDBOX=required

# --- model LLM: lokalna Ollama na hoście Windows ---
ARTEX_LLM_PROVIDER=ollama
ARTEX_LLM_MODEL=qwen3:14b
ARTEX_LLM_BASE_URL=http://192.168.180.1:11434/v1   # UWAGA: końcówka /v1 (endpoint OpenAI-compatible Ollamy)
ARTEX_LLM_PRIVATE_ENDPOINTS=192.168.180.1:11434    # pozwala UI testować/listować modele pod adresem prywatnym

# --- klucze API niepotrzebne przy Ollamie (zostaw puste) ---
ANTHROPIC_API_KEY=
OPENAI_API_KEY=

# --- budżety = kill switch (opcjonalnie, ale zalecane w labie) ---
# ARTEX_TASK_BUDGET_TOKENS=<limit_tokenow>
# ARTEX_TASK_BUDGET_TURNS=<limit_tur>
```

Pomocne komendy do wygenerowania sekretów:

```bash
openssl rand -hex 16    # hasło do PostgreSQL
openssl rand -hex 32    # ARTEX_RUNNER_TOKEN
```

Kilka wyjaśnień:
- **`ARTEX_LLM_BASE_URL` musi kończyć się `/v1`** — Ollama wystawia API zgodne z
  OpenAI pod `/v1`, i tak ARTEX z nią gada. Bez `/v1` nie połączy się.
- **`ARTEX_LLM_PRIVATE_ENDPOINTS`** — ARTEX domyślnie blokuje odpytywanie adresów
  prywatnych (ochrona przed SSRF). `192.168.180.1` jest prywatny, więc trzeba go
  jawnie dopuścić, inaczej UI nie przetestuje połączenia ani nie wczyta listy modeli.
- **`ARTEX_SANDBOX=required`** — każde zadanie w osobnym, izolowanym workerze.
  `off` tylko do dev (głośne ostrzeżenie) — **nie używaj** w scenariuszu ataku.
- **Budżety** (`ARTEX_TASK_BUDGET_*`) — gdy ustawione, zadanie samo się zatrzyma po
  przekroczeniu limitu tokenów/tur. To Twój bezpiecznik „nie zapętli się w nieskończoność".

---

## 3. Build i uruchomienie (ścieżka Docker Compose)

ARTEX ma dwa zestawy obrazów: zwykłe i „build-only" (worker + egress-proxy).
**Trzeba zbudować oba** — inaczej pierwszy atak padnie z błędem
`No such image: artex-egress-proxy:local`.

```bash
cd ~/ARTEX
docker compose build artex artex-runner
docker compose --profile build-only build artex-worker artex-egress-proxy
docker compose up -d
```

> ❗ **Nie używaj** `docker compose up -d --build` — to pomija obrazy „build-only"
> i pierwszy run się wywali (znany błąd #900). Rób trzy komendy wyżej po kolei.

> **Alternatywa — skrypt instalatora.** Zamiast ręcznych komend możesz odpalić
> `./install.sh` i wybrać **„1) All-Docker install"**. Zapyta o hasło do PostgreSQL
> (Enter = wygeneruje) i o `ANTHROPIC_API_KEY` (zostaw puste — używamy Ollamy),
> sam wygeneruje `ARTEX_RUNNER_TOKEN`, zbuduje obrazy i podniesie kontenery.
> **Ale** nie ustawi providera LLM na Ollamę — to i tak robisz w kroku 5
> (w `.env` lub w UI). Dlatego czytelniej jest przejść ręcznie przez kroki 2–3.

Sprawdź, że kontenery wstały:

```bash
docker compose ps
```

Mają być `running`/`healthy` (m.in. `artex`, `artex-runner`, `artex-pg` lub baza).

---

## 4. Token startowy (setup token)

Przy pierwszym starcie ARTEX wypisuje jednorazowy token do konfiguracji konta.
Wyciągnij go z logów:

```bash
docker compose logs artex | grep "Setup token"
```

Zapisz ten token — wpiszesz go w przeglądarce w kroku 5. (Reset hasła później:
skrypt `reset-password.sh` w katalogu repo.)

---

## 5. Konsola ARTEX + podłączenie modelu

UI słucha na porcie **8787**, ale tylko lokalnie w VM (`ARTEX_BIND_ADDR=127.0.0.1`).
Najbezpieczniej dostać się do niego **tunelem SSH** z hosta Windows — nic nie
wystawiasz na sieć.

**Na hoście Windows** (nowe okno PowerShell), zestaw tunel:

```powershell
ssh -L 8787:localhost:8787 artex
```

Zostaw to okno otwarte. Teraz w przeglądarce na hoście wejdź na:

```
http://localhost:8787
```

Dalej:
1. ARTEX przekieruje na **`/setup`** — wklej **setup token** z kroku 4, załóż konto
   (login + hasło konsoli). **Hasło wpisujesz Ty.**
2. Wejdź w **„LLM Configuration"**. Jeśli ustawiłeś zmienne `.env` z kroku 2,
   provider **Ollama** powinien być już wczytany. Jeśli nie — dodaj ręcznie:
   - typ/provider: **Ollama** (keyless, bez klucza API),
   - base URL: **`http://192.168.180.1:11434/v1`**,
   - model: **`qwen3:14b`**.
3. Kliknij **Test / List models** — ARTEX powinien pobrać listę modeli z Ollamy i
   pokazać `qwen3:14b`. To potwierdza, że „mózg" działa.

> Gdy test zawiedzie z błędem o adresie prywatnym/zablokowanym — brakuje
> `ARTEX_LLM_PRIVATE_ENDPOINTS=192.168.180.1:11434` w `.env`. Dopisz i przeładuj:
> `docker compose up -d` (zastosuje zmianę bez pełnego rebuildu).

> **Alternatywa bez tunelu:** `ARTEX_BIND_ADDR=0.0.0.0` w `.env` + `docker compose up -d`,
> wtedy UI pod `http://192.168.180.50:8787`. W izolowanym labie dopuszczalne, ale tunel
> SSH jest czystszy (nic nie wystawiasz).

---

## 6. Zakres ataku, bramki i bezpieczniki (wejście w Fazę 5)

Zanim puścisz pierwszy atak:

1. **Scope = tylko IP Metasploitable.** W zadaniu/kampanii ARTEX wskazujesz
   **wyłącznie** adres maszyny-celu. Host (`192.168.180.1`) i inne VM **nigdy** w zakresie.
2. **Cel bez Internetu** — Metasploitable w segmencie bez NAT/bramy.
3. **Budżety** (`ARTEX_TASK_BUDGET_TOKENS` / `_TURNS`) ustawione = kill switch.
4. **Snapshoty** wszystkich VM (artex, cel, Wazuh) **przed** atakiem — możliwość cofnięcia.
5. **Człowiek w pętli** — zadania uruchamiasz i zatrzymujesz z UI (stan zadania sterowany ręcznie).

Dopiero wtedy odpalasz pierwsze zadanie (np. rozpoznanie/skan Metasploitable) i
przechodzisz do Blue Team: patrzysz, co **Wazuh/Suricata** wykryły, i wypełniasz
tabelę raportu (MITRE ATT&CK) w [Purple-ARTEX.md](./Purple-ARTEX.md) §9.

---

## 7. Rozwiązywanie problemów

| Objaw | Przyczyna | Naprawa |
|---|---|---|
| `No such image: artex-egress-proxy:local` | pominięte obrazy „build-only" | zbuduj je: `docker compose --profile build-only build artex-worker artex-egress-proxy` (nie `up --build`) |
| `failed to parse platform` przy buildzie | brak pluginu buildx | zainstaluj buildx (BuildKit) i powtórz build |
| UI nie łączy się z Ollamą | zły base URL (bez `/v1`) albo host | `ARTEX_LLM_BASE_URL=http://192.168.180.1:11434/v1`, nie `host.docker.internal` |
| „private endpoint blocked" przy teście modelu | adres prywatny niedopuszczony | dodaj `ARTEX_LLM_PRIVATE_ENDPOINTS=192.168.180.1:11434`, `docker compose up -d` |
| kontener `artex` restartuje się (isolation self-test) | uruchamiasz na Docker **Desktop** (Win/mac) | u nas VM Linux z Docker Engine — nie dotyczy; na Desktopie dołóż `-f docker-compose.desktop.yml` |
| `curl 192.168.180.1:11434` z artex nie działa | Ollama nie słucha na labie / zapora | Faza 2: `OLLAMA_HOST=192.168.180.1:11434` + reguła zapory 11434 z `192.168.180.0/24` |

---

## 8. Źródła

- ARTEX (repo, AGPL-3.0): https://github.com/BaaRai/ARTEX
- Komendy, zmienne i porty zweryfikowane względem gałęzi `main` repo (README, `.env.example`, `docker-compose.yml`, `install.sh`).
- Kontekst nadużyć (dlaczego tylko w labie): FBI FLASH, CERT-EU, Picus Security.

> Pełne szczegóły (INSTALL.md, SECURITY.md) są w repo ARTEX — przy wątpliwościach
> zaglądaj tam, bo projekt szybko się zmienia.
