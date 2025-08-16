# 📂 Sistema de Leitura e Escrita de Arquivos em Java

Este projeto foi desenvolvido como parte dos meus estudos em **Java I/O (Input/Output)**.  
O objetivo é demonstrar como manipular arquivos e pastas em Java, utilizando diferentes classes e técnicas para leitura e escrita de dados.

---

## 🚀 Funcionalidades

✔️ Leitura de arquivos `.csv` com a classe **BufferedReader**  
✔️ Escrita em arquivos com **BufferedWriter**  
✔️ Manipulação de diretórios e criação automática de pastas e arquivos  
✔️ Utilização de **try-with-resources** para gerenciamento de recursos  
✔️ Conversão e formatação de dados lidos  
✔️ Criação de um relatório resumo (`summary.csv`) contendo o nome do produto e o valor total (preço x quantidade)

---

## 📖 Conceitos Estudados e Aplicados

- **File** → Representação abstrata de caminhos de arquivos e diretórios  
- **Scanner** → Entrada de dados pelo console  
- **FileReader e BufferedReader** → Leitura de arquivos com eficiência  
- **FileWriter e BufferedWriter** → Escrita de arquivos  
- **try-with-resources** → Boas práticas no fechamento automático de streams  
- **Manipulação de pastas** → Criação de diretórios com `mkdir()`  
- **Criação de arquivos** → Escrita de novos arquivos a partir dos dados processados  

---

## 🛠️ Estrutura do Projeto

📦 src
┣ 📂 application
┃ ┗ 📜 Program.java # Classe principal que executa o sistema
┣ 📂 entities
┃ ┗ 📜 Product.java # Classe que representa o produto

---

## 📂 Exemplo de Funcionamento

1. O usuário informa o caminho de um arquivo CSV de entrada no formato:

TV,1000.00,2
Notebook,4000.00,1
Tablet,1200.00,3


2. O programa cria automaticamente uma pasta `out` e gera um arquivo `summary.csv` com o seguinte resultado:

TV,2000.00
Notebook,4000.00
Tablet,3600.00

3. Mensagem de confirmação no console:

.../out/summary.csv CREATED!

---

## 📌 Tecnologias Utilizadas

- **Java 17** (compatível também com versões anteriores)  
- **Paradigma de Programação Orientada a Objetos (POO)**  
- **API de I/O (java.io)**  

---

## 🎯 Objetivo do Projeto

Este projeto demonstra minha prática em **manipulação de arquivos e diretórios em Java**, habilidades fundamentais para aplicações que envolvem relatórios, importação/exportação de dados e integração com sistemas externos.  

Ele reflete meu aprendizado contínuo em **boas práticas de programação** e **organização de código**.
