
### 🧪 Caso de Teste #7: Validar que as funcionalidades de Revisão, Edição e Recálculo do Total em dinheiro estão funcionando corretamente
| **ID** | CT-WEB-007 |
| :--- | :--- |
| **Prioridade** | Alta |
| **Rastreabilidade** | RN3 |
| **Pré-Condições** | Usuário Logado | Uma Contagem Finalizada

#### Passos

Passo | Ação | Resultados Esperados
-- | -- | --
Passo 1 | Na tela "Contagem Finalizada" (R$ Total 388,90), clicar no botão "Revisar Contagem". | O sistema deve exibir a tabela de Revisão com todas as denominações e as quantidades originais (todas 1)
Passo 2 | Localizar a denominação R$ 100 e alterar a Quantidade de 1 para 2 | Deve ser possível alterar a quantidade de notas/moedas
Passo 3 | Clicar no botão "Recalcular Total". | O valor "Total em dinheiro" exibido deve ser R$ 488,90.

#### Pós-Condições

* Tela de Contagem Finalizada Exibida
* Valor Total em Dinheiro Revisado Exibido Corretamente R$ 488,90 
