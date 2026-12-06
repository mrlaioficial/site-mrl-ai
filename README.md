# Enzo Meirelles | IA & Automação

Site pessoal de uma página, focado em Inteligência Artificial e automação, com botão de WhatsApp para quem quiser contratar uma solução.

- Sem dependências, sem build, sem rastreadores: um único `index.html`.
- Formulário que **não envia nada** para servidor algum: ele só monta o texto e abre o WhatsApp.

## 1. Configurar o número do WhatsApp

Abra `index.html`, procure `WHATSAPP_NUMERO` perto do final e troque:

```js
const WHATSAPP_NUMERO = "55XXXXXXXXXXX";
```

Formato: código do país + DDD + número, só dígitos. Exemplo (Brasil, DDD 11): `5511999999999`.

## 1b. Fotos e modelos de IA

- **Fotos:** coloque os arquivos em `assets/` (veja `assets/LEIA-ME.txt`): `foto.jpg` (perfil) e `g1.jpg`, `g2.jpg`, `g3.jpg` (galeria). Sem elas, o site mostra as iniciais "EM".
- **Modelos de IA:** edite a lista `MODELOS` no início do script do `index.html`. Deixe só os que você realmente usa.
- **Nome da marca:** hoje é `MEIRELLES.AI`. Para trocar, busque esse texto no `index.html` (logo e rodapé).

## Efeitos

Rede neural no fundo que reage ao mouse, cores que mudam ao descer, barra de progresso, cards com brilho e inclinação 3D, botões magnéticos, texto digitando e linha do tempo que acende ao rolar. Tudo respeita a opção "reduzir movimento" do sistema e some em celular onde não faz sentido (mouse).

## 2. Ver no seu computador

Dê dois cliques em `index.html`.

## 3. Colocar no ar (GitHub Pages, grátis)

1. Crie um repositório no GitHub (ex.: `enzo-site`) e envie estes arquivos.
2. No repositório: **Settings > Pages > Branch: `main` / `(root)` > Save**.
3. Em cerca de 1 minuto o site fica em `https://SEU-USUARIO.github.io/enzo-site/`.
4. Coloque esse link na bio do Instagram.

## Arquivos

| Arquivo | Para quê |
|---|---|
| `index.html` | O site inteiro |
| `DESTAQUES.md` | Plano dos destaques do Instagram |
| `README.md` | Este guia |
