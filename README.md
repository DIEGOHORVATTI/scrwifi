# scrwifi

Espelha celulares Android pelo Wi-Fi com [scrcpy](https://github.com/Genymobile/scrcpy), um ou vários de uma vez.

```
scrwifi --connect   # celulares no cabo (vários num hub): passa todos para o Wi-Fi
scrwifi --reconnect # reconecta pela rede os que caíram (o menu já faz isso sozinho)
scrwifi             # menu para escolher quais celulares abrir (lado a lado, já desbloqueados)
scrwifi -m 1024     # argumentos extras vão para o scrcpy
```

Requer `adb`, `scrcpy` e `whiptail`. Instalação:

```
curl -o ~/.local/bin/scrwifi https://raw.githubusercontent.com/DIEGOHORVATTI/scrwifi/main/scrwifi
chmod +x ~/.local/bin/scrwifi
```

Para reconectar sozinho a cada 2 minutos, mesmo sem abrir o `scrwifi`:

```
mkdir -p ~/.config/systemd/user
curl -o ~/.config/systemd/user/scrwifi-reconnect.service https://raw.githubusercontent.com/DIEGOHORVATTI/scrwifi/main/systemd/scrwifi-reconnect.service
curl -o ~/.config/systemd/user/scrwifi-reconnect.timer https://raw.githubusercontent.com/DIEGOHORVATTI/scrwifi/main/systemd/scrwifi-reconnect.timer
systemctl --user enable --now scrwifi-reconnect.timer
```

O cabo só é preciso de novo se o celular reiniciar: o Android sai do modo adb pelo Wi-Fi.
Troca de IP, queda do Wi-Fi e reinício do PC o `scrwifi` resolve sozinho procurando a porta 5555 na rede.

Para desbloquear celular com PIN, crie `~/.config/scrwifi/pins` (`chmod 600`), uma linha por nome do menu; `*` vale para o resto:

```
Meu celular=0000
*=1111
```
