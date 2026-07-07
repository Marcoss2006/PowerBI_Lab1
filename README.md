# 📈​PowerBI_Lab1
Este é um laborátorio de microsoft Power BI no qual estou cursando.
O mesmo serve para por em prática os aprendizados que a DataScienceAcademy me proporcionou como
Análise de dados, criação de dashboards e muito mais.

## 📄Probelmas de Negócios

Nosso Dashboard deve responder as perguntas abaixo:
- Pergunta 1 - Qual o valor total vendido?
- Pergunta 2 - Quantas vendas foram realizadas por categoria de produto?
- Pergunta 3 - Quantas vendas foram realizadas por país considerando a prioridade de entrega?
- Pergunta 4 - Qual foi a média de desconto nas vendas por subcategoria de produto?
- Pergunta 5 - Quais países tiveram maior média de valor de venda? Demonstre em um mapa.
 
E nosso Dashboard deve dar ao usuário a possibilidade de filtrar os dados por ano, por segmento e por país.

## 🛠️​Resoluções dos Problemas

- **Pergunta 1:** Para esta usei um visual chamado "cartão", este visual requer apenas uma informação, então ele foi a escolha certa para essa pergunta. As vendas são contadas por cada id_pedido, que seria cada pedido por cliente gerando o que chamamos de vendas.
- **Pergunta 2:** Aqui foi usado um gráfico de pizza, pois requer duas informações da tabela "Vendas" e "Categorias", o gráfico foi escolhido não pela sua simples visualização,
mas também por possuir apenas três categorias, ficando compatível e fácil de leitura.
- **Pergunta 3:** Aqui começa a ficar um pouquinho mais complexo, porém nada complicado, esta pergunta está requerindo 3 informações diferentes "Vendas", "País" e "Prioridade". Neste o visual mais recomendado seria o de barras empilhadas por poder colocar mais de duas informações nela, neste caso, três. No eixo y(em pé) colocamos os paises, no eixo x(deitado) fica o total de vendas e nas legendas colocamos a prioride para enfim podermos fazer a leitura dos dados de vendas por país, de acordo com a prioridade de entrega.
- **Pergunta 4:** Nesta tabela usaremos o visual de barras empilhadas novamente, porém queremos saber qual a média no desconto das vendas por *subcategoria*, veja que neste caso o gráfico de pizza iria ficar muito poluído visualmente pois existem variações de categorias, são 17 subcategorias, totalmente inviável. No eixo y ficam as subcategorias e no eixo x ficam os descontos, o que não queremos, queremos a média. o Power BI já possui a função de calcular a média de qualquer número. Então aplicamos no campo do eixo x (descontos) e pronto ja está feito.
- **Pergunta 5:** Segue-se o mesmo padrão da anterior, porém usando um visaul em mapa, no qual podemos vizulizar cada país e cada média. Aqui tem um pequeno problema, pois se colocarmos assim aparecerá muitas informações no mapa, ficando uma leitura não muito legal. Para resolvermos isso aplicamos um filtro e definimos um valor de acordo com o que foi pedido e diminuirá a quantidade de informações na tela.
- **Ultimo problema:** Para resolvermos isso, usamos um visual de segmentação de listas. Se aplicarmos o filtro para os dados de acordo com o pedido, o dashboard se ajustará de acordo com o que foi selecionado na segmentação.

![DashBoard completo](https://github.com/Marcoss2006/PowerBI_Lab1/blob/main/DashboardLab1.png?raw=true)
