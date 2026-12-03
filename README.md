# scrwifi

Espelha celulares Android pelo Wi-Fi com [scrcpy](https://github.com/Genymobile/scrcpy). Feito para quem
trabalha com vários aparelhos ao mesmo tempo: passa todos do cabo para o Wi-Fi de uma vez, abre os que você
escolher lado a lado, já com a tela ligada e desbloqueada, e reconecta sozinho quando a rede cai.

```
┌──────────────────┤ scrwifi ├──────────────────┐
│ Espaço marca, Enter abre:                     │
│                                               │
│   [*] 192.168.0.24:5555  moto g56 5G          │
│   [*] 192.168.0.64:5555  Redmi 12             │
│   [ ] 192.168.0.81:5555  POCO M4 5G           │
│                                               │
│            <Ok>              <Cancel>         │
└───────────────────────────────────────────────┘
```

## Instalação

Precisa de `adb`, `scrcpy`, `whiptail` e `xrandr` (Linux). No Ubuntu/Debian:

```sh
sudo apt install adb scrcpy whiptail x11-xserver-utils
curl -o ~/.local/bin/scrwifi https://raw.githubusercontent.com/DIEGOHORVATTI/scrwifi/main/scrwifi
chmod +x ~/.local/bin/scrwifi
```

## Primeira vez de cada celular

1. No celular, ative as **Opções do desenvolvedor** e a **Depuração USB**.
2. Ligue o Wi-Fi na mesma rede do PC.
3. Conecte no cabo (pode ser vários num hub USB) e aceite o pedido de depuração na tela.
4. Rode:

```sh
scrwifi --connect
```

Pronto: pode tirar o cabo.

## Uso

| Comando | O que faz |
| --- | --- |
| `scrwifi` | Menu para escolher quais celulares abrir. Com um só, abre direto. |
| `scrwifi -m 1024` | Qualquer argumento extra vai para o scrcpy de cada janela. |
| `scrwifi --connect` | Passa para o Wi-Fi todos os celulares ligados no cabo. |
| `scrwifi --reconnect` | Reconecta pela rede os que caíram. O menu já faz isso antes de abrir. |
| `scrwifi --help` | Resumo dos comandos. |

Cada janela leva o nome comercial do aparelho ("Redmi 12", não "23053RN02Y"), e a largura do monitor é
ocupada pelos celulares escolhidos lado a lado, cada janela na proporção da tela do aparelho.

## Desbloqueio com PIN

Sem senha, o `scrwifi` acorda a tela e desliza o bloqueio. Para celulares com PIN, crie
`~/.config/scrwifi/pins` com uma linha por nome do menu. `*` vale para os que não estão na lista:

```
Meu celular=0000
*=1111
```

```sh
chmod 600 ~/.config/scrwifi/pins
```

Padrão de desenho não é suportado.

## Reconexão automática

Para não precisar abrir o `scrwifi` para reconectar (por exemplo, ao usar o `adb` direto), instale o timer do
systemd. Ele roda `scrwifi --reconnect` a cada 2 minutos:

```sh
mkdir -p ~/.config/systemd/user
for f in service timer; do
  curl -o ~/.config/systemd/user/scrwifi-reconnect.$f \
    https://raw.githubusercontent.com/DIEGOHORVATTI/scrwifi/main/systemd/scrwifi-reconnect.$f
done
systemctl --user enable --now scrwifi-reconnect.timer
```

Para desligar: `systemctl --user disable --now scrwifi-reconnect.timer`.

## Limites

- **Celular reiniciou:** o Android sai do modo adb pelo Wi-Fi e precisa do cabo e de `scrwifi --connect` de
  novo. Troca de IP, queda do Wi-Fi e PC que saiu da rede e voltou se resolvem sozinhos.
- **Rede /24:** a reconexão procura a porta 5555 nos 254 endereços da rede do PC.
- **Segurança:** a porta 5555 fica aberta na rede. Só conecta quem o celular já autorizou, mas use em rede
  confiável.
