# Sistema Pousada Bem-Estar

## 1. Introdução

Este projeto consiste no desenvolvimento de um sistema para gerenciamento de uma pousada, elaborado como atividade acadêmica com o objetivo de aplicar os conceitos de Programação Orientada a Objetos (POO) utilizando a linguagem Java.

O sistema permite representar as principais operações de uma pousada, envolvendo hóspedes, quartos, reservas e diárias, por meio de classes e relacionamentos.

## 2. Integrantes

- **Erick Tridico do Amaral** — RA: 3024101938
- **Gabriel dos Santos Costa** — RA: 3024102338

## 3. Objetivo da Atividade

O objetivo desta atividade é desenvolver um sistema que represente o funcionamento básico de uma pousada, aplicando os quatro pilares da Programação Orientada a Objetos: abstração, encapsulamento, herança e polimorfismo.

Além disso, busca-se compreender a estruturação de classes, seus atributos, métodos e relacionamentos por meio da modelagem UML.

## 4. Ferramentas e Linguagem Utilizadas

- **Linguagem de programação:** Java
- **Ambiente de desenvolvimento:** Eclipse IDE
- **Criação dos diagramas:** Draw.io

## 5. Desenvolvimento e Estrutura do Sistema

O sistema foi organizado em classes que representam os principais elementos envolvidos no gerenciamento de uma pousada:

- **Hospedes:** classe abstrata que representa as informações e características gerais dos hóspedes.
- **HospedeComum:** representa os hóspedes comuns, herdando características da classe Hospedes.
- **HospedeVIP:** representa os hóspedes VIP, também herdando características da classe Hospedes.
- **Quarto:** representa os quartos disponíveis na pousada, incluindo informações de capacidade e tarifas.
- **Reserva:** responsável pelo gerenciamento das reservas, controlando seus estados e valores.
- **Diaria:** representa as diárias vinculadas a uma reserva, permitindo o cálculo dos valores correspondentes.

## 6. Relacionamentos entre as Classes

O projeto utiliza diferentes tipos de relacionamentos entre as classes:

- **Herança:** ocorre entre a classe abstrata Hospedes e suas subclasses HospedeComum e HospedeVIP.
- **Agregação:** representa o relacionamento entre hóspede e reserva.
- **Composição:** ocorre entre Reserva e Diaria, indicando que as diárias fazem parte da estrutura de uma reserva.
- **Associação:** representa a relação entre Reserva e Quarto.

## 7. Conceitos de Orientação a Objetos Aplicados

Durante o desenvolvimento, foram aplicados os quatro pilares da Programação Orientada a Objetos:

- **Abstração:** utilização da classe abstrata Hospedes e do método abstrato taxaDeServico(), que é implementado de maneira específica pelas subclasses.
- **Encapsulamento:** utilização de atributos privados e métodos públicos para controlar o acesso às informações das classes.
- **Herança:** as classes HospedeComum e HospedeVIP herdam características da classe Hospedes.
- **Polimorfismo:** o método taxaDeServico() apresenta comportamentos diferentes de acordo com o tipo de hóspede.

## 8. Diagramas UML

Foram desenvolvidos cinco diagramas UML para representar a estrutura e o funcionamento do sistema.

### 8.1 Diagrama de Classes

Apresenta as classes do sistema, seus atributos, métodos e relacionamentos. Permite visualizar a estrutura geral do projeto, incluindo herança, associação, agregação e composição.

### 8.2 Diagrama de Casos de Uso

Representa as funcionalidades disponíveis no sistema e a interação do proprietário da pousada com essas funcionalidades, considerando suas responsabilidades administrativas e de recepção.

### 8.3 Diagrama de Sequência

Demonstra a sequência de interações entre o proprietário, o sistema e as classes durante a realização de uma reserva, incluindo a verificação de disponibilidade do quarto e o registro das diárias.

### 8.4 Diagrama de Estados

Representa os possíveis estados de uma reserva durante seu ciclo de vida, desde a solicitação e confirmação até sua finalização ou cancelamento.

### 8.5 Diagrama de Atividades

Apresenta o fluxo de atividades para realizar uma reserva, desde a solicitação inicial até a verificação de disponibilidade e o registro da reserva. Também demonstra o caminho alternativo quando não há quartos disponíveis.

## 9. Implementação em Java

A implementação foi realizada utilizando a linguagem Java no ambiente Eclipse IDE.

As classes foram desenvolvidas de acordo com a modelagem proposta, aplicando os conceitos de orientação a objetos. Também foram incluídas validações para evitar valores negativos em tarifas e diárias, além de métodos responsáveis pelo cálculo dos valores das reservas.

## 10. Conclusão

A atividade permitiu desenvolver conhecimentos sobre Programação Orientada a Objetos e modelagem UML, demonstrando como os conceitos de abstração, encapsulamento, herança e polimorfismo podem ser aplicados na construção de um sistema.

Por meio do desenvolvimento das classes e dos diagramas, foi possível compreender melhor a organização de um projeto em Java e a representação de situações do mundo real por meio da programação.
