# API de Biblioteca Pessoal

Projeto **em andamento** para praticar Java e Spring Boot. A API modela autores e livros com persistência em H2. Cada livro está associado a um autor.

## Estado atual

O código já tem entidades, repositórios e operações de cadastro, consulta e exclusão. Os dois controladores declaram a rota base `/autores` e registram os mesmos caminhos para alguns métodos HTTP. Essa colisão impede que a aplicação inicialize normalmente.

## Primeira entrega

- Manter as operações de autores em `/autores`.
- Mover as operações de livros para `/livros`.
- Validar a inicialização e acrescentar um teste que percorra as duas rotas.
- Documentar os exemplos de cadastro de autor e livro depois de testá-los.

## Ambiente local

Use o JDK 17 e o Maven Wrapper do repositório. A configuração padrão usa H2 em memória.

```sh
./mvnw test
```

No Windows, use `mvnw.cmd test`. Depois de resolver a colisão de rotas, use `./mvnw spring-boot:run` ou `mvnw.cmd spring-boot:run` para iniciar o serviço. Os controladores estão em `src/main/java/io/github/DevCarlosMoura/pessoal/controller/`.

[Ver o projeto no portfólio](https://devcarlosmoura.github.io/#projetos)
