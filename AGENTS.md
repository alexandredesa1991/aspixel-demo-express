# aspixel-demo-express — Regras Locais do Repositório

> Template oficial do pacote **Presença Express** (a partir de R$ 690). Regras globais vêm do plugin `aspixel`.

- **Stack:** Zero-build (HTML5 + CSS3 + Vanilla JS em `index.html`, `styles.css`, `content.js`, `app.js`). Não introduzir bundler nem dependências npm neste template.
- **Padrão de dados:** Manter toda a configuração do negócio centralizada em `window.EXPRESS_DATA` (`content.js`).
- **Como demo pública:** Manter `.demo-ribbon` apontando para `https://aspixel.com.br/#precos` e dados fictícios limpos.
- **Ao derivar para um cliente real (`/criar-site`):** Remover `.demo-ribbon`, substituir todos os dados/fotos de `content.js`, trocar o WhatsApp placeholder pelo número real do cliente, adicionar JSON-LD `LocalBusiness` e publicar em **Cloudflare Pages** após `/qa-entrega`.
- **Preço em público:** só o valor inicial, com “a partir de”.
