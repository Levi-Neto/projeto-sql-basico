Projeto SQL Básico – Biblioteca

Este projeto é um exemplo simples de banco de dados relacional desenvolvido em SQL, com o objetivo de praticar e demonstrar conceitos fundamentais como modelagem de tabelas, relacionamentos e consultas básicas.


Objetivo

Criar a estrutura de um banco de dados para uma biblioteca, permitindo:
Cadastro de autores
Cadastro de livros
Cadastro de usuários
Registro de empréstimos de livros
O foco do projeto é aprendizado e portfólio, não um sistema completo.

Estrutura do Projeto

projeto-sql-basico/

├─ schema.sql      -- Criação das tabelas e relacionamentos
├─ inserts.sql     -- Dados de exemplo (opcional)
├─ queries.sql     -- Consultas SQL básicas
└─ README.md

Tecnologias Utilizadas

SQL padrão

Compatível com MySQL, PostgreSQL e bancos similares
(podem ser necessários pequenos ajustes dependendo do SGBD)


Modelagem do Banco

O banco é composto por quatro tabelas principais:

autores
livros
usuarios
emprestimos

As tabelas se relacionam por meio de chaves primárias e estrangeiras, garantindo integridade dos dados.

Como utilizar
Clone este repositório
Execute o arquivo schema.sql no seu banco de dados
(Opcional) Execute inserts.sql para inserir dados de exemplo
Execute queries.sql para testar as consultas
