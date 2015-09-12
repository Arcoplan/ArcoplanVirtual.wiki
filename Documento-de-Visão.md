# Arcoplan Virtual

# Introdução

## Finalidade
Este documento tem por finalidade analisar, delimitar e reunir as necessidades e funcionalidades de nível superior do ArcoplanVirtual. Bem como, descrever as razões pelas quais o sistema deve ser construido. 

## Escopo
Este documento fonecerá uma visão do ArcoplanVirtual, sistema este que será concebido para auxiliar a amostragem dos produtos da empresa Arcoplan, que atua no ramo de móveis planejados na região do Distrito Federal e entorno.

## Visão Geral
####Este documento está organizado em seções, que estão dispostas da seguinte maneira (Ocultando-se a presente seção):

**Posicionamento** – Esta seção fornece informações acerca das oportunidades de negócios, problema da organização e da sentença de posição do produto.

**Descrição dos Envolvidos e dos Usuários** – Esta seção apresenta uma panorama dos usuários e envolvidos no projeto e do ambiente no qual estes estão inseridos. Além de explicitar quais são suas principais necessidades.

**Visão Geral do Produto** - Esta seção apresenta a perspectiva do produto e também suposições e dependências do mesmo.

**Recursos do Produto** - Nesta seção estão listados os recursos de mais alto nível do produto juntamente com uma breve descrição dos mesmos.

**Restrições** - Esta seção apresenta as restrições de design, restrições externas e as dependências do sistema.

**Outros Requisitos do Produto** - Nesta seção estarão referenciados os artefatos que documentam os demais requisitos do produto.

**Requisitos de Documentação** - Nesta seção será disponibilizado um link para a ajuda On-line do ArcoplanVirtual.

# Posicionamento

## Oportunidade de Negócios

A crescente demanda por móveis planejados tem afetado no fortalecimento do mercado desse seguimento e influenciado no surgimento de cada vez mais estabelecimentos com o intuito de suprir essa demanda. Esse aumento de organizações leva a uma maior concorrência fazendo com que cada empresa tenha que procurar uma forma para se destacar.
Nesse contexto, o Arcoplan Virtual tem como proposta apresentar a Arcoplan e seus produtos através de uma interface amigável e interativa capaz de induzir o cliente a compra de um produto de um produto da empresa.

## Descrição do problema

**O problema de:** dificuldade em expor os produtos para venda.

**Afeta:** cliente e a própria empresa.

**Cujo impacto é:** A não apresentação das informações necessárias para divulgação das características de um produto a venda.

**Uma boa solução seria:** Promover uma maior visibilidade dos produtos disponíveis no catálogo da empresa.

## Sentença de Posição do Produto

**Para:** Arcoplan

**Que:** Deseja apresentar de maneira mais visível ao cliente os produtos que são desenvolvidos, para prover da venda dos mesmos.

**A Arcoplan Virtual:** uma aplicação web.

**que:** Torna possível uma maior visão dos serviços prestados pela Arcoplan.

**Diferente de:** Do atual sistema em produção na organização.

**Nosso produto:** Promove uma maior comunicação com o cliente, para que ele possa solicitar uma visita através da ferramenta e também apresenta os produtos de maneira mais visível ao cliente.

# Descrições dos Envolvidos e Usuários

## Resumo dos Envolvidos

* **Primeiro envolvido**

   **Nome:** Dono da Arcoplan.

   **Descrição:** Dono da Empresa

   **Responsabilidades:** 
  
   * Disponibilizar informações dos produtos disponíveis;
   * Aprovar pedido de visita.

* **Segundo envolvido**

   **Nome:** Desenvolvedores

   **Responsabilidades:** 

   * Desenvolver solução de software;
   * Dar manutenção à aplicação.

## Resumo dos Usuários

**Nome:** Cliente

**Descrição:** Interessado na compra dos produtos disponíveis pela Arcoplan.

**Responsabilidades:** 

  * Solicitar o pedido de uma visita ao dono;
  * Solicitar visita para manutenção.

**Envolvido:** Dono: por receber o pedido de uma visita do cliente.

## Perfis dos Envolvidos

* **Dono da Arcoplan**

   **Representante:** José Cleiton.

   **Descrição:** Pessoa física ao qual possui domínio gerencial e financeiro sobre as aquisições da Arcoplan.

   **Tipo:** Especialista no contexto do negócio.

   **Responsabilidades:**

   * Manter o sistema atualizado, com imagens dos projetos já realizados e montados nos ambientes dos clientes.
   * Responder solicitações de visitas aos clientes.
   * Apresentar possíveis mudanças no contexto do negócio.

   **Envolvimento:** Alto

