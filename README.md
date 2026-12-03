# case-labelpack-sales-analysis

# Entendimento dos dados

- Realizei a inspeção dos arquivos de vendas diárias, da dimensão de clientes, do pipeline em Python existente, do relatório gerado e do fechamento financeiro. Destaco os pontos que geraram impacto nos resultados publicados:
  - Há 31 arquivos no diretório /vendas;
  - Existem 2 arquivos referentes ao dia 15 de outubro (um deles é um reenvio), ambos foram considerados no relatório de vendas;
  - Não há arquivo referente ao dia 31 de outubro, será fundamental recuperar o arquivo deste dia para reprocessar e consolidar as vendas do período;
  - A partir do dia 26 Oct, os valores do status da venda mudaram de UPPER para LOWER case, em decorrência do filtro aplicado no pipeline "FATURADO", as vendas com valores "faturado" não foram consideradas;
  - Foram encontrados 6 clientes duplicados na origem clientes.csv, são clientes que sofreram mudança de região e constatamos que geraram duplicidades ao relacionar com vendas para enriquecer com o atributo "REGIAO" no processamento do relatório.
- Os pontos descritos foram mitigados e as correções aplicadas:
  -  Clientes: Tratamento para manter no resultado apenas 1 registro com a data de atualização mais recente;
  -  Vendas:
     -  Normalização do campo STATUS para todos os valores em UPPERCASE;
     -  Tratamento para manter apenas 1 registro pela chave cliente_id, pedido_id, produto e evitar duplicidade de arquivo "confirmar se devemos considerar o último arquivo enviado para cada dia;
- Comparação do resultado corrigido e diferenças:

| Regiao | Corrigido (A) | Financeiro (B) | Relatorio Vendas (C) | Delta C-B | Delta A-B | Delta C-A |
| --- | --- | --- | --- | --- | --- | --- |
| Centro-Oeste | 1,582,849.10 | 1,665,759.71 | 1,302,828.64 | -362,931.07 |  -82,910.61 | -280,020.46 |
| Nordeste | 2,591,981.27 | 2,591,981.27 | 2,188,821.09 | -403,160.18 | 0.00 | -403,160.18 |
| Norte | 1,301,655.17 | 1,301,655.17 | 1,026,880.88 | -274,774.29 | 0.00 | -274,774.29
| Sudeste | 8,653,010.61 | 8,776,479.92 | 7,563,634.05 | -1,212,845.87 | -123,469.31 | -1,089,376.56 |
| Sul | 4,181,202.13 | 4,258,724.02 | 3,528,544.19 | -730,179.83 | -77,521.89 | -652,657.94 |
| Total | 18,310,698.28 | 18,594,600.09 | 15,610,708.85 | -2,983,891.24 | -283,901.81 | -2,699,989.43 |

- Diagnóstico das diferenças e impacto:

| Descrição | Valor | Diagnóstico |
| --- | --- | --- |
| Delta A-B | -283,901.81 | Incluir o dia 31 Oct de vendas para reprocessar o pipeline e checar se coincide com o financeiro |
| **Delta C-A** | **-2,699,989.43** | |
| Delta C-A | 750,983.59 | Montante duplicado no relatório publicado, causado pelos 2 arquivos enviados do dia 15 Oct |
| Delta C-A | -3,864,656.53 | Vendas faturadas a partir do dia 26 Oct com valor do campo lowercase e desconsiderado no relatório |
| Delta C-A | 413,683.51 | Vendas duplicadas, provocadas pela duplicidade de clientes que sofreram atualização da região |

# Controles e Migração para o Databricks

- Considerar arquitetura medalhão com camadas raw, clean e trusted com dependência, o pipeline dependente só começará após a finalização com sucesso do pipeline associado. Desta forma podemos aproveitar a carga destas origens para alimentar outros fluxos, aplicar niveis de segurança por grupo de acesso, envio de notificação em caso de falha, reprocessamento sem duplicar.
Ideal que os resultados financeiros estejam carregados e atualizados para automatizar as regras de validação de diferenças e envio de alerta em caso de ocorrer desvios:
  - raw: Carregar arquivos brutos de vendas e clientes com timestamp e manter a carga original, manter ao menos 1 semana de carga;
    - Sensor para identificar e alertar no caso da ausência de arquivo;
  - clean: Eliminar duplicidades de acordo a chave do registro único da origem, Tratamento para padronizar nomenclaturas e formatos, normalização dos valores, data de inserção e update. Empilhar e manter histórico:
    - Sensor para valores válidos, valores nulos;
  - trusted: Relacionamento, enriquecimento e empilhamento de fotos mensais:
    - Validação e confronto com o financeiro:
      - Configurar envio dos resultados ao finalizar o job/pipeline. Pode ser por email customizado ou teams, ideal discutir qual melhor formato para modular e padronizar para reaproveitar em outros fluxos que necessitem.

  #Referências:
  https://github.com/mauriciopamplona/case-labelpack-sales-analysis.git 

# Resposta para BU:

Olá, Marina.

Identificamos três problemas que impactaram o relatório de vendas de outubro: duplicidade no reenvio dos arquivos, inconsistência na padronização dos status das vendas e duplicidade de registros na dimensão de clientes.

Aplicamos as correções no processamento e reprocessamos os dados disponíveis. O novo resultado apresenta uma diferença de R$ 283.901,81 em relação ao fechamento financeiro.

Identificamos também a ausência do arquivo de vendas de 31 de outubro, que precisa ser recuperado para completar a consolidação mensal.

Estamos trabalhando na recuperação desse arquivo e na validação final dos valores com o Financeiro. Também propomos controles automatizados para identificar essas inconsistências e evitar que se repitam nos próximos fechamentos.

Nosso objetivo é disponibilizar o relatório validado antes da reunião com a diretoria.