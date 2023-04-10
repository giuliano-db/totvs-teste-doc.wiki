## Teste para Desenvolvedor Java TOTVS.


### * Iniciar a aplicação:
1. Docker-compose

Para iniciar as aplicações basta baixar o projeto totvs-teste-doc (https://github.com/giuliano-db/totvs-teste-doc.git) e executar o docker-composer.yaml através do comando:
` sudo docker-compose up`

Será iniciado dois container, um com _frontend_ e outro com _backend_.


2. Docker

Outra forma seria iniciar os container separadamente. O Dockerfile de cada ambiente encontra-se no projeto de documentação (https://github.com/giuliano-db/totvs-teste-doc.git)
* Backend:

   `$ cd totvs-teste-doc/backend`

  ` $ sudo docker build -t totvs-backend .`

   `$ sudo docker run -p 8080:8080 totvs-backend`

* Frontend:

   `$ cd totvs-teste-doc/frontend`

   `$ sudo docker build -t totvs-frontend .`

   `$ sudo docker run -p 80:80 totvs-frontend`


3. Código-fonte

   Outra forma seria baixar o código-fonte de cada aplicação, fazer a compilação local e executá-los conforme cada tecnologia (SpringBoot e Angular).
   
   https://github.com/giuliano-db/totvs-teste-backend

   https://github.com/giuliano-db/totvs-teste-frontend



### * Executar a aplicação:

Acessar pelo navegador: **http://localhost**

Existe a opção para testar somente os serviços via SWAGGER através da url:
**http://localhost:8080/swagger-ui/**


![](https://github.com/giuliano-db/totvs-teste-doc/blob/main/frontend/totvs-logo-4.png)