# AGENTS.md — blackink-website

Caderno de aprendizados específicos da landing. **Append-only, teto 200 linhas.**

---

## 2026-04-08 — CSS brace balance pós-edit
**Regra**: após editar o bloco `<style>` do index.html, rodar script Python de contagem `{` vs `}` antes de considerar pronto.
**Motivo**: um único brace desbalanceado silencia CSS de tudo abaixo — regressão visual em cascata.
**Status**: ativo

## 2026-04-08 — FAQ usa details sem transition
**Regra**: FAQ é feita com `<details>` nativo. CSS transition em `max-height` do summary/content não funciona nativamente. Se precisar animar, usar JS controlando classe.
**Status**: ativo

---

## 2026-04-08 — Ordem dos breakpoints é cascata — não reordenar
**Contexto**: `767 → 768 → 640 → 600 → 500 → 480 → 390`. Alguns blocos dependem do anterior ter rodado (cascade).
**Regra**: ao adicionar novo breakpoint, inserir respeitando a ordem atual. Nunca mover um `@media` existente.
**Motivo**: media query que resolve depois "ganha", mudar ordem silenciosamente quebra layout em um device específico.
**Status**: ativo

## 2026-04-08 — `body:has()` do WhatsApp FAB é frágil
**Contexto**: sticky CTA e WhatsApp FAB disputam espaço. Reposicionamento usa `body:has(.sticky-cta.visible) .whatsapp-fab { bottom: ... }`.
**Regra**: não alterar classes `.sticky-cta`, `.sticky-cta.visible` nem `.whatsapp-fab` sem atualizar o seletor `body:has()`. Testar as duas posições (com e sem sticky CTA visível).
**Status**: ativo

## 2026-04-08 — Period switcher: row no mobile médio, column só em 480px
**Contexto**: decisão documentada em MEMORY. Tentativa de column em 600px ficou apertado.
**Regra**: period switcher mantém `flex-direction: row` até 481px; em `@media (max-width: 480px)` vira `column`.
**Status**: ativo

## 2026-04-08 — Sem framework, sem externalizar CSS
**Contexto**: decisão de performance — landing precisa de TTFB + LCP mínimos. Vue/React/CSS externo acrescenta round trip.
**Regra**: não propor migração para framework. CSS fica inline no `<style>` do `index.html`. `css/abyss-tokens.css` é a ÚNICA exceção (tokens compartilháveis).
**Status**: ativo

## 2026-04-08 — `var(--ease)` obrigatório em toda animação
**Contexto**: `cubic-bezier(0.16,1,0.3,1)` é a assinatura temporal da marca. Usar `ease`, `ease-out`, `linear` ou outros cubic-bezier quebra a sensação premium (ver `premium-design-formula.md`).
**Regra**: toda `transition` e `animation` usa `var(--ease)`. Exceção documentada com comentário `/* motivo */`.
**Status**: ativo

## 2026-04-08 — `!important` precisa de comentário
**Contexto**: landing acumulou `!important` órfãos que mascararam regressão de especificidade.
**Regra**: todo `!important` novo precisa de comentário na linha anterior explicando porquê (ex: sobrescrevendo HeroUI inline, ou fighting com Tailwind reset). Auto-review rejeita sem comentário.
**Status**: ativo

## 2026-04-24 — Reestruturação: 20 seções → 10 seções
**Contexto**: análise ultra premium identificou fadiga cognitiva (20 seções vs 6 da Stripe). Sonar (diferenciador único) estava enterrado na posição 15.
**Mudanças**: Sonar subiu para posição 4. Removidos: App Mobile, Como Funciona, Widget WhatsApp (HTML+JS), Community section. Hero copy mudou de "Proteja/Controle/Escale" para "Tracking/Proteção/Memória". Subtitle agora: "A infraestrutura completa para o afiliado que opera no Google Ads".
**Status**: superseded por reposicionamento cloaker (2026-07-31)

