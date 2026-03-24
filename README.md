# jsonplaceholder_teste_api

Este repositório contém um conjunto de testes automatizados utilizando o Postman para validar e avaliar a API pública [JSONPlaceholder](https://jsonplaceholder.typicode.com/). <br> A API é um serviço de simulação de dados fictícios utilizado para testes e protótipos. 

## Conceitos de Testes de API
* API é um conjunto de rotinas e padrões de programação para acesso a um aplicativo de software ou plataforma baseado na Web;
* A sigla API refere-se ao termo em inglês “Application Programming Interface”, que significa em tradução para o português “Interface de Programação de Aplicativos”.
* Estão entre a camada de testes de UI e Unitários;
* Podem ser automatizados em paralelo com o desenvolvimento da API;
* Facilitam a validação de múltiplos cenários;
* Garantem que a estrutura do JSON de retorno esteja correta.

## Endpoints Testados

Os testes cobrem os seguintes endpoints da JSONPlaceholder:

### Posts:

- **GET /posts**: Validar o retorno da lista de posts.
- **POST /posts**: Criar um novo post e validar o retorno.

### Comments:

- **GET /comments**: Validar o retorno da lista de comentários.
- **POST /comments**: Criar um novo comentário e validar o retorno.

## Status Code

* 200 (*) - Sucess
* 500 (*) - Server Error 

## Tipos de teste usados ou que poderiam ser usados

### Testes de Schema 
Tem como objetivo garantir que o conteúdo fornecido não tenha sido modificado, poderá mostrar que tem permissão para validar se o contrato acordado foi ou não foi quebrado.<br> Deve validar se o esquema permanecerá o mesmo, assim como a integridade dos dados na comunicação entre cliente / servidor.<BR> É possível validar se os dados continuam iguais, como os valores limites, uma restrição de valores recebidos, se uma estrutura foi ou não modificada etc.

Em poucas palavras, validação do tipo primitivo dos atributos. Ex: RESPONSE

``` [
   {
    "userId": 1,
    "title": "Novo post aaaaa",
    "body": "Este "
}
```

TESTE 

```
// Teste 4: Verificando se a resposta segue o esquema esperado
const expectedSchema = {
  "type": "object",
  "properties": {
    "id": { "type": "integer" },
    "title": { "type": "string" },
    "body": { "type": "string" },
    "userId": { "type": "integer" }
  },
  "required": ["id", "title", "body", "userId"]
};

pm.test("A resposta segue o esquema esperado", function () {
    pm.response.to.have.jsonSchema(expectedSchema);
});

```
## Testes positivos- negativos

Para assegurar que a API contempla os fluxos positivos e negativos (erros)


 ## Testes de status code

 - Verifica se a resposta da API tem o código de status HTTP esperado (no caso, 200).
   
```
pm.test("Status Code is 200", function () {
    pm.response.to.have.status(200);
});

```

## Teste de respostas <br>
- Verifica se a resposta da API é do tipo esperado (neste caso, um array) e se contém pelo menos um item.

```
pm.test("Resposta deve ser um array", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData).to.be.an('array'); // Verificar se a resposta é um array
    pm.expect(jsonData.length).to.be.greaterThan(0); // Verificar se há ao menos 1 post
});

```

## Teste de propriedades dos objetos <br>
- Verifica se os objetos dentro da resposta contêm as propriedades esperadas (neste caso, userId, id, title, e body).

```
pm.test("propriedades corretas", function () {
    var jsonData = pm.response.json();
    jsonData.forEach(function(post) {
        pm.expect(post).to.have.property("userId");
        pm.expect(post).to.have.property("id");
        pm.expect(post).to.have.property("title");
        pm.expect(post).to.have.property("body");
    });
});

```

## Teste decomparação de dados <br>
- Verificar se os valores enviados na requisição (no caso, o título e o corpo do post) correspondem exatamente aos valores retornados na resposta.

```
pm.test("O título e corpo do post enviados na requisição devem estar presentes na resposta", function () {
    pm.expect(responseBody.title).to.eql(requestBody.title);
    pm.expect(responseBody.body).to.eql(requestBody.body);
});
```

## Teste tempo de resposta (performance) <br>
- Esse tipo de teste é usado para validar o tempo que uma requisição leva para ser processada pela API e retornar uma resposta.
- Esse teste é útil para garantir que a API está atendendo às expectativas de performance e respondendo rapidamente, dentro dos limites aceitáveis.

```
let responseTime = pm.response.responseTime;
});
```

## Teste limite de tempo de resposta (performance) <br>
- O código verifica se o tempo de resposta está abaixo de um valor específico. Neste caso, está sendo verificado se o tempo de resposta está abaixo de 500ms (milissegundos).
- Esse tipo de teste ajuda a validar a eficiência da API, garantindo que ela não demore demais para responder.

```
pm.test("A requisição retornou dentro do tempo esperado", function () {
    pm.expect(responseTime).to.be.below(500);  
```


## Tecnologias utilizadas
* Postman - é uma ferramenta que tem como objetivo testar serviços RESTful (Web APIs) por meio do envio de requisições HTTP e da análise do seu retorno. Com ele é possível consumir facilmente serviços locais e na internet, enviando dados e efetuando testes sobre as respostas das requisições. O uso de Web APIs vem crescendo e o Postman auxilia nos testes desse tipo de projeto, bem como permite aos desenvolvedores analisarem o funcionamento de serviços externos, a fim de saber como consumi-los.

* JSON -  é um formato que armazena informações estruturadas e é principalmente usado para transferir dados entre um servidor e um cliente. O arquivo é basicamente uma alternativa simples e mais leve ao XML (Extensive Markup Language), que tem funções similares.

* Javascrip - O Postman tem um runtime de testes baseado no node. js então é simples construir os casos de testes.


## Como Executar os Testes

### 1. Importando a Coleção do Postman
Para rodar os testes, basta importar a coleção do Postman presente neste repositório. Siga os passos abaixo:

- Baixe ou clone o repositório para sua máquina local.
- Abra o Postman.
- Clique em **Import** no canto superior esquerdo.
- Selecione a opção **File** e escolha o arquivo `.json` da coleção que foi baixado/clonado.
- A coleção será carregada no Postman.

### 2. Configurando o Ambiente
Os testes foram configurados para rodar diretamente na API pública do JSONPlaceholder, portanto, não há necessidade de configurações adicionais de ambiente. Caso deseje, você pode configurar variáveis de ambiente para diferentes URLs ou dados de entrada.

### 3. Executando os Testes
Após importar a coleção, siga os seguintes passos:

- Selecione a coleção no Postman.
- Clique em **Run** no canto superior direito da coleção.
- O **Collection Runner** abrirá. Você pode configurar a execução para rodar todos os testes ou somente um conjunto específico.
- Clique em **Start Run** para iniciar a execução dos testes.

### 4. Analisando os Resultados
Após a execução dos testes, o Postman exibirá os resultados, incluindo:

- Status de cada teste (Pass/Fail).

