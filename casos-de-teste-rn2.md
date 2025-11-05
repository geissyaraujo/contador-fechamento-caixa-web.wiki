
### 🧪 Caso de Teste #6: Validar o fluxo sequencial completo de contagem e o cálculo final correto

| **ID** | CT-WEB-006 |
| :--- | :--- |
Prioridade | Alta
Rastreabilidade | RN2
Pré-Condições | Usuário Logado

#### Passos

Passo | Ação | Resultados Esperados
-- | -- | --
Passo 1 | Na tela Menu, clicar no botão "Contagem". | O sistema deve exibir a tela de contagem, começando pela denominação R$ 200.
Passo 2 | Informar a quantidade 1 na denominação R$ 200 e clicar em "Confirmar e Próximo". | O sistema deve passar para a próxima denominação R$ 100.
Passo 3 | Repetir o passo 2, informando a quantidade 1 em TODAS as demais denominações. | O sistema deve concluir o ciclo sequencial de contagem.
Passo 4 | Chegar à tela "Contagem Finalizada". | O sistema deve exibir o "Total em dinheiro" com o valor R$ 388,90

#### Pós-Condições

* Quantidade de Notas e Moedas Registradas
* Tela de Contagem Finalizada Exibida
* Valor Total em Dinheiro Exibido Corretamente (R$ 388,90)