## 2026-07-31 — Cloaker como produto principal
**Contexto**: cloaker passou a ser o core do produto; copy "Proteção do Tráfego" escondia o diferencial.
**Mudanças**: hero H1/badge lideram com Cloaker; seção features antes do Sonar; nav/footer "Features" → "Cloaker"; FAQ + JSON-LD com pergunta explícita sobre cloaker; zero "proteção" em copy visível ao usuário na landing.
**Regra**: não voltar a usar "proteção" como framing de produto — falar de cloaker, safe page, offer page, filtragem de bots/VPNs.
**Status**: ativo
**Status**: ativo

## 2026-04-24 — WhatsApp Widget removido do body e JS
**Contexto**: emojis, badge vermelho falso e mensagens rotativas intrusivas violavam Quiet Luxury. Link WhatsApp mantido no footer e CTA final.
**Regra**: não restaurar widget flutuante. CSS do widget permanece no `<style>` (inócuo) para não arriscar desbalancear braces.
**Status**: ativo

## 2026-04-24 — Sonar tabs reduzidos de 7 para 3
**Contexto**: 7 tabs causavam fadiga no final da página. Mantidos: Testes, Ofertas, Headlines.
**Regra**: se adicionar tabs ao Sonar, manter máximo 4 para progressive disclosure.
**Status**: ativo

## 2026-08-03 — Plano Maré (cloaker-only R$399,99)
**Contexto**: novo tier entre Raso e Recife; CTAs liberados; cadastro reativado.
**Mudanças**: plano Maré em index/subscribe/cadastro/termos; comparison table 5 cols; cadastro sidebar plan-aware; submit "Continuar para Pagamento" ativo.
**Regra**: Maré = cloaker-only com App Mobile (sem tracker/sonar); Recife = tracker + cloaker.
**Status**: superseded por pivot cloaker-only (2026-08-11)

## 2026-08-11 — Pivot cloaker-only (produto único)
**Contexto**: tracker removido como produto; BlackInk é 100% cloaker server-side para Google Ads.
**Mudanças**: plano Raso removido; 3 tiers cloaker (Maré/Recife/Abissal); Sonar, postback, funil e seções tracker removidas da landing; comparison table só cloaker; cadastro PLANS sem Raso.
**Regra**: não reintroduzir tracker como produto ou plano — falar de cloaker, safe page, offer page, bots, VPNs, revisores de anúncio.
**Status**: ativo

## 2026-08-11 — Deploy HostGator-only (AWS removido)
**Contexto**: site estático migrou de AWS S3 + CloudFront para HostGator via FTP.
**Mudanças**: removido `.github/workflows/deploy.yml` (S3 sync + invalidação CloudFront); deploy ativo é `.github/workflows/ftp-deploy.yml` no push à branch `production`.
**Regra**: não reintroduzir workflow AWS; credencial FTP via secret `FTP_PASSWORD` no GitHub (nunca hardcode).
**Status**: ativo

## 2026-08-11 — Produto único R$399,99 (sem tiers)
**Contexto**: tiers Maré/Recife/Abissal removidos; BlackInk vende um único cloaker a R$ 399,99/mês.
**Mudanças**: pricing single-card na landing; subscribe redireciona para cadastro; cadastro default plan=Maré (nome API interno); comparison table entre tiers removida; FAQ sem comparação de planos.
**Regra**: não reintroduzir tiers ou seleção de plano no site — um produto, um preço. API `plan_name` continua `Maré` até backend migrar.
**Status**: ativo

## 2026-08-11 — Pricing narrativo (produto único)
**Contexto**: preço não pode parecer lista de planos — usuário escolhe só periodicidade (mensal/trimestral/anual).
**Mudanças**: seção `#pricing` em 3 atos (custo → valor → investimento); switcher "Como prefere pagar?"; nav "Investimento"; cadastro "Resumo da assinatura" com linha de cobrança.
**Regra**: framing de billing period, nunca de tier/plano múltiplo.
**Status**: ativo

**Status**: ativo

## 2026-08-12 — Headlines sem ponto final
**Contexto**: ponto final em frases de destaque (hero, H2 banner) parece pesado e quebra ritmo visual.
**Regra**: H1/H2 e linhas de billboard (hero `.ln-i`, marquee, sticky CTA punch) sem `.` no final; parágrafos, FAQ e meta mantêm pontuação normal.
**Status**: ativo

