# Services

* usamos services para chamar qualquer api externa 
* vamos criar um service

![image](https://github.com/user-attachments/assets/c5d038d1-8b7e-4fc0-91f5-bf7f0592422b)

![image](https://github.com/user-attachments/assets/8e7815e0-2d8d-4225-b0e3-53272dd5d5eb)

![image](https://github.com/user-attachments/assets/c01e2e2d-6cfe-4cda-96c3-189e43bdace9)

# Pegando a API externa

* para pegar ela primeiro precisamos importar uma bilbioteca que o Http

* precisamos escrever isso 

![image](https://github.com/user-attachments/assets/1dd6d531-e2f4-430e-a725-0484e4af8f5e)

* adicionar o modulo do httpclient no app.module.ts para a gnte conseguir usar essa biblioteca em todo o sistema

![image](https://github.com/user-attachments/assets/3b346941-5c0d-443b-8d89-aa32c0595cf2)


* precisamos da URL da API
* vamos precisar pegar a URL no Swagger mesmo e colocá-la no environment

![image](https://github.com/user-attachments/assets/3fc5362c-0208-41b4-ab26-e71dea2d548a)

* com isso agora vamo no service (agora vamos pegar a API externa e trazer para o Angular de fato)

![image](https://github.com/user-attachments/assets/8f70d6f3-a255-484e-ba90-a946fb6b6f18)

* o Observable é usado para trabalhar com operações assícronas nesse caso podendo emitir mútiplos valores ao longo do tempo

# Trazendo as informações da API para a lógica do componente

* o componente vai usar informações da API
* precisamos trazer o método http que criamos no service para a lógica do componente

![image](https://github.com/user-attachments/assets/8ebebcf7-3b96-4576-9c82-76b0b0e74a7d)

* ainda vai da erro no front pq a url do front é diferente da do back

* para concertar esse error temos que fazer o CORS
