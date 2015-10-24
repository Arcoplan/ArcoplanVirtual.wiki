# 1. Introdução

Esse Documento tem como foco, trazer diagramas de sequência de Sistema, que é um
conjunto de operações de um cenário de um caso de uso, dos principais casos de uso e bem como
retratar a interface publica do sistema considerando o sistema como um todo uma classe
“sistema”.

# 2. US01 - MANTER CATÁLOGO DE PRODUTOS

## 2.1. Diagramas de Sequência de Sistema

### 2.1.1. Fluxo Principal

![US01 - Fluxo Principal](http://imgur.com/CEhf5Ex "US01 - Fluxo Principal")

### 2.1.1.1. Descrição das operações

### 2.1.1.1.1. selecionaOpcaoCriarProduto

###### Pré-condições:

* O Administrador deve estar autenticado.

###### Pós-condições:

* Não se aplica.

### 2.1.1.1.2. informaDadosProduto

###### Pré-condições:

* O Administrador deve ter selecionado a opção de
criar produto.

###### Pós-condições:

* Não se aplica.

### 2.1.1.1.3. finalizaCriacao

###### Pré-condições:

* Todos os campos devem ter sido preenchidos
corretamente.

###### Pós-condições:

* Um objeto Produto é criado.

### 2.1.2. Fluxo Alternativo 01

![US01 - Fluxo Alternativo 1](http://imgur.com/MTDeiD7 "US01 - Fluxo Alternativo 1")

### 2.1.2.1. Descrição das operações

### 2.1.2.1.1. selecionaOpcaoAlterarProduto

###### Pré-condições:

* O Administrador deve estar autenticado

###### Pós-condições:

* Não se aplica

### 2.1.2.1.2. selecionaProduto

###### Pré-condições:

* O Administrador deve ter selecionado a opção ou Alterar, ou Excluir ou visualizar.

###### Pós-condições:

* É movido para sua pagina de contexto dependendo da opção escolhida previamente.

### 2.1.2.1.3. alteraDados

###### Pré-condições:

* Deve ter escolhido um produto válido.

###### Pós-condições:

* Não se aplica.

### 2.1.2.1.4. finalizaEdicao

###### Pré-condições:

* Dados Editados devem ser válidos.

###### Pós-condições:

* O Produto escolhido tem seus dados editados salvos.

### 2.1.3. Fluxo Alternativo 02

![US01 - Fluxo Alternativo 2](http://imgur.com/NxFsgxT "US01 - Fluxo Alternativo 2")

### 2.1.3.1. Descrição das operações

### 2.1.3.1.1. selecionaOpcaoExclusaoProduto

###### Pré-condições:

* O Administrador deve estar autenticado.

###### Pós-condições:

* Não se aplica.

### 2.1.3.1.2. selecionaProduto

###### Pré-condições:

* O Administrador deve ter selecionado a opção ou Alterar, ou Excluir ou visualizar.

###### Pós-condições:

* É movido para sua pagina de contexto dependendo da opção escolhida previamente.

### 2.1.3.1.3. selecionaOpcaoConfirmacao

###### Pré-condições:

* Deve ter selecionado um objeto válido.

###### Pós-condições:

* O produto escolhido é excluído.

### 2.1.4. Fluxo Alternativo 03

![US01 - Fluxo Alternativo 3](http://imgur.com/mRN6LPF "US01 - Fluxo Alternativo 3")

### 2.1.4.1. Descrição das operações

### 2.1.4.1.1. selecionaOpcaoVisualizarProdutos

* O Administrador deve estar autenticado.

###### Pós-condições:

* Não se aplica

### 2.1.4.1.2. selecionaProduto

###### Pré-condições:

* O Administrador deve ter selecionado a opção ou Alterar, ou Excluir ou visualizar.

###### Pós-condições:

* É movido para sua pagina de contexto dependendo da opção escolhida previamente.