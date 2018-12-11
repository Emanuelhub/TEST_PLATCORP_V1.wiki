Url da aplicação hospedada no Heroku: https://test-platcorp-v1-api.herokuapp.com/

O formato de retorno da api é dividido em **dados** e **erros**: { "data": {}, "erros": [] }

Segue um exemplo de retorno de uma requisição após um cadastro com a url https://test-platcorp-v1-api.herokuapp.com/clientes/1 :

***

{
    "**data**": {
        "id": 1,
        "nome": "Dona Florinda",
        "idade": 55,
        "requestCreate": {
            "id": 2,
            "ipOrigem": "177.42.225.246",
            "latitude": -12.9833,
            "longitude": -38.5167,
            "data": "2018-12-10T21:18:49.280+0000",
            "minima": 25.425,
            "maxima": 28.205
        },
        "lattlong": "-12.9833,-38.5167"
    },
    "**erros**": []
}

***

* ###  Antes de testar podemos conhecer os serviços disponíveis através da ferramenta Swagger que foi configurada na aplicação, nesta ferramenta poderá ser visualizado o controller de clientes e todas os seus serviços. Para isso basta acessar a url: [https://test-platcorp-v1-api.herokuapp.com/swagger-ui.html](https://test-platcorp-v1-api.herokuapp.com/swagger-ui.html) 

Para realizar as requisições para consumir os serviços pode ser utilizado duas ferramentas: o comando linux **Curl** e o programa **Postman**. O primeiro é uma ferramenta para transportar dados para servidores que utiliza dentre outros, o protocolo o Http. A segunda ferramenta é o Postman, que possui uma interface gráfica tanto para construir as requisições como para exibir as respostas dos serviços.

# Curl - Linux
**Instalação**: :# apt-get install crul 

* A utilização é feita com a execução do comando curl no shell de sua preferência no seguinte formato:
curl -X[Verbo Http] [URL] -H 'Content-type:application/json' -d [DADOS EM JSON]

## Listando os Clientes cadastrados:
curl -X GET "https://test-platcorp-v1-api.herokuapp.com/clientes" -H 'Content-type:application/json'

## Buscando um Cliente pelo ID
curl -X GET "https://test-platcorp-v1-api.herokuapp.com/clientes/1" -H 'Content-type:application/json'

## Criando um Cliente:
curl -X POST "https://test-platcorp-v1-api.herokuapp.com/clientes" -H "Content-Type: application/json" -d "{\"idade\": \"20\", \"nome\": \"Jose Renato\" }"
curl -X POST "https://test-platcorp-v1-api.herokuapp.com/clientes" -H "Content-Type: application/json" -d "{\"idade\": \"25\",  \"nome\": \"Miguel Angelo\" }"

## Alterando um Cliente
curl -X PUT "https://test-platcorp-v1-api.herokuapp.com/clientes/1" -H "Content-Type: application/json" -d "{\"idade\": \"75\",  \"nome\": \"Michelangelo Silva\" }"

## Deletando um Cliente
curl -X DELETE "https://test-platcorp-v1-api.herokuapp.com/clientes/1";

# Postman
### Instalação: Linux, Windows e para Mac -> [Download](https://www.getpostman.com/apps)
### Como gerar as requisições Http: [Como Utilizar](https://learning.getpostman.com/getting-started/)
Testando a api:

Escolher o verbo Http: GET, POST, PUT ou DELETE no primeiro campo, depois preencher a url do serviço. A seguir preencher o campo da aba body com o json[1] de envio de dados caso necessário. Após preenchimento basca clicar em "Send" e observar a resposta que é retornada a partir da requisição.

[1] {"nome":"Teste da Silva", "idade":"12"}



