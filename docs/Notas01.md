*Conclusões*
customer_id - não pode ser feature
IDs são únicos

610 clientes
6000 e búes compras
não exitem customer_ids em falta

*Preciso Alterar*
Valores negativos
Eliminar linhas que estão todas nulas
Retirar das colunas as funções do excel e os textos a mais
Passar datas de string para data format
 Colunas que deveriam ser sp int mas sao floats:
- N_Detalhes
- invoice_count_current_purchase
- prior_purchase_count
- purchase_count_30d:
- purchase_count_90d:
- purchase_count_180d
- purchase_count_365d
- days_since_previous_purchase
- customer_tenure_days
- repeat_purchase_90d

*Perguntas*
What happens if rows from the same customer land in both your training and validation folds?
O que é o random_noise?