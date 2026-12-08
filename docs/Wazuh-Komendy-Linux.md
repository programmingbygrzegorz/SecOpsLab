# Wazuh — ściąga poleceń Linux (Blue Team)

Zebrane w jednym miejscu **polecenia Linuksowe, które realnie wykonywaliśmy** w labie
(Ubuntu — manager `wazuh-srv` oraz hosty agentów `lab-linux`/`k3s`). Pełny kontekst i
„dlaczego" jest w dziennikach: [Wazuh.md](./Wazuh.md), [Wazuh-Instrukcja.md](./Wazuh-Instrukcja.md).

Konwencje:
- `sudo` tam, gdzie trzeba uprawnień roota.
- `<...>` = wartość do podstawienia; **hasła/sekrety nigdy nie trafiają do repo** —
  w komendach są placeholderami, realne wartości trzymamy w menedżerze haseł.
- Adresy labowe: manager `192.168.180.142`, podsieć `192.168.180.0/24`.

---

## 1. Instalacja i deinstalacja managera (all-in-one)

```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh   # pobranie instalatora
sudo bash wazuh-install.sh -a -o                            # instalacja all-in-one (-o nadpisuje)
sudo bash wazuh-install.sh --uninstall                      # deinstalacja
```

Sekrety po instalacji (archiwum trzymane poza serwerem, potem skasowane z hosta):

```bash
sudo tar -O -xf /root/wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt  # podgląd haseł
sudo cp /root/wazuh-install-files.tar /home/grzegorz/        # kopia do katalogu usera
sudo chown grzegorz:grzegorz /home/grzegorz/wazuh-install-files.tar
sudo shred -u /home/grzegorz/wazuh-install-files.tar         # bezpieczne skasowanie (nadpisanie)
sudo shred -u /root/wazuh-install-files.tar
sudo shred -u /var/log/wazuh-install.log
sudo rm /root/wazuh-install.sh
```

---

## 2. Weryfikacja serwera

```bash
systemctl is-active wazuh-manager wazuh-indexer wazuh-dashboard filebeat   # 4x active
sudo filebeat test output                                                  # Filebeat -> indexer: OK
curl -s -k -u admin:'<HASLO_admin>' https://localhost:9200/_cluster/health?pretty   # status klastra: green
curl -s -k -u admin:'<HASLO_admin>' https://localhost:9200/_cat/indices/wazuh-alerts-*?v  # indeks alertow
/var/ossec/bin/wazuh-control info                                          # wersja managera (v4.14.11)
openssl x509 -enddate -noout -in /etc/wazuh-indexer/certs/<cert>.pem       # waznosc certyfikatu
ss -tlnp                                                                   # porty nasluchujace
ss -tlnp | grep 514                                                        # 0.0.0.0:514 wazuh-remoted (syslog)
timedatectl                                                                # synchronized: yes
```

---

## 3. Rotacja haseł

```bash
sudo bash /usr/share/wazuh-indexer/plugins/opensearch-security/tools/wazuh-passwords-tool.sh \
  -a -A -au wazuh-wui -ap '<HASLO_wazuh-wui>'          # pelna rotacja (klucz: -A obok -a, user API wazuh-wui)
sudo systemctl restart wazuh-manager filebeat wazuh-dashboard   # restart po rotacji
```

---

## 4. Enrollment z hasłem (`authd`) i grupy

```bash
openssl rand -hex 16 | sudo tee /var/ossec/etc/authd.pass > /dev/null     # wygenerowanie hasla rejestracji
sudo chmod 640 /var/ossec/etc/authd.pass
sudo chown root:wazuh /var/ossec/etc/authd.pass
sudo sed -i 's|<use_password>no</use_password>|<use_password>yes</use_password>|' /var/ossec/etc/ossec.conf
sudo systemctl restart wazuh-manager
sudo /var/ossec/bin/agent_groups -a -g linux -q          # utworzenie grupy 'linux'
sudo /var/ossec/bin/agent_groups -a -g windows -q        # utworzenie grupy 'windows'
sudo /var/ossec/bin/agent_groups -l                      # lista grup
sudo grep 'Accepting connections' /var/ossec/logs/ossec.log | tail -1   # potwierdzenie (Using password...)
```

---

## 5. Agent Linux — instalacja i stan

```bash
curl -so wazuh-agent.deb https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.14.11-1_amd64.deb
dpkg --print-architecture                                 # sprawdzenie architektury (amd64)
sudo WAZUH_MANAGER='192.168.180.142' WAZUH_AGENT_NAME='lab-linux' WAZUH_AGENT_GROUP='linux' \
  WAZUH_REGISTRATION_PASSWORD='<HASLO_REJESTRACJI>' dpkg -i ./wazuh-agent.deb
sudo systemctl daemon-reload
sudo systemctl enable --now wazuh-agent
sudo apt-mark hold wazuh-agent                            # przypiecie wersji (nie aktualizuj powyzej managera)
sudo systemctl status wazuh-agent --no-pager              # active (running)
sudo /var/ossec/bin/agent_control -l                      # lista agentow (lab-linux ... Active)
```

Wyłączenie repozytorium Wazuha po instalacji:

```bash
sudo sed -i "s/^deb /#deb /" /etc/apt/sources.list.d/wazuh.list
sudo apt update
```

---

