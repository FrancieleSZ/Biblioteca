# Sistema de Biblioteca

Aplicação Java executada pelo terminal para gerenciar informações de livros e funcionários, com persistência em PostgreSQL.

O projeto reúne conceitos de programação orientada a objetos, acesso a banco de dados por JDBC, autenticação e cuidados básicos com armazenamento de credenciais.

## Funcionalidades implementadas

- Pesquisar livros por nome e autor.
- Cadastrar funcionários com proteção por senha geral.
- Gerar senha aleatória para o funcionário, exibida no momento do cadastro.
- Armazenar senha de funcionário como hash com salt utilizando PBKDF2.
- Autenticar funcionários por nome e senha.
- Excluir funcionário pelo CPF, mediante senha geral e confirmação.

## Funcionalidades em desenvolvimento

- Aluguel e devolução de livros.
- Cadastro e pesquisa de livros pelo menu do bibliotecário.
- Registro de relatos sobre funcionários e livros.

As funcionalidades em desenvolvimento não são apresentadas como concluídas.

## Tecnologias

- Java
- Maven
- PostgreSQL
- JDBC — driver PostgreSQL
- PreparedStatement para execução de consultas parametrizadas

## Banco de dados

O projeto utiliza o banco `Biblioteca` e o script `biblioteca.sql` para criação das tabelas e inserção de livros de exemplo.

| Tabela | Finalidade |
|---|---|
| `livros` | Informações e disponibilidade dos livros |
| `funcionarios` | Dados dos funcionários e hash de senha |
| `alugueis` | Estrutura para registrar empréstimos e devoluções |
| `relatos` | Estrutura para relatos |

## Como executar

### 1. Pré-requisitos

- JDK compatível com a versão configurada no projeto.
- Maven.
- PostgreSQL em execução.
- IntelliJ IDEA ou outra IDE compatível com projetos Maven.

### 2. Criar o banco

No PostgreSQL, execute:

```sql
CREATE DATABASE Biblioteca;
```

Conecte-se ao banco e execute o script `biblioteca.sql` disponível no repositório.

### 3. Configurar credenciais

Copie `config.properties.example` para `config.properties` e preencha os valores:

```properties
DB_PASSWORD=senha_do_seu_postgres
SENHA_GERAL=senha_para_operacoes_protegidas
```

O arquivo com credenciais deve permanecer fora do controle de versão. Também é possível configurar as variáveis `DB_PASSWORD` e `SENHA_GERAL` no ambiente.

Se necessário, ajuste `DB_URL` e `DB_USER` na configuração da conexão para corresponder ao seu PostgreSQL.

### 4. Executar

Abra o projeto na IDE, aguarde o Maven resolver as dependências e execute o método `main` da classe `org.example.Biblioteca`.

O arquivo `config.properties` deve estar no diretório de execução indicado pelo projeto, junto à configuração esperada.

## Segurança e boas práticas

- Senhas de funcionários armazenadas como hash com salt, não em texto puro.
- Credenciais do banco e senha geral mantidas fora do código versionado.
- Consultas parametrizadas com `PreparedStatement`, reduzindo o risco de SQL injection.

## Aprendizados demonstrados

Java, orientação a objetos, integração com PostgreSQL, JDBC, Maven, autenticação, hash de senhas, consultas parametrizadas e configuração segura de credenciais.

## Autoria

Desenvolvido por **Franciele Souza de Jesus** como projeto de estudo.
