* Criação das Entities com notações definindo a estrutuda do banco de dados.
A estrutura escolhida foi a seguinte:

**Cliente**
--Id
--Nome
--Idade
--**Request**

**Request**
--Id
--IpOrigem
--Latitude
--Longitude
--Data
--Minima
--Maxima

***

* Criação dos Repositórios extendendo de CrudRepository.
* Criação da classe Serviço para que nela se concentrasse toda as regras de negócio.
* Implementação de controllores com a notação @RestController.Utilização de DTO para comunicação entre as classes Controller <-> Servico e Servico <-> Repositório.
* Utilização do modelMapper para Cast entre DTO e Entity quando necessário.
* Nas classes DTO foram implementadas algumas simples validações para exemplificar seu uso no cadastro de cliente.
* Criação dos métodos para captura dos verbos http(Post, Get, Put e Delete).
* Habilitação de cache para o método findById conforme solicitado.
* Criação da classe Response<T> para definir a  resposta separando os dados dos erros.
* Response com a classe ResponseEntity para definição dos códigos de resposta http para cada situação do response.
* Criação da Exception ClienteNotFoundException para exemplificar sua utilização.
* Criação dos templates para consumir os serviços utilizados para resgatar localizações e clima.
* Utilização da notação @Value para recuperação dos valores dos properties.

