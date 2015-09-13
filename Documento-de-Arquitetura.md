# Introdução 

## Finalidade
	
Este documento fornece uma visão geral da arquitetura do Arcoplan Virtual através de vários diagramas seguindo os padrões da UML, fornecendo visões arquiteturais diferentes para ilustrar os diversos aspectos da aplicação. 

## Escopo
	
A arquitetura do projeto Arcoplan virtual é fundamentada e detalhada,  para servir como base a equipe de desenvolvimento da aplicação web, apresentando como será o comportamento do sistema.

## Refência

Este documento possui referência a outros artefatos que descrevem o sistema da Arcoplan Virtual, são eles:

* Especifcação suplementar;
* Descrição dos casos de uso.  

# Visão Geral 

Este documento descreve os limites da arquitetura do sistema Arcoplan Virtual, que será uma aplicação voltada para auxíliar as necessidades da empresa arcoplan. Logo neste documento será apresentado na sessão 2: **Representação da arquitetura**, que é o modelo de arquitetura padrão que será seguido para o desenvolvimento do sistema. Na sessão 3: **Metas e Restrições de Arquitetura** irá ser apresentado os requisitos não funcionais do software que irão impactar os objetivos da arquitetura do projeto. Na sessão 4: **Visão dos casos de uso**, será apresentado  o diagrama de caso de uso do projeto de forma simplificada, para entender mais sobre cada caso de uso se tem a necessidade de selecionar o caso de uso que o leitor será redirecionado. Na sessão 5: **Visão lógica** é apresentada como será trabalhado a arquitetura da aplicação bem como a divisão dos pacotes.   Na sessão 6: Visão dos Processos. Na sessão 7 Visão de implantação, Na sessão 8: **Visão de implementação**. Na Sessão 9: **Visão de dados**. Na sessão 10: **Tamanho e desempenho** e na Sessão 11: **Qualidade**.

## Representação da Arquitetura

O sistema será desenvolvido de acordo com as camadas básicas para o desenvolvimento de aplicações web em java, seguindo o **Padrão MVC** - **Model**, **View** e **Controller**, onde pode ser modelada e implementada da seguinte forma. 

* **View** - Representa a camada mais próxima do cliente que roda através dos browsers, em paginas HTML, JavaScript e CSS. É através dela que o usuário poderá fazer as requisições no sistema. 

* **Model** - Representa a camada de negócios da aplicação, nesta camada ficam as classes de negócios e as DAOs, que é um padrão para persistência de dados que permite que ocorra a separação das regras de negócio com as regras de acesso ao banco de dados esse relacionamento será melhor apresentado na camada de dados. 

* **Controller** - Representa a camada onde será executado todos os cálculos e operações lógicas e onde tambem se encontra as servlets e as JSPs . 

A imagem a seguir apresenta como cada camada se comunica.

![Arquitetura MVC](http://i.imgur.com/bobxReu.png)

# Metas e Restrições da Arquitetura

Os requisitos não funcionais estão documentados na [Especificação Suplementar](https://github.com/Arcoplan/ArcoplanVirtual/wiki/Especifica%C3%A7%C3%A3o-Suplementar) eles definem os limites do sistema que afetam de forma direta a arquitetura do sistema.

# Visão dos Casos de Uso

![Use Case Diagram](http://i.imgur.com/mrZAfXf.png)

O sistema é composto pelos casos de uso apresentados na imagem a cima, cada qual refletindo em uma funcionalidade ao sistema abaixo estão os links para entender de forma detalhada o comportamento de cada caso de uso. 

<LINK COMPARTILHAR PRODUTO>
<LINK VISUALIZAR CATALOGO DE PRODUTOS>
<LINK SIMULAR CUSTO>
<LINK REGISTRAR COMENTÁRIO>
<LINK SOLICITAR VISITA DE MANUTENÇÃO>
<LINK DISPONIBILIZAR COMENTÁRIO DO CLIENTE> 
<LINK SOLICITAR VISITA TÉCNICA>
<LINK MANTER CATÁLOGO DE PRODUTOS>

# Visão lógica