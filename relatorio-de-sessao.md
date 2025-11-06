Campo | Detalhe
-- | --
Data e Hora do Início: | 06 de novembro de 2025 01:50 AM
Nome do Testador: | [Geissy Araujo]
Módulo: | Aplicação Web
Tamanho da Sessão: | 30 minutos

**Test Charter:**

_Explore_ os fluxos de Login e Contagem de Moedas Ad Hoc

_Com foco_ em Aparência, Usabilidade e Carregamento

_Para validar_ estabilidade e corrigir quebras de usabilidade.

**Notas da Sessão:**
(I)	Completei o fluxo de cadastro de usuário, o usuário foi redirecionado para a página de login, mas não apareceu nenhuma mensagem de sucesso.

(R)	RISCO DE USABILIDADE/FEEDBACK: Após o cadastro, o sistema redireciona o usuário diretamente para a tela de Login. A ausência de uma mensagem de confirmação de sucesso pode gerar dúvidas no usuário sobre se a ação foi concluída.
 
(I)	Simulei o fluxo de contagem de notas/moedas. Inseri a quantidade 10 para R$ 200,00, cliquei em "Confirmar e Próximo" e comecei a inserir a inserir as quantidades para a nota de R$ 100,00, no entanto, percebi que se eu quisesse voltar para editar a quantidade das notas, não era possível.

(R)	RISCO DE USABILIDADE/FLUXO: Percebi que se eu errasse o valor não haveria um botão simples de "Voltar" ou "Anterior" para corrigir o dado. Isso forçaria o usuário a cancelar a contagem e recomeçar. 

(I) | Finalizei a simulação de contagem e cheguei à tela de Revisão, onde verifiquei que não existe nenhum botão para confirmar saldo e/ou finalizar a sessão.

(R) | RISCO DE FLUXO DE NEGÓCIO: Após revisar os valores, não há um botão explícito para o usuário confirmar o cálculo e finalizar a sessão de contagem. A ausência desse botão de confirmação compromete a integridade do fluxo de trabalho e pode deixar o registro em um estado "inacabado". 