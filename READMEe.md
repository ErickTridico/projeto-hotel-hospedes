# 🏨 Sistema Pousada Bem-Estar

## 1. Introdução

Esta atividade acadêmica consiste na modelagem e implementação de um sistema para a **Pousada Bem-Estar**, aplicando os conceitos de **Programação Orientada a Objetos (POO)** estudados em aula. O trabalho envolve a identificação das principais classes do sistema, seus relacionamentos e a representação de seu funcionamento por meio de diagramas UML, além da implementação das classes em Java.

## 2. Integrantes

- **Erick Tridico do Amaral** — RA: 3024101938
- **Gabriel dos Santos Costa** — RA: 3024102338

## 3. Objetivo da Atividade

O objetivo é aplicar, de forma prática, os conceitos de orientação a objetos na construção de um modelo para representar algumas das atividades de uma pousada, como o gerenciamento de hóspedes, quartos, reservas e diárias.

## 4. Ferramentas e Linguagem Utilizadas

- **Java:** linguagem utilizada na implementação das classes.
- **Eclipse IDE:** ambiente utilizado para desenvolver e executar o código Java.
- **Draw.io:** ferramenta utilizada para elaborar os diagramas UML.

## 5. Estrutura do Sistema

O modelo é composto pelas seguintes classes:

- **`Hospedes`:** representa a estrutura comum dos hóspedes e foi definida como classe abstrata.
- **`HospedeComum`** e **`HospedeVIP`:** representam tipos específicos de hóspedes e herdam características da classe `Hospedes`.
- **`Reserva`:** representa uma reserva realizada na pousada, reunindo informações como status e datas de entrada e saída.
- **`Quarto`:** armazena informações como número, capacidade e valor da diária.
- **`Diaria`:** representa as diárias vinculadas à reserva e trabalha com seus valores e datas.

## 6. Relacionamentos entre as Classes

O modelo utiliza diferentes tipos de relacionamentos da Orientação a Objetos:

- **Herança:** ocorre entre `Hospedes` e suas especializações (`HospedeComum` e `HospedeVIP`), permitindo que as classes filhas reutilizem características da classe base.
- **Agregação (◇):** representa a relação entre hóspede e reserva, indicando que um hóspede pode estar relacionado às suas reservas.
- **Composição (◆):** ocorre entre `Reserva` e `Diaria`, indicando que as diárias fazem parte da reserva.
- **Associação:** relaciona `Reserva` e `Quarto`, representando o quarto vinculado à reserva.

## 7. Conceitos de Orientação a Objetos Aplicados

A atividade contempla os quatro pilares fundamentais da POO:

1. **Abstração:** a classe `Hospedes` foi definida como abstrata e possui o método abstrato `taxaDeServico()`, implementado pelas classes filhas.
2. **Encapsulamento:** os atributos das classes são definidos como `private`, com acesso controlado por métodos públicos, como os *getters*.
3. **Herança:** `HospedeComum` e `HospedeVIP` herdam a estrutura da classe `Hospedes`.
4. **Polimorfismo:** o método `taxaDeServico()` apresenta comportamentos diferentes de acordo com o tipo de hóspede.

## 8. Diagramas UML

Foram elaborados cinco diagramas UML para representar diferentes aspectos do sistema:

### 7.1. Diagrama de Classes

Apresenta a estrutura do sistema, suas classes, atributos, métodos e relacionamentos. Também permite visualizar a aplicação de herança, associação, agregação e composição.

### 7.2. Diagrama de Casos de Uso

Representa as funcionalidades do sistema e a interação do proprietário com elas, incluindo o gerenciamento de hóspedes, quartos, reservas e diárias.

### 7.3. Diagrama de Sequência

Demonstra a ordem das interações durante a realização de uma reserva. O processo envolve a solicitação, a verificação da disponibilidade do quarto e, quando disponível, a confirmação da reserva e o registro das diárias.

### 7.4. Diagrama de Estados

Representa as possíveis situações de uma reserva ao longo de seu ciclo de vida, desde o estado inicial até a confirmação, o período de hospedagem e a finalização. Também contempla a possibilidade de cancelamento.

### 7.5. Diagrama de Atividades

Apresenta o fluxo do processo de realização de uma reserva, desde a solicitação inicial até a verificação da disponibilidade e o registro da reserva e das diárias. Também representa caminhos alternativos, como a indisponibilidade do quarto.

## 9. Implementação em Java

Após a elaboração do modelo, as classes foram implementadas em Java utilizando o Eclipse IDE.

- A classe **`Quarto`** gerencia informações de capacidade e tarifas.
- A classe **`Diaria`** trabalha com os valores e as datas das diárias.
- A classe **`Reserva`** controla o ciclo de vida da reserva e calcula o valor total.
- Foram incluídas validações para evitar valores negativos em diárias e quartos.

## 10. Conclusão

A realização desta atividade permitiu praticar os conceitos de Programação Orientada a Objetos, desde a identificação e organização das classes até a aplicação de seus relacionamentos e pilares. A elaboração dos diagramas UML também contribuiu para compreender e representar visualmente a estrutura e o funcionamento do sistema antes e durante sua implementação em Java.
