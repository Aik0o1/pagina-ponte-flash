# Achadinhos Bela — Página Ponte

Página de entrada do grupo VIP de WhatsApp **Achadinhos Bela** (beleza, maquiagem, perfume, cabelo e moda). É pra onde os anúncios e a bio apontam: a pessoa vê a marca e clica em "Entrar no grupo grátis".

## Identidade visual

- **Cores** (tiradas do logo): rosa `#f03c7e`, rosa escuro `#d81f64`, laranja das sacolas `#ff6a1f`, texto ameixa `#2b0a12`, fundo creme rosado `#fff6f9`. Estão como variáveis no `:root` do `index.html`.
- **Fontes** (Google Fonts): `Pacifico` para o nome da marca (mesmo estilo cursivo do logo) e `Poppins` para o resto.

## Estrutura

- `index.html` — a página inteira (site 100% estático, sem build).
- `imgs/logo-achadinhos-bela.jpg` — arte principal do card (logo Achadinhos Bela).
- `imgs/avatar-achadinhos-bela.png` — foto de perfil redonda do topo e ícone da aba.
- `imgs/og-achadinhos-bela.jpg` — imagem que aparece no preview quando o link é compartilhado (WhatsApp, Instagram etc.).

## Link do grupo

Abra `index.html`, procure o array `groups` dentro da tag `<script>` e troque o `url` pelo link de convite do grupo:

```js
const groups = [
  {
    title: "Achadinhos Bela",
    description: "Maquiagem, perfume, cabelo, skincare e moda com desconto de verdade — direto no seu WhatsApp.",
    tag: "GRUPO VIP · ABERTO",
    art: "url('imgs/logo-achadinhos-bela.jpg')",        // imagem do card (quadrada)
    chips: ["💄 Maquiagem", "🌸 Perfumes", "💇‍♀️ Cabelo", "👗 Moda"],
    icon: "whatsapp",                   // "whatsapp" ou "telegram"
    caption: "Entrada gratuita · vagas limitadas",
    url: "https://chat.whatsapp.com/..." // link de convite do grupo
  }
];
```

Pra ter mais de um grupo (ex.: um de perfumes e outro de moda), copie um bloco `{ ... }` e cole outro logo abaixo, separado por vírgula.

## Facebook Pixel (Meta Ads)

O Pixel `873860442150297` já está instalado no `<head>` da página:

- Dispara `PageView` automaticamente quando alguém abre a página.
- Dispara `Lead` toda vez que alguém clica em um dos links (útil para criar públicos/otimizar campanhas de conversão no Gerenciador de Anúncios).

Para conferir se está funcionando, instale a extensão **Meta Pixel Helper** no Chrome e abra a página publicada.

## Deploy (hospedar a página)

Qualquer serviço de hospedagem de site estático funciona, pois é só HTML/CSS/JS puro. Opções gratuitas mais simples:

### GitHub Pages
1. No repositório do GitHub, vá em **Settings → Pages**.
2. Em "Source", selecione a branch `main` e a pasta `/root`.
3. Salve. Em alguns minutos o site estará em `https://<seu-usuario>.github.io/<repo>/`.
4. Para usar seu domínio próprio: em **Settings → Pages → Custom domain**, digite seu domínio e siga as instruções de DNS (registro `CNAME` apontando para `<seu-usuario>.github.io`).

### Netlify / Vercel (alternativa)
1. Crie uma conta e conecte este repositório do GitHub.
2. Não é necessário comando de build — é um site estático.
3. Depois do deploy, adicione o domínio próprio nas configurações do projeto.

## Domínio próprio

Depois de comprar o domínio (Registro.br, GoDaddy, Namecheap etc.), basta apontar o DNS para o serviço escolhido acima (GitHub Pages, Netlify ou Vercel) seguindo as instruções que cada um mostra na tela.
