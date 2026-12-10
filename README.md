# Protocolo 72h: página de vendas

Página estática do Protocolo 72h, do canal Terra Paralela. Não precisa de build: abra o `index.html` com dois cliques ou suba a pasta inteira para a hospedagem.

```
index.html          página de vendas (CSS e JS embutidos)
termos.html         Termos de Uso (texto-modelo)
privacidade.html    Política de Privacidade / LGPD (texto-modelo)
assets/             logo, planeta, mockup, selo da garantia, og.png e ícones
assets/og-source.html  fonte da imagem de compartilhamento (para regerar o og.png)
```

## 1. Trocar o checkout e os preços

Tudo fica no objeto `CONFIG`, no começo do `<script>` do `index.html`:

```js
checkoutUrl: "https://pay.kiwify.com.br/SEU-LINK",
precoDe: "232", precoPor: "37", parcelas: "6x de R$ 6,90",
precoDepois: "47", parcelasDepois: "6x de R$ 8,77",
emailSuporte: "contato@seudominio.com",
whatsappSuporte: "5511999999999",   // vazio = esconde o link do WhatsApp
metaPixelId: "", ga4Id: ""          // vazio = não carrega
```

Os 7 botões de compra (e a barra fixa do celular) usam `checkoutUrl` e repassam
`utm_source`, `utm_medium`, `utm_campaign`, `utm_content`, `utm_term`, `src` e `sck` da URL atual.

Eventos enviados (só se o ID existir): `PageView`, `ViewContent` (quando a oferta aparece),
`InitiateCheckout` (clique em comprar) e `quiz_complete` (com a nota). No GA4, `ViewContent`
vira `view_item` e `InitiateCheckout` vira `begin_checkout`.

## 2. Ativar o contador

Preencha a data real do fim do lançamento, com fuso:

```js
fimDoLancamento: "2026-12-20T23:59:00-03:00"
```

- Com `null` (padrão), o contador não aparece.
- Com data futura, ele aparece na faixa amarela do topo.
- Quando zera, o preço vira `precoDepois` sozinho e o contador some.
- Ele nunca reinicia e não usa localStorage. Só use datas verdadeiras.

## 3. Ativar os depoimentos

Na seção `<section id="depoimentos" ... hidden>` do `index.html`:

1. Use só comentários reais, com permissão de quem escreveu.
2. Salve os prints em `assets/` como WebP (~600 px de largura) e ajuste `src`, `width` e `height`.
3. Troque "Nome" e "Cidade/UF".
4. Apague o atributo `hidden`.

## 4. Antes de publicar

- Troque `SEUDOMINIO.com` no `<head>` (canonical, `og:url`, `og:image`, `twitter:image`).
  O WhatsApp e o Facebook só mostram a imagem com URL absoluta.
- Procure no código por `CONFERIR`, `TROCAR`, `INSERIR` e `REVISAR`.

## 5. Publicar

**Netlify:** entre em app.netlify.com → *Add new site* → *Deploy manually* e arraste a pasta
inteira. Para usar domínio próprio: *Domain settings*.

**Vercel:** em vercel.com → *Add New… → Project*, importe o repositório do GitHub
(framework: *Other*, sem build command, output = raiz). Ou, no terminal, dentro da pasta:
`npx vercel` (primeira vez) e `npx vercel --prod`.

## 6. Testar localmente e rodar o Lighthouse

```bash
npx serve .                          # abre em http://localhost:3000
npx lighthouse http://localhost:3000 --view
```

Ou no Chrome: DevTools → aba *Lighthouse* → *Mobile* → *Analyze page load*.
Na medição local (servidor com compressão, mobile): Desempenho 91, Acessibilidade 100,
Boas práticas 100, SEO 100.

## Regerar a imagem de compartilhamento (og.png)

```bash
chrome --headless --screenshot=assets/og.png --window-size=1200,630 assets/og-source.html
```
