# 📝 Board Project - Java + Gradle + MySQL  

![Java](https://img.shields.io/badge/Java-17-blue?logo=java&logoColor=white)  
![Gradle](https://img.shields.io/badge/Gradle-7.0-green?logo=gradle&logoColor=white)  
![MySQL](https://img.shields.io/badge/MySQL-Database-orange?logo=mysql&logoColor=white)  
![Build](https://img.shields.io/github/actions/workflow/status/seu-usuario/seu-repo/gradle.yml?label=Build&logo=github)  
![License](https://img.shields.io/badge/license-MIT-lightgrey)  

---

## 📖 Sobre o Projeto  

Este projeto foi desenvolvido como parte de um **desafio da [Dio.me](https://www.dio.me/)**, com o objetivo de criar um **Board (quadro de tarefas)** utilizando:  

- **Java 17** para implementação orientada a objetos  
- **Gradle** como gerenciador de dependências e automação de build  
- **MySQL** como banco de dados relacional para persistência das informações  

O sistema permite criar, listar e gerenciar tarefas em um board, reforçando conceitos de **persistência de dados, organização de camadas e boas práticas de desenvolvimento backend**.  

---

## 🚀 Tecnologias Utilizadas  

- ☕ **Java 17**  
- 🛠 **Gradle**  
- 🗄 **MySQL**  
- 🏗 **JDBC / JPA (opcional, dependendo da sua implementação)**  

---

## ▶️ Como Executar  

1. **Clone o repositório:**  
   ```bash
   git clone https://github.com/seu-usuario/board-java.git
   cd board-java
   ```
2.  Configure o banco MySQL:
```bash
CREATE DATABASE board_db;
CREATE USER 'board_user'@'localhost' IDENTIFIED BY 'sua_senha';
GRANT ALL PRIVILEGES ON board_db.* TO 'board_user'@'localhost';
FLUSH PRIVILEGES;
```
3. Atualize as credenciais no application.properties ou no código:
```bash
spring.datasource.url=jdbc:mysql://localhost:3306/board_db
spring.datasource.username=board_user
spring.datasource.password=sua_senha
```
4. Execute o projeto com Gradle:
```bash
./gradlew bootRun
```
## 📂 Estrutura do Projeto
```bash
📦 board-java
 ┣ 📂 src
 ┃ ┣ 📂 main
 ┃ ┃ ┣ 📂 java/com/dio/board
 ┃ ┃ ┣ 📂 resources
 ┃ ┃ ┗ ┗ application.properties
 ┃ ┗ 📂 test
 ┣ build.gradle
 ┣ settings.gradle
 ┗ README.md
```
## 🏆 Desafio Dio.me

Este projeto faz parte de um desafio prático da Dio.me, com o objetivo de aplicar conhecimentos em:

Java + POO

Integração com banco de dados MySQL

Uso do Gradle

Criação de aplicações completas e bem estruturadas

## 📜 Licença

Este projeto está licenciado sob a licença MIT.
Sinta-se à vontade para usar, modificar e compartilhar.
