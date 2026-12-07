# Narzędzia OSINT — notatki ze szkolenia

Spis narzędzi OSINT (białego wywiadu) poznanych na szkoleniu z pentestów, z krótkim opisem.

> ⚠️ **Zasady:** OSINT korzysta z danych publicznych, ale profilowanie **konkretnych osób** (wyszukiwanie twarzy, kont, wycieków) bez podstawy prawnej może naruszać RODO. Bezpieczne zastosowania to sprawdzanie **własnej ekspozycji** i działania w ramach **zleconego audytu** z pisemną zgodą.

Kolumna „Archiwum”: kopia w Wayback Machine z grudnia 2026 (`—` oznacza, że strona nie została zarchiwizowana).

---

## 1. Infrastruktura: urządzenia i usługi w internecie

| Narzędzie | Do czego służy | Koszt | Archiwum |
|---|---|---|---|
| [Shodan](https://www.shodan.io) | Wyszukiwarka urządzeń podłączonych do internetu: otwarte porty, banery usług, wersje oprogramowania, certyfikaty, IoT i ICS/SCADA. Ma API i CLI. | Free z limitami; Membership 49 USD jednorazowo (raz w roku promocja ~5 USD); subskrypcje od 69 USD/mies. | [link](https://web.archive.org/web/2026/https://www.shodan.io/) |
| [Censys](https://censys.com) | To samo co Shodan, mocny w danych o certyfikatach TLS, nastawiony na zarządzanie powierzchnią ataku (ASM). | Free: 100 kredytów/mies.; Starter po dokupieniu kredytów | [link](https://web.archive.org/web/2026/https://censys.com/) |
| [FOFA](https://fofa.info) | Chińska alternatywa dla Shodana, wyszukiwarka zasobów sieciowych. | Free z limitami | [link](https://web.archive.org/web/2026/https://fofa.info/) |
| [ZoomEye](https://www.zoomeye.org) | Chińska wyszukiwarka urządzeń i usług. | Free z limitami | [link](https://web.archive.org/web/2026/https://www.zoomeye.org/) |

Przykłady zapytań Shodan: `hostname:example.com`, `ssl.cert.subject.cn:example.com`, `org:"Nazwa"`, `port:3389 country:PL`.

---

## 2. Domeny, DNS i certyfikaty

| Narzędzie | Do czego służy | Koszt | Archiwum |
|---|---|---|---|
| [DNSDumpster](https://dnsdumpster.com) | Mapa DNS domeny: subdomeny, rekordy MX/TXT/NS, adresy IP, hosting, wykryty serwer WWW. | Free | [link](https://web.archive.org/web/2026/https://dnsdumpster.com/) |
| [crt.sh](https://crt.sh) | Wyszukiwarka certyfikatów z publicznych logów Certificate Transparency. Pozwala znaleźć subdomeny, których nie widać w DNS. Zapytanie: `crt.sh/?q=%.example.com`. | Free | [link](https://web.archive.org/web/2026/https://crt.sh/) |

---

## 3. Konfiguracja bezpieczeństwa stron i poczty (pasywnie)

| Narzędzie | Do czego służy | Koszt | Archiwum |
|---|---|---|---|
| [Csper Policy Evaluator](https://csper.io/evaluator) | Analiza nagłówka Content-Security-Policy dyrektywa po dyrektywie, wskazuje słabe ustawienia. | Free | [link](https://web.archive.org/web/2026/https://csper.io/evaluator) |
| [Barrion CSP Checker](https://barrion.io/tools/csp-checker) | Sprawdzanie CSP. Barrion ma też [inne narzędzia](https://barrion.io/tools): nagłówki bezpieczeństwa, SPF/DMARC, DNS, subdomain takeover, ujawnianie wersji serwera. | Free | [link](https://web.archive.org/web/2026/https://barrion.io/tools/csp-checker) |
| [CentralCSP Scanner](https://centralcsp.com/en/tools/csp-scanner/) | Skaner CSP z oceną polityki. | Free | [link](https://web.archive.org/web/2026/https://centralcsp.com/en/tools/csp-scanner/) |
| [MxToolbox](https://mxtoolbox.com/spf.aspx) | Sprawdzanie rekordów pocztowych domeny: SPF, MX, DMARC, czarne listy. | Free (płatny monitoring) | [link](https://web.archive.org/web/2026/https://mxtoolbox.com/spf.aspx) |
| [mail-tester](https://www.mail-tester.com) | Wysyłasz maila na wygenerowany adres i dostajesz ocenę SPF/DKIM/DMARC oraz szans na trafienie do spamu. | Free (limit dzienny) | [link](https://web.archive.org/web/2026/https://www.mail-tester.com/) |

---

## 4. Wycieki danych

| Narzędzie | Do czego służy | Koszt | Archiwum |
|---|---|---|---|
| [Have I Been Pwned](https://haveibeenpwned.com) | Sprawdza, czy adres e-mail lub numer telefonu był w znanym wycieku. Pwned Passwords sprawdza hasła z k-anonimizacją, więc hasło nie wychodzi w całości. | Free; API i wyszukiwanie po domenie płatne lub z weryfikacją | [link](https://web.archive.org/web/2026/https://haveibeenpwned.com/) |
| [DeHashed](https://www.dehashed.com) | Wyszukiwarka rekordów z wycieków po e-mailu, loginie, domenie czy IP. | Głównie płatne | [link](https://web.archive.org/web/2026/https://www.dehashed.com/) |
| [Intelligence X](https://intelx.io) | Wyszukiwarka wycieków, wklejek (paste), darknetu i archiwów historycznych. | Free z ograniczeniami | [link](https://web.archive.org/web/2026/https://intelx.io/) |

---

## 5. Osoby: loginy, konta, profile

| Narzędzie | Do czego służy | Koszt | Archiwum |
|---|---|---|---|
| [WhatsMyName Web](https://whatsmyname.app) | Sprawdza, na których z kilkuset serwisów (social media, fora, gry, GitHub…) istnieje konto o podanym loginie. Eksport do CSV. Podobne narzędzia CLI: Sherlock, Maigret. | Free, open source | — |
| [GHunt](https://github.com/mxrch/GHunt) | Narzędzie CLI (Python) do badania kont Google po adresie Gmail. Pokazuje Gaia ID, publiczne imię i zdjęcie, aktywne usługi, recenzje i zdjęcia z Google Maps, publiczny kalendarz, właściciela pliku z Google Drive. Wymaga zalogowania testowym kontem Google. | Free, open source | — |
| Przeglądarki historii Reddita ([Reddit Comment Search](https://redditcommentsearch.com), [Reveddit](https://www.reveddit.com), [Arctic Shift](https://arctic-shift.photon-reddit.com)) | Lista komentarzy i postów danego użytkownika Reddita z wyszukiwaniem po słowach. Reveddit pokazuje też treści usunięte przez moderatorów, Arctic Shift to archiwum historyczne. Służą do profilowania aktywności: subreddity, pory dnia (strefa czasowa), informacje, które ktoś zdradza o sobie. | Free | — |

---

## 6. Obrazy i twarze

| Narzędzie | Do czego służy | Koszt | Archiwum |
|---|---|---|---|
| [TinEye](https://tineye.com) | Odwrotne wyszukiwanie obrazem: znajduje **ten sam obraz** w sieci, także przycięty lub przerobiony. Pozwala ustalić źródło i datę pierwszej publikacji, wykryć fałszywe profile i zweryfikować zdjęcia w newsach. | Free (API płatne) | — |
| [PimEyes](https://pimeyes.com) | Wyszukiwarka **twarzy**: znajduje inne zdjęcia tej samej osoby, nawet w innym ujęciu. Pokazuje, ile da się ustalić z jednego zdjęcia. Bardzo kontrowersyjna, bo twarz to dane biometryczne w rozumieniu RODO. Legalnie: sprawdzanie własnego wizerunku, z opcją opt-out. | Wyszukiwanie free, źródła wyników płatne | — |

Uzupełniająco: Google Lens, Yandex Images (często znajduje najwięcej), FaceCheck.ID.

---

## 7. Agregatory i archiwa

| Narzędzie | Do czego służy | Koszt | Archiwum |
|---|---|---|---|
| [Cylect](https://cylect.io) | Agregator narzędzi OSINT z warstwą AI: wyszukiwanie osób, domen i IP, social media, dane geograficzne w jednym interfejsie. Wyniki AI trzeba weryfikować w źródłach. | Opcje free i płatne | — |
| [Wayback Machine](https://web.archive.org) | Archiwum internetu: historyczne wersje stron (dawne podstrony, pracownicy, pliki, które usunięto ze strony). Funkcja *Save Page Now* pozwala samemu zarchiwizować stronę. | Free | — |

---

## 8. Exploity (po rozpoznaniu wersji)

| Narzędzie | Do czego służy | Koszt | Archiwum |
|---|---|---|---|
| [Exploit-DB](https://www.exploit-db.com) | Baza publicznych exploitów powiązanych z CVE oraz Google Hacking Database (GHDB), czyli gotowe zapytania „dorki” do wyszukiwarek. Offline: `searchsploit` w Kali. | Free | [link](https://web.archive.org/web/2026/https://www.exploit-db.com/) |

---

## Przykładowy przebieg rekonesansu OSINT

1. **Domena:** DNSDumpster + crt.sh → subdomeny i adresy IP
2. **Infrastruktura:** Shodan / Censys → otwarte usługi i wersje
3. **Konfiguracja:** CSP i nagłówki (Csper, Barrion), poczta (MxToolbox) → słabe punkty pod phishing i spoofing
4. **Ludzie:** strona „Kadra / Zespół” → schemat e-maili → HIBP / DeHashed (wycieki) → WhatsMyName / GHunt (konta)
5. **Obrazy:** TinEye / PimEyes → powiązanie profili
6. **Historia:** Wayback Machine → treści usunięte ze strony
7. **Wersje → podatności:** Exploit-DB

---

## Inne narzędzia ze szkolenia (nie OSINT, testy aktywne, tylko lab lub zlecenie)

- **Web:** Burp Suite, Gobuster, ffuf, feroxbuster
- **Skanery podatności:** Nessus, OpenVAS / Greenbone, Nuclei
- **Chmura i monitoring:** Wiz, Prisma Cloud, Datadog

Opis tych narzędzi jest w pliku `narzedzia-pentest.md`.
