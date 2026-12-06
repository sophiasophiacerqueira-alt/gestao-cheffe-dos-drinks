# Gestão Cheffe dos Drinks

App web de gestão da **Cheffe dos Drinks** — bartenders profissionais no Litoral Norte de SP ([@cheffedosdrinks](https://www.instagram.com/cheffedosdrinks/)).

## O que o app faz

- **Início** — próximo evento, números do mês, faturamento, lista do que comprar e pagamentos a receber.
- **Agenda** — eventos com cliente, data, cidade, status (orçamento, confirmado, realizado, cancelado) e pagamento.
- **Cardápio** — os drinks da casa com a receita por dose, que o app usa para calcular os insumos.
- **Estoque** — preço e quantidade de cada insumo e lista de compras para os próximos 7, 14 ou 30 dias.
- **Fotos** — galeria do bar montado nos eventos.

Cálculo dos drinks: adultos que bebem × horas de bar × drinks por pessoa por hora, divididos entre os drinks escolhidos, com 10% de margem na compra.

## Como abrir

É um site estático (HTML, CSS e JavaScript num arquivo só). Abra o `index.html` num navegador
ou sirva a pasta com qualquer servidor estático. Fora do Claude, os dados ficam salvos no próprio
navegador (localStorage).

## Estrutura

```
index.html      app completo
favicon.svg     ícone da aba (logo da Cheffe)
exemplos.json   eventos e estoque de exemplo para testar
fotos/g/        fotos grandes
fotos/p/        miniaturas
```
