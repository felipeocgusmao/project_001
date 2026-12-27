# Auditoria de segurança — landing Maze Gusmão (project_001)

Data: 2026-12-27 · Âmbito: site estático HTML/CSS/JS puro (`index.html`, `privacidade.html`, `termos.html`, `css/style.css`, `js/main.js`, assets) em `main` @ `6c410ed`. Método: leitura integral dos ficheiros de texto + `search_code` (innerHTML, segredos, formulários, `target="_blank"`, `fetch`, `eval`, `.env`, `vercel.json`, `.gitignore`).

## Resumo

Sem vulnerabilidades críticas/altas. Não há backend, base de dados, autenticação, pagamentos nem chaves no cliente — a maior parte das classes "vibe-coded" (SQLi, auth quebrada, IDOR, segredos de servidor expostos) **não se aplica**. O único achado material era a **ausência de headers de segurança** (sem `vercel.json`), corrigido nesta branch. Restantes itens são endurecimento de baixo risco.

## Protegido (verificado)

| Área | Evidência |
|---|---|
| Segredos/chaves no cliente | `search_code` por api_key/secret/token/password: 0 resultados (só "design tokens" no README). Sem Supabase/Firebase/analytics/pixel. Único identificador é o número de WhatsApp comercial, público por desenho. |
| `.env` no Git | Sem `.env`, `vercel.json` ou `.gitignore` na raiz (search_code filename: 0). Adicionado `.gitignore` preventivo nesta branch. |
| XSS | 8 usos de `innerHTML`, todos com dados estáticos do próprio código (`SERVICES`/`QUIZ_*`/ícones) passados por `escapeHtml()`; input do utilizador só entra via `textContent` (ecrãs de sucesso) e `encodeURIComponent` (URL do WhatsApp). Sem `eval`, `document.write`, handlers inline (`onclick` etc.) nem `fetch`/XHR. |
| Formulários | 2 forms (`bookingForm`, `modalForm`) sem `action`/`method`: `preventDefault()` + `checkValidity()`/`reportValidity()`, nome/telefone/consentimento `required`. Nada é enviado para servidor: a mensagem só sai quando a pessoa confirma o envio no WhatsApp (`wa.me/...?text=` codificado). Sem backend = sem spam de servidor, sem armazenamento de dados pessoais pelo site. |
| Links externos | Todos os `target="_blank"` (wa.me, gov.br/anpd, páginas legais) já tinham `rel="noopener"` (externos também `noreferrer`). Único recurso de terceiros: Google Fonts (CSS/fontes); sem JS de terceiros, logo SRI não se aplica de forma prática. |
| Dados pessoais | Só o contacto comercial já publicado (WhatsApp) e fotos/nome profissionais. Sem e-mail pessoal, morada, CNPJ ou dados de clientes no código. Nota: o placeholder dos campos de telefone repete esse mesmo número público — inofensivo, mas pode trocar-se por um exemplo genérico se se quiser reduzir scraping. |
| Cookies/tracking | Sem cookies, `localStorage`/`sessionStorage` nem ferramentas de análise — coerente com a Política de Privacidade. |

## Exposto / corrigido nesta branch

1. **Média-baixa — Sem headers de segurança.** Não existia `vercel.json`; clickjacking (iframe), MIME-sniffing e injeção de recursos ficavam só dependentes dos defaults da Vercel. → Novo `vercel.json` para `/(.*)`: CSP restritiva (`default-src 'self'`; `script-src 'self'`; estilos/fontes só `self` + Google Fonts; `object-src 'none'`; `base-uri`/`form-action 'self'`; `frame-ancestors 'none'`), `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, `Permissions-Policy` (câmara/microfone/geolocalização/pagamento/USB desligados), `Cross-Origin-Opener-Policy: same-origin`, HSTS 2 anos.
   - Para a CSP não precisar de `'unsafe-inline'`: script inline do ano nas páginas legais → `js/legal-year.js`; 6 atributos `style="…"` → classes `.icon-sprite`/`.u-full-width` em `css/style.css`. JSON-LD (`application/ld+json`) não é executável e não é bloqueado.
   - **Validar no preview da Vercel antes do merge**: fontes, quiz, modal, formulários e botão flutuante de WhatsApp; consola sem violações de CSP.
2. **Baixa — `window.open(..., '_blank')` sem features** (4 sítios em `js/main.js`). Browsers modernos já implicam `noopener`, mas ficou explícito: `'noopener,noreferrer'`.
3. **Baixa — Inputs sem limites.** Sem `maxlength`/`autocomplete`; telefone sem validação de formato (só `required`). → `maxlength` 120/30/1000, `autocomplete="name|tel"`, `inputmode="tel"`. Sem `pattern` rígido de propósito: o atendimento é para Brasil e exterior, um padrão BR bloquearia números internacionais. A mensagem livre ("situação") vai no parâmetro `text` do URL do WhatsApp — fica no histórico do browser da própria pessoa; o limite de 1000 caracteres também evita URLs excessivas.
4. **Informativo — Telefone recolhido mas não incluído na mensagem** do WhatsApp (ambos os forms; a variável `phone` nem é usada em `getBookingWhatsAppMessage`). Bom para minimização de dados, mas confirmar se é intencional: quem recebe não vê o número escrito no form (vê o número da conta que envia). Não alterado.
5. **Defesa em profundidade** — `escapeHtml()` também nos `data-area/duration/goal` do quiz (IDs estáticos hoje) e `rel="noopener noreferrer"` uniformizado nos links legais.

## Não aplicável

SQL/NoSQL injection, autenticação/sessões, autorização/IDOR, CSRF (sem pedidos com estado), upload de ficheiros, SSRF, dependências vulneráveis (zero dependências JS/CSS; sem `package.json`), rate-limiting de API (sem API). Spam: sem endpoint para abusar; o risco residual é mensagens indesejadas no WhatsApp comercial, mitigável nas definições do WhatsApp Business, não no código.

## Recomendações futuras (fora deste PR)

- Se um dia houver formulário com backend/analytics: rever CSP, política de privacidade e aviso de cookies (o README já o assinala), e só então CAPTCHA/rate-limit.
- Manter qualquer chave futura apenas em variáveis de ambiente da Vercel — nunca em JS do cliente; o `.gitignore` novo cobre `.env*`.
- Confirmar no preview os headers (ex.: securityheaders.com) depois do deploy.
