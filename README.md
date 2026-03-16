# Projeto de Certificação 2 - Dados dos Atletas

## 📌 Sobre o Projeto
Este projeto foi desenvolvido como parte da certificação do curso **DEVstart**. O objetivo é criar uma aplicação em JavaScript capaz de receber informações de um atleta, calcular parâmetros específicos (como categoria, IMC e média de notas) e exibir esses resultados de forma organizada.

A solução utiliza **Programação Orientada a Objetos (POO)** para estruturar os dados e a lógica através de uma classe chamada `Atleta`.

## ⚙️ Funcionalidades
A aplicação recebe:
- Nome, idade, peso, altura e cinco notas de jurados.

A aplicação calcula e retorna:
- **Categoria:** Definida com base na idade (Infantil, Juvenil, Intermediário ou Adulto).
- **IMC:** Cálculo do Índice de Massa Corporal.
- **Média Válida:** Cálculo da média das notas, descartando a maior e a menor pontuação (regra de ginástica artística).

## 🚀 Como Executar
1. Certifica-te de que tens o [Node.js](https://nodejs.org/) instalado.
2. Faz o download do arquivo `dados-atletas.js`.
3. Abre o terminal na pasta do arquivo e executa:
   ```bash
   node dados-atletas.js
