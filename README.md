<img width="1491" height="992" alt="foto TCC 1" src="https://github.com/user-attachments/assets/fde40f8c-d54a-4aa9-803a-9e21680607a0" />


<img width="1547" height="985" alt="FOTO TCC 2" src="https://github.com/user-attachments/assets/f4a9d0b4-1354-47c3-9635-2b5f6cdf68c9" />


# Sistema de Gestão Escolar (Módulo I) - TCC

Este projeto é um sistema de gerenciamento escolar baseado em console, desenvolvido como parte de um Trabalho de Conclusão de Curso (TCC) para consolidar conceitos fundamentais da linguagem Java.

## 🚀 Funcionalidades

O sistema permite a gestão de três pilares principais de uma instituição de ensino:

* **Gestão de Alunos:** Cadastro de dados pessoais, notas e cálculo automático de média e situação final (Aprovação/Reprovação).
* **Gestão de Professores:** Cadastro de docentes com especialidade e salário.
* **Gestão de Disciplinas:** Criação de matérias vinculando um professor responsável e uma lista de alunos matriculados.
* **Relatório Geral:** Exibição detalhada de todas as disciplinas, professores responsáveis e o status de cada aluno vinculado.

## 🛠️ Conceitos de POO Aplicados

Para o desenvolvimento, foram aplicados os pilares da Programação Orientada a Objetos:

1.  **Abstração:** Uso da classe abstrata `Pessoa` como base.
2.  **Herança:** As classes `Aluno` e `Professor` herdam atributos de `Pessoa`.
3.  **Encapsulamento:** Todos os atributos são privados (`private`), acessados via métodos `get` e `set`.
4.  **Associação:** Relacionamento entre classes (ex: `Disciplina` possui um `Professor` e uma lista de `Alunos`).
5.  **Polimorfismo:** Sobrescrita de métodos (`@Override`), como o `exibirDados()`.

## 💻 Tecnologias Utilizadas

* **Linguagem:** Java (JDK 21+)
* **IDE:** IntelliJ IDEA
* **Entrada de Dados:** `java.util.Scanner`
* **Coleções:** `java.util.ArrayList`


