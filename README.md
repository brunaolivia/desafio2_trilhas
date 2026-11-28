# Análise de Vendas — Loja de Roupas Online

## Integrante(s)
* Bruna Oliveira de Moraes

## Estrutura do Repositório
* `dados/loja_roupas_online.csv`: base de dados original, sem alterações.
* `dados/loja_roupas_online_tratado.csv`: base de dados após o tratamento.
* `desafio2_trilhas.ipynb`: notebook executado e comentado com limpeza, análise descritiva, visualizações e teste de hipótese.
* `README.md`: resumo do projeto, perguntas investigadas e conclusões.

## Perguntas Investigadas
1. **Canal de vendas:** qual canal de venda concentrou mais pedidos durante o período analisado?
2. **Valor por cidade:** quais cidades fizeram os pedidos com maior valor?
3. **Impacto do cupom (Teste de hipótese):** pedidos com cupom têm valor total diferente dos pedidos sem cupom?

## Principais Conclusões
* **Instagram lidera o volume:** o Instagram concentrou a maior parcela dos pedidos (**181 pedidos**, ou **43,1%** do total), superando Site e WhatsApp.
* **Volume total por cidade:** **Paço do Lumiar** apresentou os maiores valores por pedido (mediana de **R$ 185,17** e média de **R$ 186,52**), enquanto **São Luís** liderou o faturamento total (**R$ 44.539,22**) por concentrar o maior volume de compras (259 pedidos).
* **Diferença associada ao cupom:** pedidos com cupom tiveram valor mediano de **R$ 180,2** (média de **R$ 192,3**) contra **R$ 164,3** (média de **R$ 167,8**) nos pedidos sem cupom, com diferença estatisticamente significativa no teste de hipótese (`valor-p = 0,02 < 0,05`).

## Recomendação Prática
Concentrar o esforço principal de divulgação no **Instagram**, utilizar cupons de forma direcionada (como metas de valor mínimo de pedido) para estimular compras de maior valor e estruturar ações comerciais voltadas tanto para a cidade de **São Luís** quanto para  a cidade de **Paço do Lumiar**.
