# Gestão Cheffe dos Drinks

App web de gestão da **Cheffe dos Drinks** — bartenders profissionais no Litoral Norte de SP ([@cheffedosdrinks](https://www.instagram.com/cheffedosdrinks/)).

## O que o app faz

- **Início** — próximo evento, números do mês, faturamento, lista do que comprar, pagamentos a receber e a equipe.
- **Agenda** — eventos com cliente, data, cidade, status (orçamento, confirmado, realizado, cancelado) e pagamento. Cada evento é bar com bartender e drinks ou aluguel de balcão.
- **Cardápio** — drinks com e sem álcool, com a receita por dose que o app usa para calcular os insumos. Dá para cadastrar drinks novos.
- **Estoque** — preço e quantidade de cada insumo e lista de compras para os próximos 7, 14 ou 30 dias.
- **Fotos** — galeria do bar montado nos eventos.

Cálculo dos drinks: adultos que bebem × horas de bar × drinks por pessoa por hora, divididos entre os drinks com álcool escolhidos. As pessoas sem álcool entram do mesmo jeito nos drinks sem álcool. Na compra entra 10% de margem.

## Como abrir

É um site estático (HTML, CSS e JavaScript num arquivo só). Abra o `index.html` num navegador
ou sirva a pasta com qualquer servidor estático. Fora do Claude, os dados ficam salvos no próprio
navegador (localStorage). Use o botão Baixar backup, no Início, para guardar uma cópia dos dados, e Restaurar backup para trazer de volta.

## Estrutura

```
index.html      app completo
favicon.svg     ícone da aba (logo da Cheffe)
manifest.webmanifest e icone-*.png   app na Tela de Início do celular
exemplos.json   eventos e estoque de exemplo para testar
fotos/g/        fotos grandes
fotos/p/        miniaturas
```