## 2026-08-24 — Hero sem split por caractere
**Contexto**: JS embrulhava cada letra do H1 em `<span class="ch">` com `display:inline-block`. Kerning some, `letter-spacing` negativo desalinha em Safari/Firefox, e `background-clip:text` no pai virava fantasma.
**Regra**: o H1 anima por linha (`.ln` / `.ln-i` + classe `.go`). Nunca fatiar o texto em spans por letra. Gradiente fica no `.ln-i.grad-hero`.
**Status**: ativo

## 2026-08-12 — Posicionamento plataforma profissional
**Contexto**: landing precisa transmitir plataforma enterprise (proteção de campanhas, controle de acesso, infraestrutura) — não script/tool improvisado.
**Mudanças**: seção `#como-funciona` com fluxo visual Visitante → BlackInk → Análise → Safe/Offer; 8 pilares; hero/marquee/nav/footer/sticky CTA com tom de plataforma; nav link "Como funciona".
**Regra**: usar "proteção de campanhas" e "plataforma" como framing profissional; evitar tom de script barato. "Proteção do tráfego" genérico continua evitado — ser específico (campanhas, contas de anúncios).
**Status**: ativo

## 2026-08-12 — Narrativa correta de setup do cloaker
**Contexto**: copy antiga dizia conectar Google Ads via OAuth e "definir URLs" — o cloaker não integra com Google; páginas são cadastradas na plataforma (ou via BlackInk Clone) e o tráfego aponta para URL da BlackInk.
**Regra**: setup = cadastrar safe/offer page na plataforma → configurar regras → apontar tráfego para URL BlackInk. Nunca OAuth/conexão com conta de anúncios como passo de setup. FAQ, HowTo JSON-LD e trust badges devem refletir camada intermediária server-side, não "integração" com Google, Meta ou TikTok.
**Status**: ativo

<!-- Novas entradas abaixo -->

## 2026-08-18 — Posicionamento multi-plataforma (tráfego pago)
**Contexto**: produto funciona igual para Google Ads, Meta, TikTok e outras — anunciante aponta destino do anúncio para URL BlackInk; não há OAuth com nenhuma rede.
**Regra**: copy user-facing usa "tráfego pago", "revisores de anúncio", "conta de anúncios" — nunca Google Ads sozinho como canal exclusivo. SEO/JSON-LD pode listar Google Ads + Meta + TikTok juntos. Padrão de substituição: "para Google Ads" → "para tráfego pago" ou "Google Ads, Meta, TikTok e outras plataformas".
**Validação pós-edit**: `grep -i "Google Ads"` — deve restar só em listas multi-plataforma ou tags SEO; zero frases que impliquem exclusividade.
**Status**: ativo

## 2026-08-19 — WhatsApp removido do site
**Contexto**: decisão de não expor contato via WhatsApp no site público — links, widget flutuante, comunidade e referências em copy legal/FAQ.
**Regra**: não reintroduzir links `wa.me`, `chat.whatsapp.com`, widget `.wa-widget` nem menções a suporte/comunidade via WhatsApp. Contato via email (`suporte@theblack.ink`) e ticket/chat na plataforma.
**Status**: ativo

## 2026-08-22 — Conversão: prova no hero, sem mentir
**Contexto**: copy agressiva de fora pedia “garante que o revisor nunca mais vê”, “grátis 7 dias” e US$ na home PT.
**Regra**: prova imediata abaixo do CTA (sem OAuth, sem script, domínio seu, 7 dias de garantia). Não escrever trial grátis nem garantia de que o revisor nunca vê. Home PT = R$ 399,99; `/en` = $69.99.
**Status**: ativo

## 2026-08-22 — Whop Pixel: só eventos de funil
**Contexto**: o snippet global já chama `whop.track("page")`. Purchase/checkout o Whop registra no servidor.
**Regra**: não adicionar page view, purchase, subscription ou checkout. O painel do Whop lê o HTML da landing — os literais `whop.track('view_content')` e `whop.track('complete_registration')` precisam existir em `index.html` e em `en/index.html`. Disparo: `view_content` em seção/período; `add_to_cart` + `complete_registration` no `.plan-link`; `complete_registration` de novo no cadastro ok; `contact` no mailto. PT usa `currency: 'BRL'`; `/en` usa `currency: 'USD'` e `69.99`.
**Status**: ativo

