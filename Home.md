# Plano de Teste- Projeto de automação

**Miguel Fernandes Rita**

## 1 Introdução

Este documento descreve os requisitos a testar, os  tipos de testes definidos para cada iteração, os recursos de hardware e software a serem empregados e o cronograma dos testes ao longo do projeto. O que vai ser testado é a app "Sauce Labs Sample App" versão para Android, o site "https://www.saucedemo.com" e a API "https://jsonplaceholder.typicode.com/".



## 2 Requisitos a Testar


Casos de uso do Mobile:

Identificador do caso de uso | Nome do caso de uso
-----------------------------|---------------------
id1                       |       Login na aplicação
id2                       |       Compras na aplicação

Casos de uso Web:

Identificador do caso de uso | Nome do caso de uso
-----------------------------|---------------------
id3                       |       Login no site
id4                       |       Compras no site

Casos de uso API:

Identificador do caso de uso | Nome do caso de uso
-----------------------------|---------------------
id5                       |       Teste do method GET
id6                       |       Teste do method POST
id7                       |       Teste do method Put
id8                       |       Teste do method DELETE

### 2.1 Use case id1 (Login na aplicação) 

#### 2.1.1 - Login com credenciais válidas

<br/>
<table>
    <tr>
        <th>
            Objetivo
        </th>
        <th colspan="4">
            Fazer login com as credenciais válidas
        </th>
    </tr>
    <tr>
        <th>
            Técnica:
        </th>
        <th colspan="4">
            Automática
        </th>
    </tr>
    <tr>
        <th>
            Estágio do teste
        </th>
        <th colspan="4">
            Sistema 
        </th>
    </tr>
    <tr>
        <th>
            Abordagem do teste
        </th>
        <th colspan="4">
            Caixa preta
        </th>
    </tr>
    <tr>
        <th>
            Responsável
        </th>
        <th colspan="4">
            Miguel Rita
        </th>
    </tr>
</table>
<br/>

