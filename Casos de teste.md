# Estrutura dos Testes

Os testes estão organizados no Postman em coleções específicas para cada conjunto de endpoints. Abaixo estão os detalhes dos testes implementados.

## 1. Testes para Posts

### GET /posts
**Objetivo:** Validar que o endpoint `GET /posts` retorna uma lista de posts com status 200.

#### Teste sucesso - retorno de todos os posts
- O código de status da resposta deve ser **200**.
- A resposta deve ser um **array** (lista de objetos).
- Cada post deve conter os campos: `id`, `title`, `body` e `userId`.

#### Teste sucesso - retorno de apenas 1 usuário
- O código de status da resposta deve ser **200**.
- A resposta deve ser um **array** (lista de objetos).
- Cada post deve conter os campos: `id`, `title`, `body` e `userId`.

#### Teste erro - id inexistente
- O código de status da resposta deve ser **200**.
- A resposta deve ser um **array** (lista de objetos).
- Cada post deve conter os campos: `id`, `title`, `body` e `userId`.

### POST /posts
**Objetivo:** Criar um novo post e validar a resposta.

#### Testes sucesso - criação de um novo post
- O código de status da resposta deve ser **201** (Created).
- O corpo da resposta deve conter os campos: `id`, `title`, `body` e `userId`.
- Validar se o título e corpo do post enviados na requisição estão presentes na resposta.

#### Testes erro - userId ausente ou inválido
- `userId` vazio ou com espaço deve retornar **500**.
- Todos os outros campos não são obrigatórios.
- `userId` aceita números e strings.
- O código de status da resposta deve ser **500** (Internal Server Error).

## 2. Testes para Comments

### GET /comments
**Objetivo:** Validar que o endpoint `GET /comments` retorna uma lista de comentários.

#### Teste sucesso - retorno de toda a lista de comentários
- O código de status da resposta deve ser **200**.
- A resposta deve ser um **array** (lista de objetos).
- Verificar se existe pelo menos um comentário.
- Cada comentário deve conter os campos: `postId`, `id`, `name`, `email` e `body`.

#### Teste sucesso - retorno de apenas um comentário
- O código de status da resposta deve ser **200**.
- A resposta deve ser um **array** (lista de objetos).
- Verificar se existe pelo menos um comentário.
- Cada comentário deve conter os campos: `postId`, `id`, `name`, `email` e `body`.

#### Teste erro - retorno de comentário com id inexistente
- O código de status da resposta deve ser **200**.
- A resposta deve ser um **array** (lista de objetos).
- Verificar se existe pelo menos um comentário.
- Cada comentário deve conter os campos: `postId`, `id`, `name`, `email` e `body`.

### POST /comments
**Objetivo:** Criar um novo comentário e validar a resposta.

#### Testes sucesso - criação de um novo comentário
- O código de status da resposta deve ser **201** (Created).
- O corpo da resposta deve conter os campos: `postId`, `id`, `name`, `email` e `body`.
- Validar se os campos `postId`, `name`, `email` e `body` enviados na requisição estão presentes na resposta.

#### Testes erro - obrigatoriedade do postId
- O código de status da resposta deve ser **500** (Internal Server Error).
- O corpo da resposta deve conter os campos: `postId`, `id`, `name`, `email` e `body`.
- Validar se os campos `postId`, `name`, `email` e `body` enviados na requisição estão presentes na resposta.

## 3. Teste de Performance

### GET /posts - Teste de Tempo de Resposta
**Objetivo:** Avaliar o tempo de resposta do endpoint `GET /posts`.

#### Testes
- Se o tempo de resposta for maior que **500ms**, o teste falhará e um aviso será exibido no console.

#### Como o teste foi configurado
- **Tempo de resposta esperado:** Limite de 500ms para o tempo de resposta como benchmark de performance aceitável. Este valor pode ser ajustado dependendo dos requisitos do sistema ou da infraestrutura.
- **Análise do tempo de resposta:** O código registra o tempo de resposta no console e verifica se é inferior a 500ms. Caso contrário, um alerta é exibido.

#### Como interpretar os resultados
- **Teste aprovado:** A API respondeu dentro do tempo esperado, e o desempenho está dentro da faixa aceitável.
- **Teste falhou:** Pode indicar sobrecarga do servidor, latência de rede ou outros problemas de infraestrutura.

## 4. Automção Post ou Comentários

### Sequência de Testes
**Get → Post → Get**

Ao rodar a coleção completa, os testes devem trazer o seguinte resultado:

1. **Primeiro GET:** Lista todos os posts/comentários.
2. **POST:** Adiciona um novo post/comentário.
3. **Validação:** Confirma a inclusão do último post/comentário (observação: este teste pode falhar devido a limitações da API, como `userId` não permitido acima de 100).

