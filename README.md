# Agendador de Tarefas: serviço de tarefas

Microsserviço que guarda as tarefas do [Agendador de Tarefas](https://github.com/vsalescode/bff-agendador-tarefas) no MongoDB. Cada tarefa pertence ao usuário do token JWT e tem um status de notificação, usado pelo job do BFF para saber o que ainda precisa ser avisado.

## Funcionalidades

- CRUD de tarefas do usuário autenticado
- Busca de tarefas `PENDENTE` com evento dentro de um período, usada pelo job de notificações
- Status da notificação: `PENDENTE`, `NOTIFICADO` e `CANCELADO`
- Data de criação e e-mail do dono preenchidos pelo serviço a partir do token
- Validação do token consultando o [serviço de usuário](https://github.com/vsalescode/usuario) com OpenFeign

## Tecnologias

Java 17, Spring Boot 4, Spring Data MongoDB, Spring Security, Spring Cloud OpenFeign, MapStruct, JJWT, Lombok e Gradle.

## Rodando localmente

Pré-requisitos: Java 17, MongoDB local e o serviço de usuário no ar na porta `8080`.

```powershell
git clone https://github.com/vsalescode/agendador-tarefas.git
cd agendador-tarefas
.\gradlew.bat bootRun
```

O serviço sobe na porta `8081`. A configuração vem de variáveis de ambiente, com valores padrão para rodar localmente:

| Variável | Padrão | Uso |
|---|---|---|
| `MONGODB_URI` | `mongodb://localhost:27017/db_agendador` | Conexão com o MongoDB |
| `USUARIO_URL` | `localhost:8080` | Endereço do serviço de usuário |
| `JWT_SECRET` | chave de desenvolvimento | Valida os tokens. Precisa ser igual à do serviço de usuário |

## Uso

Todas as rotas exigem o cabeçalho `Authorization: Bearer <token>` emitido pelo serviço de usuário.

| Método | Rota | Descrição |
|---|---|---|
| `POST` | `/tarefas` | Cria uma tarefa para o usuário do token |
| `GET` | `/tarefas` | Lista as tarefas do usuário do token |
| `GET` | `/tarefas/eventos?dataInicial=&dataFinal=` | Lista tarefas pendentes no período (ISO 8601) |
| `PUT` | `/tarefas?id=` | Atualiza uma tarefa |
| `PATCH` | `/tarefas?id=&status=` | Altera o status da notificação |
| `DELETE` | `/tarefas?id=` | Remove uma tarefa |

Exemplo de criação:

```powershell
Invoke-RestMethod -Method Post http://localhost:8081/tarefas `
  -Headers @{ Authorization = $token } -ContentType 'application/json' `
  -Body '{ "nomeTarefa": "Reunião", "descricao": "Revisar sprint", "dataEvento": "20-12-2026 14:30:00" }'
```

No corpo das requisições e respostas, as datas usam o formato `dd-MM-yyyy HH:mm:ss`.

## Testes

Ainda não há testes automatizados. O CI no GitHub Actions compila o projeto em cada pull request para a `master`.

## Decisões de projeto

- **MongoDB para tarefas:** cada tarefa é um documento independente, sem relacionamentos, o que combina com um banco de documentos.
- **Usuário dono da tarefa vem do token:** o e-mail é extraído do JWT, então um usuário não consegue criar tarefa em nome de outro.
- **MapStruct:** a conversão entre DTO e entidade é gerada em tempo de compilação, sem reflexão.

## Limitações e próximos passos

- Testes automatizados
- As rotas por `id` ainda não conferem se a tarefa pertence ao usuário do token
