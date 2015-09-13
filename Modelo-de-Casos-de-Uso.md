# Introdução

O modelo de casos de uso é um modelo das funções pretendidas do sistema e seu ambiente, e serve como um contrato estabelecido entre o cliente e os desenvolvedores. O modelo de casos de uso é usado como fonte de informações essencial para atividades de análise, design e teste.

# Identificação dos Atores

| Ator    | Nome do Ator     | Descrição do Autor |
| ------- | ---------------- | ------------------ |
| Ator 01 | Administrador    | O Administrador é o reponsável por gerenciar o conteúdo da aplicação. |
| Ator 02 | Cliente          | O Cliente é o responsável por acessar o conteúdo da aplicação e realizar solicitações de visitas técnicas e de manutenção |

# Identificação dos Casos de Uso

| ID | UC |
| ------------- | ------------- |
| UC01 | Manter catálogo |
| UC02 | Visualizar Catálogo de serviços |
| UC03 | Solicitar visita técnica |
| UC04 | Solicitar visita de manutenção |
| UC05 | Compartilhar produto |
| UC06 | Registrar comentário |
| UC07 | Disponibilizar comentário do cliente |

# Diagrama de Casos de Uso

![Use Case Diagram](http://i.imgur.com/mrZAfXf.png)

# Especificação dos casos de uso

## UC01 - MANTER CATÁLOGO DE PRODUTOS

* **Descrição:** Esse caso de uso é destinado ao administrador da aplicação que poderá desfrutar de criar, atualizar, visualizar e excluir o catálogo de produtos.

* **Ator principal:** Ator 01.

* **Fluxo de Eventos**

  * **Fluxo Principal:** Este caso de uso é iniciado quando o Administrador escolhe a opção de gerenciar catálogo.

      Nesta página haverão as seguintes opções:
        * Cadastrar novo produto 
        * Alterar Produto [FA01]
        * Excluir Produto [FA02]
        * Ver lista de Produtos [FA03]

  1. O Administrador seleciona a opção: Cadastrar novo produto.
  2. O sistema solicita o preenchimento dos dados do produto. [RN01]
  3. O Administrador preenche os dados do produto.
  4. O sistema faz validação dos preenchidos. [FE01]
  5. O Administrador solicita a confimação do cadastro do produto.
  6. O sistema apresenta uma mensagem de confirmação do cadastro.
  7. O caso de uso é encerrado. 

  * **Fluxos alternativos:**
    
    * **[FA01] Alterar produto**
  
      1. O Administrador seleciona a opção: Alterar um produto.
      2. O sistema exibe uma lista com todos os produtos disponíveis.
      3. O Administrador seleciona o produto que deseja alterar.
      4. O sistema exibe o formulário do produto preenchido.
      5. O Administrador realiza as alterações desejadas e solicita a confirmação da(s) alteração(oẽs).
      6. O sistema apresenta uma mensagem de confirmação da alteração.
      7. O caso de uso é encerrado.

    * **[FA02] Excluir produto**

      1. O Administrador seleciona a opção: Excluir um produto.
      2. O sistema exibe uma lista com todos os produtos disponíveis.
      3. O Administrador seleciona o produto que deseja excluir.
      4. O sistema solicita confirmação para a exclusão.
      5. O administrador confirma a solicitação da exclusão.
      6. O sistema exibe uma mensagem confirmando a exclusão do produto.
      7. O caso de uso é encerrado.

    * **[FA03] Ver lista de produtos**

      1. O Administrador seleciona a opção: Ver a lista de produtos.
      2. O sistema exibe uma lista com todos os produto disponíveis.
      3. O Administrador, ao clicar em um produto, poderá alterar ou excluir um produto. [FA01][FA02]
      4. O caso de uso é encerrado.

# Regras de Negócio

  * **[RN01] Validação de Dados do Produto**

  A Tabela a seguir apresenta os dados do produto que devem ser validados.

| Nome do Campo | Formato | Obrigatoriedade |
|:------------- |:------------- | :----- |
| Código | Uma sequência de 4 dígitos (0000) | Sim |
| Tipo | Texto com, no máximo, 10 caracteres | Sim |
| Nome | Texto com, no máximo, 30 caracteres | Sim |
| Descrição | Texto com, no máximo, 255 caractere | Sim |

# Fluxo de Excecão

**[FE01]** Validação de dados No passo 4 do fluxo principal, é verificado pelo sistema que um ou mais campos não foram validados (no formato e/ou obrigatoriedade de preenchimento). O sistema exibe uma mensagem informando o ocorrido ao Administrador e retorna ao passo 2 do fluxo principal.

# Condições prévias

  * **Realizar Login**

  É necessário que o usuário esteja logado na aplicação para poder manter questões.

  * **O usuário deve ser administrador**

  Além de estar logado, o usuário deve ter permissão de administrador para manter questões no sistema.

# Condições posteriores

As modificações devem ser persistidas no Banco de Dados. Para mostrar o sucesso ao usuário o sistema apresenta uma mensagem informando o sucesso da operação.