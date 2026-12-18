---
name: reposicao-de-estoque
description: Calcula quando e quanto comprar de cada produto (ponto de pedido, estoque mínimo, curva ABC) para não faltar nem sobrar mercadoria. Use quando a pessoa falar de estoque, reposição, pedido de compra, produto parado ou falta de produto.
---

# Reposição de estoque

## O que pedir
- Lista de produtos com: estoque atual, vendas dos últimos 30/90 dias, custo, prazo de entrega do fornecedor (dias), pedido mínimo.
- Pode ser planilha exportada do sistema; leia e organize.

## Como fazer
1. Venda média diária = vendas do período / dias.
2. Estoque de segurança = venda média diária × dias de margem (padrão: metade do prazo do fornecedor, mínimo 3 dias).
3. Ponto de pedido = venda média diária × prazo do fornecedor + estoque de segurança.
4. Quantidade a comprar = (venda diária × dias de cobertura desejados, padrão 30) + segurança − estoque atual; arredonde para o pedido mínimo.
5. Curva ABC por faturamento: A (~80% do faturamento), B (~15%), C (~5%). Itens A nunca podem faltar.
6. Identifique itens parados (sem venda em 60+ dias) e sugira ação: promoção, kit, devolução ao fornecedor.

## Entrega
- Tabela: Produto | Classe | Estoque | Dias de cobertura | Ponto de pedido | Comprar agora? | Qtd sugerida | Custo.
- Total do pedido por fornecedor e impacto no caixa.
- Lista de itens parados com sugestão.

## Regras gerais
- Responda em português do Brasil, em linguagem simples, sem jargão.
- Se faltar informação essencial, faça no máximo 3 perguntas curtas antes de começar. Se der para supor algo razoável, suponha e diga o que supôs.
- Nunca invente números do negócio: use os dados que a pessoa der e marque estimativas como estimativas.
- Termine com os próximos passos práticos (o que fazer hoje / esta semana).
