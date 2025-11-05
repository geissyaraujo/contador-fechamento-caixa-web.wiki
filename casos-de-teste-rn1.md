### 🧪 Caso de Teste #1: Validar que não é possível acessar o sistema sem usuário cadastrado
| **ID** | CT-WEB-001 |
| :--- | :--- |
| **Prioridade** | Alta |
| **Rastreabilidade** | RN1 |
| **Pré-Condições** | - |

#### Passos

Passo | Ação | Resultados Esperados
-- | -- | --
Passo 1 | Acessar a página web do Controle de Caixa. | A tela de "Controle de Caixa" com campos "Login" e "Senha" deve ser exibida.
Passo 2 | Preencher o campo Login com username não cadastrado. | O Username deve ser preenchido corretamente no campo correspondente.
Passo 3 | Preencher a Senha. Exemplo: 123456. | A Senha deve ser preenchida corretamente no campo correspondente.
Passo 4 | Clicar no Botão Entrar. | O usuário não deverá ter acesso ao Menu Principal e uma mensagem de erro (ex: "Usuário ou senha inválidos") deve ser exibida.

#### Pós-Condições

* Usuário não-logado
* Mensagem “Credenciais Inválidas”

### 🧪 Caso de Teste #2: Validar que é possível cadastrar um novo usuário

| **ID** | CT-WEB-002 |
| :--- | :--- |
| **Prioridade** | Alta |
| **Rastreabilidade** | RN1 |
| **Pré-Condições** | - |

#### Passos

Passo | Ação | Resultados Esperados
-- | -- | --
Passo 1 | Acessar a página web do Controle de Caixa. | A tela de "Controle de Caixa" com campos "Login" e "Senha" deve ser exibida.
Passo 2 | Clicar em "Cadastrar-se". | Ser redirecionado para a tela de cadastro (formulário de registro).
Passo 3 | Inserir um Login (username) válido. Exemplo: axel.araujo. | O Login (Username) deve ser preenchido corretamente no campo correspondente.
Passo 4 | Preencher a Senha. Exemplo: 123456. | A Senha deve ser preenchida corretamente no campo correspondente.
Passo 5 | Clicar no Botão "Cadastrar". | O usuário deve ser redirecionado para a página de login e uma mensagem de sucesso (ex: "Usuário cadastrado com sucesso!") deve ser exibida.

#### Pós-Condições

* Usuário cadastrado

### 🧪 Caso de Teste #3: Validar que não é possível cadastrar um usuário já existente no sistema.

| **ID** | CT-WEB-003 |
| :--- | :--- |
Prioridade | Alta
Rastreabilidade | RN1 (Regra de Negócio 1)
Pré-Condições | Um usuário (axel.araujo) deve estar previamente cadastrado no sistema.

#### Passos

Passo | Ação | Resultados Esperados
-- | -- | --
Passo 1 | Acessar a página web do Controle de Caixa. | A tela de "Controle de Caixa" com campos "Login" e "Senha" deve ser exibida.
Passo 2 | Clicar em "Cadastrar-se". | Ser redirecionado para a tela de cadastro.
Passo 3 | Inserir um Login (username) já existente. Exemplo: axel.araujo. | O Login (Username) deve ser preenchido corretamente no campo correspondente.
Passo 4 | Preencher a Senha. Exemplo: 123456. | A Senha deve ser preenchida corretamente no campo correspondente.
Passo 5 | Clicar no Botão "Cadastrar". | O usuário não deve ser redirecionado para a página de login.

#### Pós-Condições

* Usuário não cadastrado
* Mensagem "Usuário já existe"

### 🧪 Caso de Teste #4: Validar que o usuário não consegue realizar cadastro sem inserir os campos obrigatórios.

| **ID** | CT-WEB-004 |
| :--- | :--- |
Prioridade | Alta
Rastreabilidade | RN1 (Regra de Negócio 1)
Pré-Condições | -

#### Passos

Passo | Ação | Resultados Esperados
-- | -- | --
Passo 1 | Acessar a página web do Controle de Caixa. | A tela de "Controle de Caixa" com campos "Login" e "Senha" deve ser exibida.
Passo 2 | Clicar em "Cadastrar-se". | Ser redirecionado para a tela de cadastro (formulário de registro).
Passo 3 | Deixar o campo Login (username) em branco. | Deve ser exibida a mensagem de erro: "Preencha este campo" (ou mensagem de validação similar).
Passo 4 | Deixar o campo Senha em branco. | Deve ser exibida a mensagem de erro: "Preencha este campo" (ou mensagem de validação similar).
Passo 5 | Clicar no Botão "Cadastrar". | O sistema NÃO permite concluir a ação sem preencher os campos obrigatórios.

#### Pós-Condições

* Usuário não cadastrado

### 🧪 Caso de Teste #5: Validar que o usuário cadastrado consegue acessar o sistema

| **ID** | CT-WEB-005 |
| :--- | :--- |
Prioridade | Alta
Rastreabilidade | RN1 (Regra de Negócio 1)
Pré-Condições | Usuário Cadastrado

#### Passos

Passo | Ação | Resultados Esperados
-- | -- | --
Passo 1 | Acessar a página web do Controle de Caixa. | A tela de "Controle de Caixa" com campos "Login" e "Senha" deve ser exibida.
Passo 2 | Digitar Login (username) cadastrado. | Deve ser possível preencher o campo de login.
Passo 3 | Digitar Senha cadastrada. | Deve ser possível preencher o campo de senha.
Passo 4 | Clicar no Botão "Entrar". | O usuário deverá ser redirecionado para a página do Menu

#### Pós-Condições

* Usuário Logado
* Tela de Menu Exibida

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
