# Troubleshooting

## Ubuntu nie miało dostępu do Internetu

### Objaw

`apt` nie mógł rozwiązać `archive.ubuntu.com`.

### Diagnostyka

Sprawdzono:
- `ip a`
- `ip route`
- `ping 1.1.1.1`
- `ping archive.ubuntu.com`

### Przyczyna

Pierwsza karta sieciowa była podłączona tylko do `Internal Network`, więc Ubuntu nie miało dostępu do Internetu.

### Rozwiązanie

Dodano drugą kartę sieciową w trybie NAT.

### Czego się nauczyłem

Na początku nie wiedziałem, dlaczego `apt` nie działa. Sprawdziłem interfejsy za pomocą `ip a`. Po dodaniu NAT Ubuntu dostało adres IPv4, a następnie sprawdziłem trasę sieciową za pomocą `ip route`.


## Ubuntu nie mogło pingować Windowsa

### Objaw

Windows mógł pingować serwer (Ubuntu), a serwer nie mógł pingować Windowsa.

### Diagnostyka

Zweryfikowałem komunikację w obie strony.

Windows -> Ubuntu działa  
Ubuntu -> Windows nie działa

Na Windowsie przejrzałem reguły zapory i zauważyłem, że reguły pozwalające na odpowiedź na ICMPv4 były wyłączone.

### Przyczyna

Firewall blokował przychodzące żądania ICMP Echo Request, ponieważ reguła pozwalająca na to była wyłączona 

### Rozwiązanie

Włączenie reguły pozwalającej na odpowiedź na żądania ICMP Echo Request.

### Czego się nauczyłem

Brak odpowiedzi na ping nie oznacza jednoznacznie, że pingowane urządzenie jest wyłączone albo nie jest podłączone do sieci. Komunikacja może być blokowana przez reguły firewalla dla konkretnego protokołu.

## Ubuntu miało za mało miejsca na dysku 

### Objaw

System plików zamontowany w `/` miał rozmiar 11,5 GB, z czego 5,5 GB było wolne.

### Diagnostyka

Weryfikacja woluminu logicznego (LV) oraz grupy woluminów (VG) i porównanie ich. Wykazało to, że LV ma rozmiar 11,5 GB  mimo że VG ma rozmiar 23 GB.

### Przyczyna

Część miejsca nie została domyślnie przypisana do woluminu logicznego używanego przez system. 

### Rozwiązanie

Ręcznie zwiększono wielkość woluminu logicznego do wielkości grupy woluminów komendą 
```bash
sudo lvextend -r -l +100%FREE /dev/ubuntu-vg/ubuntu-lv
```

### Czego się nauczyłem

Mała ilość pokazanego miejsca nie zawsze świadczy o tym, że dysk jest zapełniony. W przypadku LVM część miejsca może być dostępna w grupie woluminów, ale nie przypisana do woluminu logicznego 

## Wazuh Manager nie uruchamiał się poprawnie po restarcie Ubuntu

### Objaw

Po ponownym uruchomieniu serwera usługa `wazuh-manager` nie uruchamiała się poprawnie. Miała status `failed`, podczas gdy pozostałe komponenty miały status `active`.

### Diagnostyka

Ubuntu wykorzystuje `systemd` do zarządzania usługami. W mojej konfiguracji usługa `wazuh-manager` miała ustawiony limit czasu uruchamiania na 45 sekund.

Logi usługi zweryfikowałem za pomocą polecenia:

```bash
sudo journalctl -u wazuh-manager -b | less
```

W logach zauważyłem, że po 45 sekundach proces uruchamiania usługi był przerywany z komunikatem `start operation timed out`.

Sprawdziłem ustawiony limit czasu uruchamiania usługi za pomocą polecenia:

```bash
systemctl show wazuh-manager -p TimeoutStartUSec
```

Wynik `TimeoutStartUSec=45s` potwierdził, że ustawiony limit odpowiadał czasowi, po którym przerywane było uruchamianie usługi.

Pierwszą hipotezą był zbyt krótki limit czasu uruchamiania usługi. Po zwiększeniu go do 90 sekund problem nadal występował.

Spróbowałem uruchomić usługę ręcznie, jednak również zakończyło się to niepowodzeniem. Po ponownej analizie logów zauważyłem komunikat:

