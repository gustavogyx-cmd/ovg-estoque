# App "OVG Estoque" para o celular

Esta pasta é uma página pequena que mostra o painel do Estoque em tela cheia. Depois de instalada,
ela fica na tela inicial do celular como um aplicativo: abre sem a barra do navegador, sem o aviso
do Google Apps Script e sem o cabeçalho do Painel de Senhas.

O painel continua vindo do Apps Script, ao vivo. Esta página não guarda senhas, fotos nem dados.

## 1. Link do painel
Não precisa editar nada. Na primeira vez que o app abre num celular, ele pede o link do painel (o que
termina em `/exec`, em Implantar → Gerenciar implantações) e guarda esse link só naquele aparelho.
Para já mandar o link pronto, abra uma vez `ENDEREÇO_DO_APP/?painel=SEU_LINK/exec`.
Para trocar o link: `ENDEREÇO_DO_APP/?reset=1`.
Se preferir que todos os celulares abram direto, cole o link em `URL_PAINEL` no `index.html`.

## 2. Publicar a pasta (GitHub Pages, gratuito)
1. Crie uma conta em github.com, se ainda não tiver.
2. Os arquivos já estão no repositório `ovg-estoque`.
3. Vá em **Settings → Pages → Branch: main → Save**.
4. Em 1 ou 2 minutos o endereço fica pronto, algo como `https://SEU_USUARIO.github.io/ovg-estoque/`.

## 3. Instalar no celular
- **Android (Chrome):** abra o endereço → menu ⋮ → **Instalar app** (ou "Adicionar à tela inicial").
- **iPhone (Safari):** abra o endereço → botão Compartilhar → **Adicionar à Tela de Início**.

Na primeira vez, o painel pede o PIN, como sempre.

## Fotos
Se a câmera não abrir dentro do app, use o botão **📷 Câmera do celular**: ele abre a câmera do próprio
aparelho. Cada foto tirada entra na lista. Tire quantas precisar e toque em **⬆ Enviar**.

## Sem instalar nada
Também dá para abrir direto `LINK/exec?p=estoque&app=1` no navegador do celular. A tela já sai só com o
painel do Estoque, mas a barra do navegador e o aviso do Google continuam aparecendo.
