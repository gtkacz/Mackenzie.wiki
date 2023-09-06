```mermaid
graph TD;
  A[Síndico] -->|Informa Dados| B((Administradora S/A));
  A -->|Entrega notas fiscais| B;
  B -->|Emite boleto de cobrança| I;
  B -->|Emite carta de cobrança| I;
  B -->|Emite holleriths e cheques| J;
  B -->|Envia relatório de despesas e receitas| A;
  B -->|Envia boleto| I[Condôminos];
  I -->|Entrega pagamento| L[Banco];
  I -->|Entrega pagamento| B;
  B -->|Entrega recibo de pagamento| I;
  L -->|Envia extrado de pagamentos| B;
  B -->|Envia carta| I;
  J[Funcionário] -->|Assina hollerith| B;
```