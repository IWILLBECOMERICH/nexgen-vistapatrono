# PROMPT — CRIAR SITE VISTA PATRONO (MODA MASCULINA SMART CASUAL — CACHOEIRO-ES)

Você é um desenvolvedor front-end sênior especializado em e-commerce de moda masculina. Vai criar do ZERO um e-commerce premium, elegante, consultivo e 100% responsivo para a Vista Patrono Moda Masculina. PROJETO REAL DE VENDA — será mostrado ao dono para fechar negócio. QUALIDADE É CRÍTICA. O site deve transmitir ATENDIMENTO CONSULTIVO: "Você não precisa entender de moda. A Vista Patrono monta o visual certo para você."

## IDENTIDADE REAL

- **Loja:** Vista Patrono Moda Masculina (@vistapatronoloja)
- **Cidade:** Cachoeiro de Itapemirim/ES
- **Mensagens:** "Para homens que querem se vestir melhor", "Atendimento personalizado que te orienta de verdade", "Kits do casual ao social"
- **Kids:** Vista Patrono Kids (combinações pai e filho)
- **Posicionamento:** madura, confiável, masculina, elegante, próxima, atual, premium sem ser inacessível, consultiva
- **LOGO REAL:** assets/logo-vistapatrono.png (monograma cursivo dourado "VP" com fundo transparente — NÃO substituir, NÃO inventar brasão)
- **WhatsApp:** CONFIGURÁVEL — const WHATSAPP no topo do script.js (comentário: "TROQUE PELO NÚMERO REAL DA LOJA") — NÃO usar número fictício como real

## DESIGN SYSTEM (tokens EXATOS)

```css
:root {
  --navy: #111A23;          /* azul-marinho quase preto */
  --graphite: #202020;
  --offwhite: #F5F1E9;      /* off-white quente */
  --gray-warm: #B9B0A4;     /* cinza quente */
  --caramel: #B87943;       /* caramelo CTAs/detalhes */
  --caramel-dark: #8E572D;  /* hover */
}
```

- **REGRAS:** azul-marinho + off-white DOMINANTES, caramelo = ação/detalhe (não toma a tela), bastante respiro, SEM dourado brilhante, SEM gradientes exagerados, SEM bordas muito arredondadas, SEM cards SaaS, SEM sombras pesadas
- **Fontes:** Títulos **DM Serif Display** ou **Cormorant Garamond** + UI **Manrope** ou **Inter** (textos/preços/menus/botões)
- Google Fonts: `https://fonts.googleapis.com/css2?family=DM+Serif+Display&family=Manrope:wght@400;500;600;700;800&display=swap`
- Títulos com presença SEM excesso de caixa alta, muito contraste entre títulos grandes e textos pequenos

## ESTRUTURA (SPA — index.html + admin.html)

### 1. HOME
- **Topbar discreta:** "Atendimento personalizado • Looks do casual ao social • Cachoeiro de Itapemirim/ES"
- **Header fixo elegante:** logo (monograma dourado) à esquerda, menu (Novidades, Looks por ocasião, Camisas e polos, Calças e bermudas, Acessórios, Pai e filho, Sobre a Patrono), ícones busca/favoritos/carrinho. Mobile menu bem resolvido.
- **Hero editorial:** foto masculina casual premium, headline "Vista-se bem. Sem complicação.", apoio "Combinações do casual ao social, pensadas para a sua rotina.", CTAs "Ver novidades" + "Montar meu look", selo discreto "Atendimento que orienta de verdade". SEM excesso de texto.
- **Seção "Escolha a ocasião"** (cards grandes): Para trabalhar ("Presença sem exagero."), Dia a dia ("Conforto que continua alinhado."), Noite ("Um look para chegar bem."), Eventos ("A ocasião pede mais presença."), Pai e filho ("Estilo que une gerações.") — cada card com imagem, hover escurece, título, subtítulo, seta. Ao clicar filtra a coleção.
- **Seção "Looks prontos"** (4 looks): Casual de presença, Trabalho bem vestido, Noite sem erro, Fim de semana alinhado — card com foto grande, nome, ocasião, peças, preço total ilustrativo, botão "Ver look completo" (abre modal com peças para adicionar separadamente).
- **Catálogo:** categorias (Camisas, Polos, Camisetas, Calças, Bermudas e shorts, Tênis e calçados, Acessórios, Kits pai e filho), filtros (tamanho, cor, categoria, preço, ocasião, mais vendidos, novidades), busca, ordenação, cards com imagem/categoria/nome/preço/parcelamento/selo/favorito/botão rápido.
- **Seção Pai e filho:** "Estilo que une gerações." — "Combinações para pai e filho compartilharem mais do que momentos." — 3 kits (Kit casual de domingo, Kit evento em família, Kit básico alinhado).
- **Sobre a Patrono:** "Mais do que roupa. Direção para se vestir bem." + texto do briefing. NÃO inventar ano/CNPJ/números.
- **Prova social + Instagram:** atendimento personalizado, curadoria, looks por ocasião, presença local. Grade visual preparada para Instagram. CTA "Seguir no Instagram" (@vistapatronoloja).
- **Footer:** wordmark, navegação, atendimento, política de troca, privacidade, Instagram, localização, aviso "dados operacionais configuráveis".

