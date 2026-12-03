# scrwifi

Espelha celulares Android pelo Wi-Fi com [scrcpy](https://github.com/Genymobile/scrcpy), um ou vários de uma vez.

```
scrwifi --connect   # celular no cabo: passa para o Wi-Fi (só a primeira vez)
scrwifi             # menu para escolher quais celulares abrir
scrwifi -m 1024     # argumentos extras vão para o scrcpy
```

Requer `adb`, `scrcpy` e `whiptail`. Instalação:

```
curl -o ~/.local/bin/scrwifi https://raw.githubusercontent.com/DIEGOHORVATTI/scrwifi/main/scrwifi
chmod +x ~/.local/bin/scrwifi
```