[Mobile-image-1](https://drive.google.com/file/d/1-womW0HY57VXUA-o9ma8s41oELZXKytb/view?usp=sharing)

#### 2.1.2 - Login com credenciais invalidas e validação da mensagem de erro

<br/>
<table>
    <tr>
        <th>
            Objetivo
        </th>
        <th colspan="4">
            Fazer login com credenciais invalidas e validação da mensagem de erro
        </th>
    </tr>
    <tr>
        <th>
            Técnica:
        </th>
        <th colspan="4">
            Automática
        </th>
    </tr>
    <tr>
        <th>
            Estágio do teste
        </th>
        <th colspan="4">
            Sistema 
        </th>
    </tr>
    <tr>
        <th>
            Abordagem do teste
        </th>
        <th colspan="4">
            Caixa preta
        </th>
    </tr>
    <tr>
        <th>
            Responsável
        </th>
        <th colspan="4">
            Miguel Rita
        </th>
    </tr>
</table>
<br/>

### 2.2 Use Case id2 (Compras na aplicação)

#### 2.2.1 - Adicionar produtos ao carrinho e verificar se está correto

<br/>
<table>
    <tr>
        <th>
            Objetivo
        </th>
        <th colspan="4">
            Adicionar produtos ao carrinho e verificar se está correto
        </th>
    </tr>
    <tr>
        <th>
            Técnica:
        </th>
        <th colspan="4">
            Automática
        </th>
    </tr>
    <tr>
        <th>
            Estágio do teste
        </th>
        <th colspan="4">
            Sistema 
        </th>
    </tr>
    <tr>
        <th>
            Abordagem do teste
        </th>
        <th colspan="4">
            Caixa preta
        </th>
    </tr>
    <tr>
        <th>
            Responsável
        </th>
        <th colspan="4">
            Miguel Rita
        </th>
    </tr>
</table>
<br/>

#### 2.2.2 - Finalizar uma compra até ao passo de review

<br/>
<table>
    <tr>
        <th>
            Objetivo
        </th>
        <th colspan="4">
            Finalizar uma compra até ao passo de review
        </th>
    </tr>
    <tr>
        <th>
            Técnica:
        </th>
        <th colspan="4">
            Automática
        </th>
    </tr>
    <tr>
        <th>
            Estágio do teste
        </th>
        <th colspan="4">
            Sistema 
        </th>
    </tr>
    <tr>
        <th>
            Abordagem do teste
        </th>
        <th colspan="4">
            Caixa preta
        </th>
    </tr>
    <tr>
        <th>
            Responsável
        </th>
        <th colspan="4">
            Miguel Rita
        </th>
    </tr>
</table>
<br/>

[mobile-teste-2](https://drive.google.com/file/d/1BIRTCIF79QM1cZuFATulgRIKJmC841fG/view?usp=sharing)

### 2.3 Use Case id3 (Login no site)

#### 2.3.1 - Login com usuário padrão e senha correta

<br/>
<table>
    <tr>
        <th>
            Objetivo
        </th>
        <th colspan="4">
            Login com usuário padrão e senha correta
        </th>
    </tr>
    <tr>
        <th>
            Técnica:
        </th>
        <th colspan="4">
            Automática
        </th>
    </tr>
    <tr>
        <th>
            Estágio do teste
        </th>
        <th colspan="4">
            Sistema 
        </th>
    </tr>
    <tr>
        <th>
            Abordagem do teste
        </th>
        <th colspan="4">
            Caixa preta
        </th>
    </tr>
    <tr>
        <th>
            Responsável
        </th>
        <th colspan="4">
            Miguel Rita
        </th>
    </tr>
</table>
<br/>

### 2.4 Use Case id4 (Compras no site)

#### 2.4.1 - Adicionar dois itens ao carrinho e validar o total

<br/>
<table>
    <tr>
        <th>
            Objetivo
        </th>
        <th colspan="4">
            Adicionar dois itens ao carrinho e validar o total
        </th>
    </tr>
    <tr>
        <th>
            Técnica:
        </th>
        <th colspan="4">
            Automática
        </th>
    </tr>
    <tr>
        <th>
            Estágio do teste
        </th>
        <th colspan="4">
            Sistema 
        </th>
    </tr>
    <tr>
        <th>
            Abordagem do teste
        </th>
        <th colspan="4">
            Caixa preta
        </th>
    </tr>
    <tr>
        <th>
            Responsável
        </th>
        <th colspan="4">
            Miguel Rita
        </th>
    </tr>
</table>
<br/>

#### 2.4.2 - Remover um item do carrinho e validar atualização

<br/>
<table>
    <tr>
        <th>
            Objetivo
        </th>
        <th colspan="4">
            Remover um item do carrinho e validar atualização
        </th>
    </tr>
    <tr>
        <th>
            Técnica:
        </th>
        <th colspan="4">
            Automática
        </th>
    </tr>
    <tr>
        <th>
            Estágio do teste
        </th>
        <th colspan="4">
            Sistema 
        </th>
    </tr>
    <tr>
        <th>
            Abordagem do teste
        </th>
        <th colspan="4">
            Caixa preta
        </th>
    </tr>
    <tr>
        <th>
            Responsável
        </th>
        <th colspan="4">
            Miguel Rita
        </th>
    </tr>
</table>
<br/>

#### 2.4.3 - Finalizar pedido até à tela de confirmação

<br/>
<table>
    <tr>
        <th>
            Objetivo
        </th>
        <th colspan="4">
            Finalizar pedido até à tela de confirmação
        </th>
    </tr>
    <tr>
        <th>
            Técnica:
        </th>
        <th colspan="4">
            Automática
        </th>
    </tr>
    <tr>
        <th>
            Estágio do teste
        </th>
        <th colspan="4">
            Sistema 
        </th>
    </tr>
    <tr>
        <th>
            Abordagem do teste
        </th>
        <th colspan="4">
            Caixa preta
        </th>
    </tr>
    <tr>
        <th>
            Responsável
        </th>
        <th colspan="4">
            Miguel Rita
        </th>
    </tr>
</table>
<br/>

[Web-test](https://drive.google.com/file/d/1yv-t3IeJXFXdYdcstryWnuPwPDIX6isO/view?usp=sharing)

### 2.5 Use Case id5 (Teste do method GET)

#### 2.5.1 - GET /post e validar que retorna 100 posts

<br/>
<table>
    <tr>
        <th>
            Objetivo
        </th>
        <th colspan="4">
            GET /post e validar que retorna 100 posts
        </th>
    </tr>
    <tr>
        <th>
            Técnica:
        </th>
        <th colspan="4">
            Automática
        </th>
    </tr>
    <tr>
        <th>
            Estágio do teste
        </th>
        <th colspan="4">
            Integração 
        </th>
    </tr>
    <tr>
        <th>
            Abordagem do teste
        </th>
        <th colspan="4">
            Caixa preta
        </th>
    </tr>
    <tr>
        <th>
            Responsável
        </th>
        <th colspan="4">
            Miguel Rita
        </th>
    </tr>
</table>
<br/>

#### 2.5.2 - GET /posts/1 e validar o titulo

<br/>
<table>
    <tr>
        <th>
            Objetivo
        </th>
        <th colspan="4">
            GET /posts/1 e validar o titulo
        </th>
    </tr>
    <tr>
        <th>
            Técnica:
        </th>
        <th colspan="4">
            Automática
        </th>
    </tr>
    <tr>
        <th>
            Estágio do teste
        </th>
        <th colspan="4">
            Integração 
        </th>
    </tr>
    <tr>
        <th>
            Abordagem do teste
        </th>
        <th colspan="4">
            Caixa preta
        </th>
    </tr>
    <tr>
        <th>
            Responsável
        </th>
        <th colspan="4">
            Miguel Rita
        </th>
    </tr>
</table>
<br/>

### 2.6 Use Case id6 (Teste do method POST)

#### 2.6.1 - POST /posts criando um novo post e validar o retorno do id

<br/>
<table>
    <tr>
        <th>
            Objetivo
        </th>
        <th colspan="4">
            POST /posts criando um novo post e validar o retorno do id
        </th>
    </tr>
    <tr>
        <th>
            Técnica:
        </th>
        <th colspan="4">
            Automática
        </th>
    </tr>
    <tr>
        <th>
            Estágio do teste
        </th>
        <th colspan="4">
            Integração
        </th>
    </tr>
    <tr>
        <th>
            Abordagem do teste
        </th>
        <th colspan="4">
            Caixa preta
        </th>
    </tr>
    <tr>
        <th>
            Responsável
        </th>
        <th colspan="4">
            Miguel Rita
        </th>
    </tr>
</table>
<br/>

### 2.7 Use Case id7 (Teste do method PUT)

#### 2.4.1 - PUT /posts/1 atualizando o conteudo e validando a resposta

<br/>
<table>
    <tr>
        <th>
            Objetivo
        </th>
        <th colspan="4">
            PUT /posts/1 atualizando o conteudo e validando a resposta
        </th>
    </tr>
    <tr>
        <th>
            Técnica:
        </th>
        <th colspan="4">
            Automática
        </th>
    </tr>
    <tr>
        <th>
            Estágio do teste
        </th>
        <th colspan="4">
            Integração
        </th>
    </tr>
    <tr>
        <th>
            Abordagem do teste
        </th>
        <th colspan="4">
            Caixa preta
        </th>
    </tr>
    <tr>
        <th>
            Responsável
        </th>
        <th colspan="4">
            Miguel Rita
        </th>
    </tr>
</table>
<br/>

### 2.8 Use Case id4 (Compras no site)

#### 2.8.1 - DELETE /posts/1 e validar o status code

<br/>
<table>
    <tr>
        <th>
            Objetivo
        </th>
        <th colspan="4">
            DELETE /posts/1 e validar o status code
        </th>
    </tr>
    <tr>
        <th>
            Técnica:
        </th>
        <th colspan="4">
            Automática
        </th>
    </tr>
    <tr>
        <th>
            Estágio do teste
        </th>
        <th colspan="4">
            Sistema 
        </th>
    </tr>
    <tr>
        <th>
            Abordagem do teste
        </th>
        <th colspan="4">
            Caixa preta
        </th>
    </tr>
    <tr>
        <th>
            Responsável
        </th>
        <th colspan="4">
            Miguel Rita
        </th>
    </tr>
</table>
<br/>

[API-test](https://drive.google.com/file/d/1DGHWO5nGpY_dIy0IW9dHxz87kcMTGjcL/view?usp=sharing)

## 3 Tipos de teste
### 3.1- Testes funcionais

- Use case id1 (Login na aplicação);
- Use case id2 (Compras na aplicação);
- Use case id3 (Login no site);
- Use case id4 (Compras no site);

### 3.2- Testes de integração

- Use case id5 (Teste do method GET);
- Use case id6 (Teste do method POST);
- Use case id7 (Teste do method PUT);
- Use case id8 (Teste do method DELETE);


## 4 Recursos


### 4.1 - Ambiente de teste - Software e Hardware

Os testes foram executados num ambiente de desenvolvimento e validação com as seguintes caracteríscas:
    Hardware:
    - Equipamento: MacbBook Pro(2021)
    - Processador: Chip Apple M1 Pro
    - Memória RAM: 16GB
    - Armazenamento: 512GB HD
    Sistema Operativo:
    -macOs Sequoia Versão 15.4.1
    Browsers utilizados para o testes web:
    - Google Chrome versão 136.0.7103.114
    Emulador para os testes Android:
    - Android Emulator via Android Studio
    - Dispositivo Virtual: Pixel9
    - Sistema Android: 15.0

### 4.2 - Ferramenta de teste

As seguintes ferramentas foram utilizadas para a execução dos testes:
    - IDE: InteLLiJ IDEA - para desenvolvimento e execução dos testes automatizados;
    - Framework: BDD com Java e Cucumber - escrita e automatação de testes baseados em cenários Gherkin
  
Testes Mobile para Android:
    - Appium Inspector: utilizado para a inspeção da interface e seus elementos da aplicação mobile em teste.
    - Android Emulator: execução dos testes num ambiente simulado
Teste Web:
    - Google Chrome: browser principal para os testes automatizados;
Testes de API:
    - Postman: para execução validação e verificação de chamadas a serviços RESTfull e consequente análise de respostas



## 5 - Cronograma

Tipo de teste      | data de início | data de fim | Responsável
-------------------|---------|----------------|-----------------
Planear os testes     | 24/04/2025        | 24/04/2025      | Miguel Rita
Escrita dos use cases      | 02/05/2025         | 08/05/2025     | Miguel Rita
Implementação dos testes  | 08/05/2025        | 15/05/2025     | Miguel Rita
Execução dos testes   | 08/05/2025        | 15/05/2025     | Miguel Rita
avaliação dos testes     | 15/05/2025             | 16/05/2025          | Miguel Rita
