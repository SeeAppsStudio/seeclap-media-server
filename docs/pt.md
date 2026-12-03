# SeeClap Media Server — transferir e instalar

O SeeClap Media Server coloca **os seus próprios vídeos** (filmes, séries, vídeos de família) e os seus
canais em todas as suas televisões e telemóveis, na app SeeClap. Instala-se num computador de casa,
num Raspberry Pi ou num NAS, e faz tudo sozinho: reconhece os seus vídeos, organiza-os e mostra-os
aos seus aparelhos.

No computador, a app chama-se **SeeClap Media Server**. Precisa de uma conta SeeClap (a mesma que usa na
app SeeClap da sua televisão ou do seu telemóvel).

## 1. Transferir

Escolha o ficheiro que corresponde ao seu computador, na versão mais recente:
**https://github.com/SeeAppsStudio/seeclap-media-server/releases/latest**

| O seu computador | O ficheiro a escolher |
|---|---|
| Mac com chip Apple ou Intel (macOS 12 ou mais recente) | `SeeClap-Media-Server-mac.dmg` |
| PC com Windows 10 ou 11 | `SeeClap-Media-Server-windows-setup.exe` |
| PC com Linux: Debian 12 e posteriores, Ubuntu 24.04 e posteriores, Mint 22… | `SeeClap-Media-Server-linux-amd64.deb` |
| Os mesmos, com processador ARM (incluindo um Raspberry Pi com ecrã) | `SeeClap-Media-Server-linux-arm64.deb` |
| Qualquer outro Linux (Fedora, Arch, openSUSE, Ubuntu 22.04, Mint 21…) | `SeeClap-Media-Server-linux-x86_64.AppImage` |
| Os mesmos, com processador ARM | `SeeClap-Media-Server-linux-arm64.AppImage` |
| Raspberry Pi, NAS, servidor sem ecrã | um único comando, veja a parte 5 |

Só transfira o SeeClap Media Server daqui ou de seeclap.com.

## 2. Instalar num Mac

1. Abra o ficheiro `.dmg` que transferiu.
2. Arraste o **SeeClap Media Server** para a pasta **Aplicações**.
3. Abra o SeeClap Media Server a partir da pasta Aplicações (ou do Launchpad).
4. Inicie sessão com a sua conta SeeClap. Um guia acompanha-o depois, passo a passo.

O Mac pode pedir-lhe que autorize o SeeClap Media Server a **encontrar dispositivos na rede local**:
responda **«Permitir»**. É isto que permite às suas televisões encontrarem o seu Mac.

## 3. Instalar no Windows

1. Faça duplo clique em `SeeClap-Media-Server-windows-setup.exe`.
2. O Windows talvez mostre um ecrã azul **«O Windows protegeu o seu PC»**. É normal:
   o SeeClap é um pequeno estúdio independente e o Windows ainda não conhece esta app.
   Clique em **«Mais informações»** e depois em **«Executar mesmo assim»**.
3. A instalação demora cerca de um minuto, sem lhe pedir nada. O SeeClap Media Server abre-se sozinho.
4. Inicie sessão com a sua conta SeeClap. Um guia acompanha-o depois, passo a passo.

Em seguida, o Windows pergunta se o SeeClap Media Server pode **aceder a redes públicas e privadas**:
clique em **«Permitir acesso»**. Se clicou em «Cancelar», o SeeClap Media Server diz-lho e
ajuda-o a corrigir: o Windows pede então a sua autorização («Sim») ou, numa conta sem direitos de
administrador, a palavra-passe de um administrador.

O SeeClap Media Server fica depois no ambiente de trabalho, no menu Iniciar, e o seu ícone junto ao
relógio (por vezes sob a pequena seta **^**).

## 4. Instalar no Linux

**Com o ficheiro `.deb`** (Debian, Ubuntu, Mint):

1. Faça duplo clique no ficheiro `.deb`: a sua loja de aplicações («Ubuntu Software», «Software») propõe
   instalá-lo. Ou, num terminal, na pasta do ficheiro:
   ```
   sudo apt install ./SeeClap-Media-Server-linux-*.deb
   ```
2. Abra o **SeeClap Media Server** a partir da lista das suas aplicações.
3. Inicie sessão com a sua conta SeeClap. Um guia acompanha-o depois, passo a passo.

No GNOME, o ícone junto ao relógio só aparece com a extensão «AppIndicator» (o Ubuntu
já a tem).

**Com a AppImage** (todos os outros Linux):

1. Clique com o botão direito no ficheiro `.AppImage` → **Propriedades** → assinale **«Permitir a execução do ficheiro como programa»**. Ou, num terminal:
   ```
   chmod +x SeeClap-Media-Server-linux-*.AppImage
   ```
2. Faça duplo clique nele. O SeeClap Media Server instala-se na sua pasta pessoal e adiciona-se
   à lista das suas aplicações.
3. Inicie sessão com a sua conta SeeClap.

## 5. Raspberry Pi, NAS, servidor sem ecrã

Um único comando, no terminal da máquina (substitua o endereço pelo da sua conta
SeeClap):

```
curl -fsSL https://github.com/SeeAppsStudio/seeclap-media-server/releases/latest/download/install.sh | sudo sh -s -- --email voce@exemplo.pt
```

Instala o servidor, arranca-o com a máquina e mostra uma ligação `seeclap://…`. Cole essa ligação
no SeeClap Media Server do seu computador (em «Os seus servidores»), ou abra-a
no seu telemóvel: o servidor fica associado à sua conta. Há guias passo a passo, para cada NAS,
em **https://seeclap.com/pt/media-server/docs**.

## 6. As atualizações

- **Mac e Windows**: não tem de fazer nada. O SeeClap Media Server transfere a nova versão sozinho e
  instala-a quando fecha a janela. As suas televisões voltam a encontrar o servidor alguns segundos depois.
- **Linux (.deb)**: transfira o novo ficheiro `.deb` e instale-o por cima, e depois volte a abrir o SeeClap Media Server: o servidor arranca com ele.
- **Linux (AppImage)**: transfira a nova AppImage, torne-a executável como na instalação e abra-a; substitui a versão anterior sozinha.
- **Raspberry Pi, NAS**: volte a executar o mesmo comando; atualiza sem apagar nada.

## 7. Desinstalar

Os seus vídeos **nunca** são apagados. A biblioteca e as suas definições são mantidas: se
voltar a instalar, está tudo lá.

- **Mac**: na app, **Definições**, ao fundo: **Remover…**. O servidor para, deixa de arrancar com
  o Mac e a app vai para o Lixo.
- **Windows**: Definições → Aplicações → Aplicações instaladas → SeeClap Media Server → «…» →
  **Desinstalar**.
- **Linux (.deb)**: `sudo apt remove seeclap-server-desktop`.
- **Linux (AppImage)**: num terminal, execute `./SeeClap-Media-Server-linux-x86_64.AppImage --uninstall` (o nome exato do seu ficheiro: `arm64` em vez de `x86_64` num computador ARM) e depois apague o ficheiro.
- **Raspberry Pi, NAS**: o mesmo comando, seguido de `--uninstall`.

## 8. Precisa de ajuda?

- O guia completo, com imagens: **https://seeclap.com/pt/media-server/docs**
- Escreva-nos: **https://seeclap.com/pt/contact-us**
