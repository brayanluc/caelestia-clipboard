# Caelestia Clipboard

[English](README.md) | **Português (BR)**

![Quickshell](https://img.shields.io/badge/Quickshell-QML-d8c2ab?style=flat&logo=qt&logoColor=white&labelColor=4f4a47)
![Backend](https://img.shields.io/badge/Backend-cliphist%20%2B%20wl--clipboard-8fa382?style=flat&labelColor=4f4a47)
![Wayland](https://img.shields.io/badge/Wayland-Hyprland-9e8f81?style=flat&logo=wayland&logoColor=white&labelColor=4f4a47)
![UI](https://img.shields.io/badge/UI-Material%203%20Expressive-635b59?style=flat&labelColor=4f4a47)

Gaveta nativa de histórico da área de transferência em QML para o **Caelestia Shell** (Quickshell + Hyprland), usando `cliphist`. Sincroniza automaticamente com a paleta dinâmica do Caelestia, segue os princípios do Material 3 Expressive e adapta o idioma (`EN` / `PT-BR`) conforme o locale do sistema.

## Prévia

<img width="1252" height="969" alt="caelestia-clipboard-03" src="https://github.com/user-attachments/assets/99abec03-14d5-4404-a495-0cf06f08db99" /> <img width="1251" height="969" alt="caelestia-clipboard-04" src="https://github.com/user-attachments/assets/25f84cee-af04-4609-b7bb-7533a8fb4a21" /> <img width="1254" height="970" alt="caelestia-clipboard-05" src="https://github.com/user-attachments/assets/8ce006f7-2c83-477c-aa3a-b82d25cf7969" />

## Recursos

- **Visual 100% Nativo:** Usa bordas côncavas (`BlobGroup`), deformação elástica, `SearchBar`, efeitos de toque e paleta dinâmica Material You em tempo real do Caelestia.
- **Prévia Inteligente de Imagens:** Renderiza miniaturas assíncronas na lista e expande suavemente um cartão de prévia grande acima da lista apenas quando uma imagem está selecionada.
- **Colar Automaticamente (Auto-Paste):** Botão de alternância rápida na barra inferior para colar automaticamente (`Ctrl+V` / `Ctrl+Shift+V` em terminais) logo após escolher um item.
- **Limite de Histórico Configurável:** Controle deslizante integrado (`25` a `250`, ou ilimitado `∞`) que remove automaticamente entradas mais antigas.
- **Tipos de Entrada Inteligentes:** Detecta imagens (com ID, resolução e tamanho), URLs, cores hexadecimais (com amostra de cor ao vivo) e texto comum.
- **Idioma Automático:** Detecta o idioma do sistema (`EN` / `PT-BR`) automaticamente.
- **Overlay Não Destrutivo:** Instala em `~/.config/quickshell/caelestia` usando symlinks para `/etc/xdg/quickshell/caelestia`, mantendo atualizações do sistema seguras.

## Requisitos

- [caelestia-shell](https://github.com/caelestia-dots/shell)
- `cliphist` (com `wl-paste --type text --watch cliphist store` e `wl-paste --type image --watch cliphist store` iniciados no autostart do Hyprland)
- `wl-clipboard` (`wl-copy`, `wl-paste`)
- `python3`

## Instalação

### Instalação Rápida (One-Liner)

Instala o overlay QML em `~/.config/quickshell/caelestia/`, verifica dependências e configura `SUPER + V` se estiver livre (sem deixar repositório clonado no disco):

```bash
git clone --depth 1 https://github.com/brayanluc/caelestia-clipboard.git /tmp/caelestia-clipboard && /tmp/caelestia-clipboard/install.sh && rm -rf /tmp/caelestia-clipboard
```

Reinicie o Quickshell para aplicar:

```bash
pkill -x qs; caelestia shell -d
```

### Pacote Pré-Compilado para Arch / CachyOS

Baixe o `.pkg.tar.zst` mais recente em [Releases](https://github.com/brayanluc/caelestia-clipboard/releases) e instale com `pacman`:

```bash
sudo pacman -U caelestia-clipboard-git-*.pkg.tar.zst
```

### Compilar do Código-Fonte no Arch / CachyOS (`makepkg`)

Instala como pacote gerenciado pelo `pacman`, com serviço `systemd --user` e hook do `pacman` que reaplica o overlay automaticamente após atualizações do `caelestia-shell`:

```bash
git clone --depth 1 https://github.com/brayanluc/caelestia-clipboard.git /tmp/caelestia-clipboard
cd /tmp/caelestia-clipboard/aur
makepkg -si
rm -rf /tmp/caelestia-clipboard
```

> **Nota:** O `aur/PKGBUILD` já está pronto para publicação como `caelestia-clipboard-git` assim que o registro de novas contas no AUR reabrir.

## Atalho no Hyprland

Acione a gaveta via IPC do Caelestia:

```bash
caelestia shell drawers toggle clipboard
```

Exemplo para `~/.config/caelestia/hypr-user.lua` (se `SUPER + V` já estiver em uso, adicione `pcall(hl.unbind, "SUPER + V")` antes):

```lua
hl.bind("SUPER + V", hl.dsp.exec_cmd("caelestia shell drawers toggle clipboard"))
```

## Controles na Gaveta

- `Seta Cima` / `Seta Baixo` / `Tab` / `Ctrl+J` / `Ctrl+K`: Navegar pelos itens
- `Enter` ou Clique: Copiar item selecionado (e colar automaticamente se ativado)
- `Delete` ou `Ctrl+D`: Apagar item selecionado do histórico
- `Esc` ou Clique fora: Fechar a gaveta

## Desinstalação

Se instalou pelo script rápido:

```bash
git clone --depth 1 https://github.com/brayanluc/caelestia-clipboard.git /tmp/caelestia-clipboard && /tmp/caelestia-clipboard/uninstall.sh && rm -rf /tmp/caelestia-clipboard
pkill -x qs; caelestia shell -d
```

Se instalou via `pacman` / `makepkg`:

```bash
sudo pacman -Rns caelestia-clipboard-git
rm -rf ~/.config/quickshell/caelestia
pkill -x qs; caelestia shell -d
```
