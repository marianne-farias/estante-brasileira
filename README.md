# EstanteBrasileira

Projeto Spring Boot para gerenciamento de uma estante de livros brasileiros, com integração a banco de dados PostgreSQL.

## Funcionalidades

- Cadastro e consulta de livros e autores.
- Endpoints REST para listar livros, autores, livros por autor e detalhes de livro.
- Integração com banco de dados relacional usando Spring Data JPA.

## Estrutura do Projeto

- `controller/EstanteController.java`: expõe endpoints REST para consulta de livros e autores.
- `service/EstanteService.java`: lógica de negócio para manipulação de livros e autores.
- `model/Autor.java` e `model/Livro.java`: entidades JPA.
- `repository/AutorRepository.java` e `repository/LivroRepository.java`: interfaces de acesso a dados.
- `dto/AutorDTO.java` e `dto/LivroDTO.java`: objetos de transferência de dados.

## Endpoints

- `GET /estante/livros`: lista todos os livros.
- `GET /estante/livros/autor/{autorId}`: lista livros de um autor específico.
- `GET /estante/autores`: lista todos os autores.
- `GET /estante/livros/{Id}`: detalhes de um livro pelo ID.

## Configuração

- Banco de dados: PostgreSQL
- Configuração em `src/main/resources/application.properties`:
  ```
  spring.datasource.url=jdbc:postgresql://localhost/estante-brasileira
  spring.datasource.username=postgres
  spring.datasource.password=postgres
  ```

## Dependências principais

- Spring Boot Starter Web
- Spring Boot Starter Data JPA
- PostgreSQL Driver
- Jackson Databind
- OpenAI GPT-3 Java (para possíveis integrações futuras)

## Como rodar

1. Configure o PostgreSQL e ajuste o `application.properties` se necessário.
2. Compile o projeto:
   ```
   mvn clean install
   ```
3. Rode a aplicação:
   ```
   mvn spring-boot:run
   ```
