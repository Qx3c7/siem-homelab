# Instalacja Wazuh

## Cel instalacji

Instalujemy Wazuh, jako że jest to system SIEM który jest open source. Będzie służył do zbierania logów z Windowsa, będziemy z nim wykrywać potencjalne zagrożenia i je analizować. 

## Środowisko

- System operacyjny: Ubuntu 24.04 LTS
- Platforma wirtualizacji: VirtualBox 
- RAM: 8 GB
- CPU: 4 wirtualne rdzenie 
- Dysk: 50 GB
- Adres IP serwera SIEM: `10.10.10.1/24`

## Wykorzystane komponenty

### Wazuh Server
Odpowiada za połączenie z agentami. Odbiera dane od agentów i analizuje je zgodnie z ustawionymi regułami oraz generuje alerty. 

### Wazuh Indexer
Odpowiada za przechowywanie i indeksowanie danych, co umożliwia ich efektywniejsze wyszukiwanie. 

### Wazuh Dashboard
Odpowiada za interfejs webowy umożliwiający między innymi przeglądanie alertów, analizowanie zdarzeń i monitorowanie agentów.

## Instalacja

### Przygotowanie

Podczas tworzenia maszyny wirtualnej przypisałem zasoby wymagane do instalacji, oraz upewniłem się czy maszyna ma dostęp do internetu, 

### Instalacja Wazuh

Zainstalowano Wazuh w wersji 1.14
Najpierw pobrano najświeższą wersje instalatora Wazuh ze strony https://packages.wazuh.com/4.14/. Wykorzystano do tego komendę curl z flagami -sO
flaga -s  to tryb cichy, ukrywa pasek postępu pobierania, -O zapisuje odpowiedź do pliku pod nazwą wynikającą z adresu URL.
```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh
```

Do instalacji użyto polecenia bash z nazwą pliku i flagą -a która oznacza all-in-one czyli zainstalowanie Wazuh Server, Wazuh Indexer i Wazuh Dashboard za jednym razem.
```bash
sudo bash wazuh-install.sh -a
```

## Weryfikacja instalacji

Instalacja zakończyła się komunikatem INFO: Installation finished.
Po instalacji zweryfikowano czy usługa Wazuh Dashboard się uruchomiła poniższą komendą.
```bash
sudo systemctl status wazuh-dashboard
```
Usługa wykazała się statusem `active (running)`
Na agencie wpisano adres serwera `https://10.10.10.1` i przeglądarka połączyła się z Wazuh Dashboard. 

## Wynik

Przygotowano wirtualną  maszynę do instalacji, oraz zainstalowano wszystkie komponenty. W następnych etapach będę instalować agenta na maszynie z Windowsem oraz będę testować działanie.
