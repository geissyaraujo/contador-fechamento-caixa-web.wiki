Campo | Detalhe
-- | --
Data e Hora do Início: | 06 de novembro de 2025 01:50 AM
Nome do Testador: | [Geissy Araujo]
Módulo: | Aplicação Web
Tamanho da Sessão: | 30 minutos

**Test Charter:**

_Explore_ os fluxos de Login e Contagem de Moedas Ad Hoc

_Com foco_ na Heurística de ELIZABETH TAYLOR (Foco em Aparência, Usabilidade e Carregamento)

_Para validar_ estabilidade e corrigir quebras de usabilidade.

**Notas da Sessão:**
(I) Tentei a criação de um novo usuário utilizando apenas caracteres especiais no campo login (ex: {"login": "!@#$%", "senha": "SenhaValida123"}).
(R) BUG CRÍTICO: O frontend permitiu o cadastro, e o sistema criou o usuário. Isso sugere que o backend (POST /auth/register) não está validando o campo, permitindo o registro de dados inválidos na base. (Defeito formalizado como Bug 014).

**Defeitos**

1. Defeitos:	1. O formulário de Cadastro da Aplicação Web permite a criação de usuários com logins compostos apenas por caracteres especiais (ex: !@#$%). Esta falha se origina na ausência de validação no backend (POST /auth/register) e deve ser corrigida na API para garantir a integridade dos dados e a segurança.

<img width="1359" height="725" alt="image" src="https://github.com/user-attachments/assets/63af7abe-e8d4-4e5a-be1a-b1555a448699" />
