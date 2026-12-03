# scrwifi

Espelha celulares Android pelo Wi-Fi com [scrcpy](https://github.com/Genymobile/scrcpy), um ou vários de uma vez.

```
scrwifi --connect   # celular no cabo: passa para o Wi-Fi (só a primeira vez)
scrwifi             # menu para escolher quais celulares abrir (lado a lado, já desbloqueados)
scrwifi -m 1024     # argumentos extras vão para o scrcpy
```

Requer `adb`, `scrcpy` e `whiptail`. Instalação:

```
curl -o ~/.local/bin/scrwifi https://raw.githubusercontent.com/DIEGOHORVATTI/scrwifi/main/scrwifi
chmod +x ~/.local/bin/scrwifi
```

Para desbloquear celular com PIN, crie `~/.config/scrwifi/pins` (`chmod 600`), uma linha por celular com o nome que aparece no menu:

```
POCO M4 5G=1234
```
