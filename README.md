# App Lopes — landing page

Página de download do App Lopes (Distribuidora Lopes), publicada pelo GitHub Pages em
**https://app.distribuidoralopes.com.br**.

Site estático: `index.html` (CSS e JS dentro dele) + pasta `assets/`. Não há build.

## Antes de divulgar

No `index.html`, procure `PLACEHOLDER` e preencha:

| Campo | O que é | Obrigatório |
|---|---|---|
| `whatsapp` | Número dos botões de WhatsApp (DDI + DDD + número, só dígitos) | Sim |
| `ga4` | ID do Google Analytics 4 | Não |
| `metaPixel` | ID do Pixel do Meta | Não |
| `clarity` | ID do Microsoft Clarity | Não |

Cada alteração enviada para a branch `main` é publicada sozinha em 1 a 2 minutos.

## Domínio

O arquivo `CNAME` aponta o site para `app.distribuidoralopes.com.br`. No DNS de
`distribuidoralopes.com.br`, o registro precisa ser:

| Tipo | Nome | Valor |
|---|---|---|
| CNAME | `app` | `<usuario-do-github>.github.io` |
