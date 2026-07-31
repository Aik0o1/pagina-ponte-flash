# Flash das Promoções — Página Ponte

Página "escolha seu grupo" para reunir os canais de WhatsApp do **Flash das Promoções** (geral e pet).

## Estrutura

- `index.html` — página principal, com os dois cards (Geral e Pet).
- `pets/index.html` — página isolada só com o card do grupo Pet, acessível em `/pets`. É uma cópia independente da principal (mesmo estilo, mesmo Pixel), só que com o array `groups` filtrado para ter só o grupo Pet.
- `imgs/avatar.png` — foto de perfil (usada como marca d'água nos cards e ícone da aba).
- `imgs/banner.png` — imagem de fundo do card "Geral".
- `imgs/pet.jpeg` — imagem de fundo do card "Pet".

Se editar algo visual (cor, texto genérico, CSS) na página principal e quiser refletir em `/pets`, é preciso replicar a mudança nos dois arquivos — eles não compartilham código, já que é um site 100% estático sem build.

## Como adicionar um novo grupo

Abra `index.html` e procure pelo array `groups` dentro da tag `<script>`:

```js
const groups = [
  {
    title: "FLASH DAS PROMOÇÕES",
    description: "Ofertas garimpadas a dedo, cupons exclusivos e alertas relâmpago.",
    tag: "GERAL",
    tagColor: "#2ecc71",
    art: "url('imgs/banner.png')",   // imagem de fundo do card, ou null
    pet: false,                       // true usa o ícone de pata em vez de imagem
    color: "green",                   // "green" ou "blue" (cor do botão)
    caption: "Grupo geral · entrada gratuita",
    url: "https://chat.whatsapp.com/..."
  }
];
```

Basta copiar um bloco `{ ... }` e colar outro logo abaixo, separado por vírgula, trocando os campos. Se quiser usar uma foto própria em vez do ícone de pata, coloque a imagem em `imgs/` e aponte `art: "url('imgs/sua-imagem.png')"`.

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