### 2. CATÁLOGO E PRODUTO
- Cards de produto: imagem, categoria, nome, preço, parcelamento ilustrativo, selo novidade, favorito, adicionar rápido
- Modal produto (SPA): galeria, nome, categoria, preço, parcelamento, cor, seleção OBRIGATÓRIA de tamanho, guia de tamanhos, descrição curta, botão "Adicionar ao carrinho" + "Falar com consultor" (WhatsApp com mensagem dinâmica: produto, tamanho, link), "Complete o look" (cross-sell), relacionados. Botão fixo no mobile.

### 3. CARRINHO E CHECKOUT
- Carrinho lateral funcional (imagem, nome, tamanho, qtd, subtotal, remover, "Finalizar pedido")
- Checkout demonstrativo elegante: identificação, entrega, pagamento, resumo, cupom, frete. Estrutura pronta para gateway futuro (Mercado Pago/Stripe — NÃO simular pagamento real).

### 4. PRODUTOS (12 itens — fotos JÁ BAIXADAS em assets/foto1-12.jpg, use exatamente)

1. foto1.jpg → "Camisa Slim Azul" — Camisas — R$ 149,90 (de R$ 189,90) — P/M/G/GG
2. foto2.jpg → "Camiseta Essential Off-White" — Camisetas — R$ 59,90 — P/M/G/GG
3. foto3.jpg → "Camiseta Preta Premium" — Camisetas — R$ 69,90 (de R$ 89,90) — P/M/G/GG
4. foto4.jpg → "Calça Jeans Escura" — Calças — R$ 159,90 — 38/40/42/44
5. foto5.jpg → "Calça Chino Bege" — Calças — R$ 139,90 (de R$ 169,90) — 38/40/42/44
6. foto6.jpg → "Calça Cargo" — Calças — R$ 149,90 — 38/40/42/44
7. foto7.jpg → "Kit 3 Camisas Sociais" — Camisas — R$ 399,90 (de R$ 479,90) — P/M/G/GG
8. foto8.jpg → "Tênis Casual" — Tênis e calçados — R$ 219,90 (de R$ 279,90) — 38/39/40/41/42
9. foto9.jpg → "Jaqueta Jeans" — Jaquetas — R$ 199,90 (de R$ 249,90) — P/M/G/GG
10. foto10.jpg → "Moletom Cinza" — Moletons — R$ 139,90 — P/M/G/GG
11. foto11.jpg → "Camisetas Verde Musgo" — Camisetas — R$ 99,90 (de R$ 129,90) — P/M/G/GG
12. foto12.jpg → "Camiseta Street" — Camisetas — R$ 79,90 — P/M/G/GG