## 6. Diagnostyka enrollment (`agent-auth`) i sieci

```bash
sudo tail -f /var/ossec/logs/ossec.log                    # podglad logu managera na zywo (Ctrl+C konczy)
nc -zv 192.168.180.142 1515                               # czy port enrollment osiagalny
nc -zv 192.168.180.142 1514                               # czy port agentow osiagalny
# reczny enrollment (testy diagnostyczne nazwa lab-linux-test):
sudo /var/ossec/bin/agent-auth -m 192.168.180.142 -A lab-linux-test -G linux -P '<HASLO_REJESTRACJI>'
```

Reguła czytania błędów: **serwer milczy** → problem w drodze (adres/sieć/port/zapora) =
kod `1208`; **serwer odpowiada `(from manager)`** → żądanie dotarło, ale odrzucone
(złe hasło / zła grupa).

---

## 7. Zapora (ufw) — least privilege

```bash
sudo ufw allow 22/tcp                                     # SSH
sudo ufw allow 443/tcp                                    # dashboard
sudo ufw allow 1514:1515/tcp                              # agenci (1514) + enrollment (1515)
sudo ufw allow from 192.168.180.0/24 to any port 514 proto tcp   # syslog TYLKO z podsieci labu
sudo ufw enable
sudo ufw reload
sudo ufw status verbose                                   # podglad regul
```

---

## 8. Sesja 2 — agentless (monitoring bez agenta)

```bash
sudo apt install -y expect                                # skrypty agentless opieraja sie na expect
sudo -u wazuh ssh-keygen -t rsa                           # klucz dla konta wazuh (SSH do hosta)
sudo /var/ossec/agentless/register_host.sh               # rejestracja poswiadczenia hosta
sudo grep -i agentless /var/ossec/logs/ossec.log | tail  # 'Test passed for wazuh-agentless@...'
# wywolanie zmiany na monitorowanym hoscie (test integralnosci):
echo "zmiana testowa" | sudo tee -a /etc/<plik-monitorowany>
```

---

## 9. Sesja 2 — syslog, dekodery, reguły

Pliki konfiguracyjne na managerze:
- dekodery: `/var/ossec/etc/decoders/local_decoder.xml`
- reguły: `/var/ossec/etc/rules/local_rules.xml` (własne ID **od 100000**)

```bash
sudo /var/ossec/bin/wazuh-logtest                         # test dekodera/reguly (3 fazy) - wklejasz log
sudo systemctl restart wazuh-manager                      # przeladowanie po zmianie regul/dekoderow
# wyslanie realnego logu syslog przez siec (Cw.5) - KLUCZ: --rfc3164 (Wazuh czeka RFC 3164, nie 5424):
logger -n 192.168.180.142 -P 514 -T --rfc3164 -t example "test connection from 192.168.1.1 via tcp"
```

### Diagnostyka syslog — `tcpdump` jako pierwszy krok

```bash
sudo tcpdump -i any -n -A 'tcp port 514'                  # czy log w ogole dochodzi i jak wyglada
```

To rozstrzygnęło Ćw.5: log dochodził, ale w formacie **RFC 5424** (wersja `1` po
`<pri>`, data ISO 8601, dane `[ ]`), którego domyślny pre-dekoder nie rozumie →
`program_name` nie był wyłuskiwany → zero alertu. Naprawa: flaga `--rfc3164`.

---

## 10. Archiwa jako narzędzie debugu (pobranie surowego logu)

W `ossec.conf` managera chwilowo `<logall>yes</logall>` i `<logall_json>yes</logall_json>`
→ każde zdarzenie (nie tylko alert) ląduje w archiwum, skąd kopiujemy surowy `_source`
do `wazuh-logtest`:

```bash
sudo systemctl restart wazuh-manager
sudo tail -f /var/ossec/logs/archives/archives.json       # zlapanie surowego zdarzenia
# po diagnozie: wylaczyc logall/logall_json z powrotem (archiwa rosna bardzo szybko) + restart
```

Weryfikacja alertów po stronie plików (zamiast dashboardu):

```bash
sudo grep -B4 "secopslab_zlyuser" /var/ossec/logs/alerts/alerts.log | grep -A4 "lab-linux"
sudo grep "(lab-win)" /var/ossec/logs/alerts/alerts.log | tail
```

---

## 11. Diagnostyka systemowa (awaria indexera)

```bash
hostname -I                                               # adres(y) IP maszyny
ip a                                                      # interfejsy i adresy
sudo systemctl status wazuh-indexer --no-pager            # stan uslugi
sudo journalctl -u wazuh-indexer -e --no-pager            # log uslugi (przy 'start operation timed out')
# drop-in wydluzajacy timeout startu (OpenSearch startuje wolno):
sudo mkdir -p /etc/systemd/system/wazuh-indexer.service.d
# plik timeout.conf:  [Service]\n TimeoutStartSec=600
sudo systemctl daemon-reload
sudo systemctl reset-failed wazuh-indexer
sudo systemctl restart wazuh-indexer
```

---

> Ta ściąga jest skrótem operacyjnym — każde polecenie ma rozwinięcie i uzasadnienie
> w [Wazuh.md](./Wazuh.md) (dziennik ćwiczeń) oraz [Wazuh-Instrukcja.md](./Wazuh-Instrukcja.md)
> (instrukcja krok po kroku dla początkującego).