```text
ERROR: Another instance is locking this process.
```

Wskazywał on na występowanie blokady uniemożliwiającej uruchomienie usługi.

Za pomocą poniższego polecenia sprawdziłem zawartość katalogu blokady.

```bash
sudo ls -la /var/ossec/var/start-script-lock/
```

Katalog ten jest tworzony przez skrypt startowy Wazuh i zawiera plik `pid`, w którym zapisany jest identyfikator procesu skryptu. Plik ten pochodził z poprzedniego dnia.

Mechanizm ten zapobiega jednoczesnemu uruchamianiu tych samych komponentów Wazuh przez kilka instancji skryptu.

Zawartość pliku sprawdziłem za pomocą polecenia:

```bash
sudo cat /var/ossec/var/start-script-lock/pid
```


Zapisany w pliku identyfikator procesu wynosił `719`. W celu sprawdzenia, czy proces nadal istnieje, wykorzystałem polecenie:

```bash
ps -p 719
```

Polecenie nie wykazało istnienia procesu o PID `719`. 

Dodatkowo sprawdziłem, czy w systemie działa inna instancja skryptu `wazuh-control`.

```bash
sudo pgrep -af wazuh-control
```

Wynik zawierał wyłącznie procesy związane z wykonywanym poleceniem wyszukiwania. Nie znalazłem działającej instancji skryptu `wazuh-control`.

Na podstawie przeprowadzonej diagnostyki uznałem, że blokada była nieaktualna (stale lock).

### Przyczyna

Prawdopodobnie podczas jednego z wcześniejszych uruchomień usługi `wazuh-manager` doszło do przekroczenia limitu czasu, przez co skrypt startowy został zatrzymany przed usunięciem katalogu blokady `/var/ossec/var/start-script-lock/`.

Pozostawiona blokada nie pozwalała na ponowne uruchomienie usługi, mimo iż proces o podanym PID już nie istniał.

### Rozwiązanie

Zmieniłem limit czasowy `TimeoutStartSec` z 45 sekund na 90 sekund.

W tym celu wykorzystałem polecenie:

```bash
sudo systemctl edit wazuh-manager
```

W otwartym edytorze dodałem wpis:

```ini
[Service]
TimeoutStartSec=90
```

Następnie zmieniłem nazwę katalogu `start-script-lock` na `start-script-lock.bak` przy pomocy komendy:

```bash
sudo mv /var/ossec/var/start-script-lock /var/ossec/var/start-script-lock.bak
```

Pozwoliło to na usunięcie blokady. Zdecydowałem się na zmianę nazwy katalogu zamiast jego usunięcia, żeby w razie problemów móc go łatwo przywrócić.

### Weryfikacja rozwiązania

Ręcznie uruchomiłem usługę:

```bash
sudo systemctl start wazuh-manager
```

Następnie sprawdziłem jej status:

```bash
systemctl status wazuh-manager
```

Usługa miała status `active`. W celu sprawdzenia, czy problem nie wystąpi ponownie, zrestartowałem serwer.

```bash
sudo reboot
```

Po ponownym uruchomieniu serwera zweryfikowałem status usługi tą samą komendą co wcześniej.

Dodatkowo sprawdziłem czas uruchamiania usługi za pomocą polecenia:

```bash
sudo journalctl -u wazuh-manager -b -o short-monotonic
```

Uruchomienie usługi zajęło 44,42 sekundy, czyli niewiele mniej niż poprzedni limit wynoszący 45 sekund. Z tego względu zdecydowałem się pozostawić limit na poziomie 90 sekund.

### Czego się nauczyłem

- Jak porównywać znaczniki czasu w logach i sprawdzać, co działo się w różnych modułach w tym samym czasie.
- Status `failed` nie zawsze oznacza, że wszystkie procesy usługi zostały zatrzymane.
- Istnienie pliku `pid` w katalogu `/var/ossec/var/start-script-lock/` nie oznacza, że zapisany w nim proces nadal działa.
- W przypadku takich problemów warto rozważyć zmianę nazwy katalogu zamiast jego usunięcia, żeby zachować możliwość przywrócenia go w razie potrzeby.