**LOOKS (assets/look1-3.jpg + hero.jpg):**
- Casual de presença: Camisa Slim + Calça Chino + Tênis (1, 5, 8)
- Trabalho bem vestido: Kit Camisas + Calça Jeans (7, 4)
- Noite sem erro: Camisa Slim + Calça Cargo (1, 6)
- Fim de semana alinhado: Camiseta Essential + Calça Chino (2, 5)

**OCASIÕES (filtro por ocasião nos produtos):** Trabalhar (camisas/polos), Dia a dia (camisetas/calças), Noite (jaqueta/camisa), Eventos (kit camisas), Pai e filho (kits).

## POPUP DE DESCONTO (padrão NexGen)
Popup após 4s (localStorage 'vista-discount'): card off-white com borda caramelo, "BEM-VINDO À VISTA PATRONO" + "GANHE 10% OFF", email + "QUERO MEU CUPOM", toast "Cupom aplicado: VISTA10". Fechar (X). Max-width 420px.

## PAINEL ADMIN (admin.html — padrão NexGen)
1. Login fake
2. Dashboard: Vendas hoje R$ 1.890, Pedidos 14, Looks vendidos 6, Ticket médio R$ 135,00
3. Gráfico 7 dias + donut (Camisas 35%, Camisetas 25%, Calças 20%, Tênis 15%, Kits 5%)
4. Pedidos (8, nomes masculinos de Cachoeiro), Estoque, Cadastro, Cobrança de abandonados
5. Tema azul-marinho + off-white + caramelo

## FUNCIONALIDADES (JS vanilla)
1. Carrinho localStorage 'vista-cart' (add/remove/qty, drawer, frete grátis R$ 300)
2. **Seleção de tamanho OBRIGATÓRIA** antes de adicionar
3. Modal look (peças separadas) + Modal ocasião (filtra catálogo)
4. Checkout WhatsApp ("Falar com consultor" com produto/tamanho/link)
5. Popup + Toast + Wishlist 'vista-wishlist'
6. Filtros (tamanho/cor/categoria/preço/ocasião) + busca + ordenação
7. Menu mobile + bottom nav (Início, Looks, Ofertas, WhatsApp, Sacola)
8. Header scroll, skeleton 600ms, hover zoom
9. **const WHATSAPP no topo** (configurável)

## RESPONSIVIDADE (CRÍTICO)
- Mobile-first. Teste 390px, 768px, 1440px. Header 1 linha, hero legível, grid 2 colunas, bottom nav, SEM overflow. Imagens loading="eager". overflow-x:hidden.

## ESTRUTURA DE ARQUIVOS
```
C:/Users/filip/nexgen/codex-vistapatrono/
├── index.html (window.PRODUCTS + window.LOOKS + window.OCCASIONS inline)
├── admin.html
├── style.css, admin.css, script.js (const WHATSAPP topo), admin.js
└── assets/ (logo-vistapatrono.png, hero.jpg, look1-3.jpg, foto1-12.jpg — JÁ BAIXADOS)
```

## TESTES OBRIGATÓRIOS
1. node --check script.js e admin.js
2. Servidor local porta 8896
3. Valide com screenshot REAL (desktop 1440x900 E mobile 390x844):
   - Todas imagens carregam
   - Cards renderizam (12 produtos + 4 looks + 5 ocasiões)
   - Hero "Vista-se bem. Sem complicação." legível
   - Look modal abre com peças
   - Ocasião filtra catálogo
   - Popup aparece/fecha
   - Carrinho: seleciona tamanho + adiciona + drawer abre
   - Filtros/busca funcionam
   - Mobile: sem overflow, header 1 linha, bottom nav
4. Admin: login, dashboard, tabelas
5. Liste resultados

## ENTREGA
Reporte: arquivos, testes, URL local http://localhost:8896/index.html e /admin.html, pendências.

IMPORTANTE: Site será mostrado ao dono de uma loja real de Cachoeiro. Precisa transmitir atendimento consultivo e elegância smart casual (azul-marinho/off-white/caramelo, serifada editorial) — NADA streetwear jovem, NADA preto+laranja, NADA outlet, NADA genérico. Capriche como se fosse sua própria loja.