* **Desenvolvedores**

   **Representante:** Ebenezer Andrade, Omar Junior, Vinicius Bandeira e Matheus Silva

   **Descrição:** Equipe de desenvolvimento, gestão e implantação da aplicação.

   **Tipo:** Estudantes de graduação em Engenharia de Software

   **Responsabilidades:** Responsáveis por desenvolver e dar manutenção à aplicação.

   * Analisar problema
   * Coletar requisitos
   * Gerenciar o projeto
   * Controlar mudanças no projeto
   * Modelar solução
   * Desenvolver solução 
   * Testar solução

   **Envolvimento:** Alto

## Perfis dos Usuários

* **Cliente**

   **Descrição:** Cliente Interessado na aquisição dos serviços de projeto/montagem de um movél planejamento e serviços de manutenção dos moveis que foram desenvolvidos pela Arcoplan.

   **Tipo:** Interessado na compra dos produtos disponíveis pela Arcoplan.

   **Responsabilidades:** Responsáveis por desenvolver e dar manutenção à aplicação.

   * Solicitar uma visita técnica, para equipe da arcoplan possuir insumos para planejar o móvel.
   * Solicitar uma visita de manutenção, para que a equipe da arcoplan possa realizar a manutenção em um movél desenvolvido pela empresa. 
   * Consultar catálogo de projetos já realizados pela Arcoplan.
   * Compartilhar em redes sociais projetos realizados pela Arcoplan.
     * **Ex:** Imagens disponibilizados no site como imagens de cozinhas, escritórios, etc.

   **Envolvimento:** Alto

## Principais Necessidades dos Usuários ou dos Envolvidos

Atualmente o sistema que a Arcoplan possui, não trás uma visão ao cliente dos serviços prestados pela empresa e a comunicação entre cliente e empresa é realizada somente por telefone ou contato por e-mail diretamente ao dono da Arcoplan. Deixando então o sistema atual da empresa praticamente sem uso, pois não consegue atrair de forma o cliente a utiliza-lo. A tabela abaixo descreve as necessidades do cliente, bem como a solução atual e uma solução proposta.

| Necessidade | *Prioridade | Solução Atual | Solução Proposta |
| ------------- |:-------------:| ----- | ----- |
| Apresentar informações dos serviços prestados pela empresa | Alta | Sistema apresenta somente imagens, sem detalhes do projeto (Ex: Custo, descrição) | Promover um ambiente mais interativo, ao qual o usuário poss visualizar as caracteristicas do projeto. |
| Possibilitar que o usuário envie uma solicitação de visita | Média | O sistema atual oferece a possibilidade de fazer um orçamento online que não funciona corretamente. | Prover a funcionalidade de solicitar a visita de um funcionário da empresa à residência do cliente, seja para fazer um orçamento ou para fazer manutenção. |
| Entender visão do cliente a respeito dos produtos da Arcoplan | Baixa | Não possui | Registrar comentários e apresenta-los com a aprovação do administrador. |

 *A prioridade das necessidades se dão a partir da importância relativa das mesmas para os envolvidos no projeto. Podendo ser: Alta, média e baixa.

# Visão Geral do Produto

## Perspectiva do Produto

O site irá auxiliar na divulgação dos produtos e trabalhos realizados pela Arcoplan apresentando o conteúdo através de mídias (imagem, vídeo). A aplicação visa também facilitar o contato inicial entre o cliente e a empresa possibilitando a requisição de uma visita para um possível fechamento de contrato. O ArcoplanVirtual terá seu funcionamento independente de quaisquer aplicações externas.

## Suposições e Dependências

O ArcoplanVirtual necessitará de um servidor web para estar disponível aos usuários. Desta forma, para a utilização da aplicação é necessário que a máquina do cliente contenha um navegador web (browser) compatível como os padrões:

  * HTML;
  * JAVA;
  * TCP/IP;
  * ISDN.

O acesso as funcionalidades do sistema dependerão de uma conexão com a internet.

# Recursos do Produto

A seguir é apresentada uma tabela contendo os principais recursos do ArcoplanVirtual.

| Recurso | Descrição |
| ------------- |:-------------:| -----:|
| Visualização do catálago de produtos | O sistema fornecerá um catálago de produtos que facilitará a visualização por parte do cliente dos produtos fabricados pela empresa. |
| Solicitação de visitas | O sistema disponibizará um mecanismo de solicitação de visitas técnicas ou de manutenção, para que um cliente possa solicitar a visita de um funcionario da empresa para ir até sua residência. |

# Restrições

# Outros Requisitos do Produto

Os requisitos que não refletem funcionalidades do sistema, tais como: usabilidade, confiabilidade, desempenho e suportabilidade se encontram no documento Especificão Suplementar <Hiperlink>.

# Requisitos de Documentação

## Ajuda Online

A ajuda On-line do ArcoplanVirtual estará disponível através do link: <Link_da_ajuda_online>