## 2026-08-22 — Funil USD Whop é paralelo ao Stripe BRL
**Contexto**: tráfego estrangeiro / ads em inglês paga em dólar na Whop; o funil PT continua Stripe R$ 399,99.
**Regra**: não apontar CTA de `index.html` ou `cadastro/index.html` para Whop. `/en` e `/en/cadastro/` POST ` /api/users/register-whop` com `plan_name=Maré` e `period=monthly`. Preço user-facing EN: $69.99/mês. API interna do plano continua `Maré`.
**Status**: ativo

## 2026-08-25 — Pixel Ad Measurement (Convex)
**Contexto**: snippet `am_F9WQQ4mvZaaAy7--` em `aromatic-caribou-889.convex.site`. Page view e page leave são automáticos.
**Regra**: manter o `<script async>` no `<head>` de todas as páginas HTML, logo após o Whop. Não duplicar. Não disparar page view extra.
**Status**: ativo

## 2026-08-24 — Redirect de locale: fora do Brasil vai para /en
**Contexto**: tráfego US caía 100% em `/` e `/cadastro` (PT, Stripe BRL) em vez do funil `/en` (Whop USD).
**Regra**: `js/locale-redirect.js` no `<head>` de `/`, `/cadastro`, `/subscribe`, `/en`, `/en/cadastro`. Brasil (timezone BR, ou UTC+pt-BR) fica no PT; qualquer outro visitante vai para `/en` ou `/en/cadastro`. Query string (`ref`, `fref`, UTM, plan, period) é preservada. Bots não redirecionam. Override: `?lang=pt` / `?lang=en` + `localStorage.blackink_locale`. Não prefixar `/en` em termos/privacidade (não existem em EN). Link de troca precisa do `?lang=` senão o script devolve o usuário ao funil detectado. `html[data-locale-pending]` esconde o body até o script decidir — não remover, senão estrangeiro vê flash da página PT.
**Status**: ativo

## 2026-08-24 — H1 visível, sem stagger
**Contexto**: revelação por linha + `transform` no mesmo nó de `background-clip:text` fazia as linhas sólidas (branco) pintarem antes das linhas com `.grad-hero`.
**Regra**: o H1 nasce visível. Sem `translateY`, sem delay por linha, sem classe `.go` no título. `.ln` / `.ln-i` só para quebra e nowrap.
**Status**: ativo

## 2026-08-24 — Sem workflow de deploy
**Contexto**: hosting passou a ser o próprio GitHub; FTP HostGator e AWS S3 não rodam mais.
**Regra**: não reintroduzir `.github/workflows/deploy.yml` nem `ftp-deploy.yml`.
**Status**: ativo

## 2026-12-23 — Workers Builds precisa de wrangler.jsonc
**Contexto**: Cloudflare passou a exigir arquivo Wrangler. Rebuild em `production` falhou com missing entry-point (sem `main` e sem `assets`).
**Regra**: manter `wrangler.jsonc` na raiz (`name`: `blackink-website`, `assets.directory`: `.`, `not_found_handling`: `404-page`). Não adicionar `main`. Não colocar `account_id`. Nome do Worker no dashboard tem que bater com `name`.
**Status**: ativo

## 2026-08-24 — H1: espaço para descendente, accent sólido, fade único
**Contexto**: `line-height: 0.92` + `background-clip:text` cortava o `g` de page e o `q` de que; a fonte web atrasava o clip e as linhas azuis nasciam depois das brancas.
**Regra**: `.hero-title` usa `line-height: 1.18` e overflow visível. Linhas de destaque no H1 são `color: var(--accent)`, não clip. Entrada é um fade do H1 inteiro, nunca por linha.
**Status**: ativo

## 2026-08-26 — Google Analytics (gtag G-B05EJEJ91F)
**Contexto**: snippet global no `<head>` de index, /en, cadastro, termos, privacidade e 404. `/subscribe` não leva a tag — a página só redireciona.
**Regra**: `gtag('config')` não dispara se `window.__blackinkLocaleRedirecting` estiver setado, senão o hop PT→/en conta pageview duplicado. Não trocar o measurement ID.
**Status**: ativo
