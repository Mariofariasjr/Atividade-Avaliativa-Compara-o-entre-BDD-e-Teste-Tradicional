# Atividade Avaliativa — Comparação entre BDD e Teste Tradicional

## 1. Objetivo

Comparar o mesmo comportamento do sistema utilizando duas abordagens diferentes:

* **BDD (Behavior-Driven Development)**
* **Teste Tradicional**

Para a atividade, foi utilizada a funcionalidade de **Cadastro de Paciente** do projeto.

O comportamento analisado será o cadastro de um paciente utilizando dados válidos.

---

# 2. Cenário BDD

## Feature: Cadastro de Paciente

**Descrição:**

Permitir que o usuário cadastre um novo paciente no sistema utilizando informações válidas.

### Cenário: Cadastrar paciente com dados válidos

**Dado** que o usuário esteja autenticado no sistema
**E** esteja no módulo de Pacientes
**Quando** selecionar a opção de cadastrar um novo paciente
**E** preencher os campos obrigatórios com dados válidos
**E** selecionar a opção de salvar o cadastro
**Então** o sistema deve cadastrar o paciente com sucesso
**E** apresentar uma mensagem de confirmação.

---

# 3. Cenário Tradicional

## Teste: Cadastro de paciente com dados válidos

**Pré-condições:**

* Usuário deve estar autenticado no sistema.
* Usuário deve possuir acesso ao módulo Pacientes.

**Passos:**

1. Acessar o módulo Pacientes.
2. Selecionar a opção de cadastrar novo paciente.
3. Preencher os campos obrigatórios com dados válidos.
4. Clicar no botão Salvar.

**Resultado esperado:**

O sistema deve cadastrar o paciente com sucesso e apresentar uma mensagem de confirmação.

---

# 4. Comparação das abordagens

| Critério    | BDD                                   | Tradicional                             |
| ----------- | ------------------------------------- | --------------------------------------- |
| Estrutura   | Dado, Quando, Então                   | Pré-condições, Passos e Resultado       |
| Linguagem   | Mais próxima da linguagem natural     | Mais técnica e objetiva                 |
| Foco        | Comportamento do sistema              | Execução do teste                       |
| Comunicação | Facilita a comunicação entre as áreas | Mais direcionada à equipe de testes     |
| Manutenção  | Facilita alterações no comportamento  | Pode exigir alterações em vários passos |
| Clareza     | Alta para equipes multidisciplinares  | Alta para execução manual               |

---

# 5. Qual formato é mais fácil de escrever?

Para este exemplo, o **formato tradicional é mais fácil de escrever inicialmente**, principalmente para quem está começando em testes de software.

Isso acontece porque o teste tradicional possui uma estrutura simples:

1. Pré-condições.
2. Passos.
3. Resultado esperado.

Por outro lado, o BDD exige uma organização maior do comportamento utilizando uma estrutura como **Dado, Quando e Então**.

---

# 6. Qual comunica melhor o comportamento?

O **BDD comunica melhor o comportamento do sistema**.

Isso acontece porque o cenário é escrito utilizando uma linguagem próxima da linguagem de negócio. Dessa forma, QA, desenvolvedores, Product Owner e outras pessoas da equipe conseguem entender o que o sistema deve fazer.

Por exemplo:

> **Dado** que o usuário esteja autenticado
> **Quando** realizar o cadastro
> **Então** o paciente deve ser cadastrado com sucesso.

Essa estrutura deixa claro o contexto, a ação e o comportamento esperado.

---

# 7. Qual seria mais fácil de manter?

Para um projeto que possui muitos testes e mudanças frequentes, o **BDD tende a ser mais fácil de manter**.

Os cenários BDD descrevem o comportamento esperado do sistema sem entrar em muitos detalhes de implementação. Quando a interface ou a forma de execução muda, o comportamento do negócio pode continuar sendo o mesmo.

Por exemplo, se o botão "Salvar" mudar de posição ou de nome, o comportamento principal continua sendo:

> O usuário informa dados válidos e o paciente deve ser cadastrado com sucesso.

Isso reduz a necessidade de alterar a descrição do comportamento sempre que pequenos detalhes da interface forem modificados.

---

# 8. Conclusão

As duas abordagens podem ser utilizadas para documentar e executar testes.

O **teste tradicional** é simples, direto e fácil de utilizar, principalmente em testes manuais.

O **BDD**, por sua vez, apresenta uma vantagem na comunicação entre diferentes integrantes da equipe, pois utiliza uma linguagem mais próxima do negócio e descreve claramente o comportamento esperado do sistema.

### Resultado da comparação

* **Mais fácil de escrever inicialmente:** Teste Tradicional.
* **Melhor comunicação do comportamento:** BDD.
* **Mais fácil de manter em projetos com mudanças frequentes:** BDD.

Portanto, para projetos que utilizam colaboração entre QA, desenvolvimento e negócio, o **BDD pode ser uma abordagem mais eficiente para descrever e manter os comportamentos esperados do sistema**.
