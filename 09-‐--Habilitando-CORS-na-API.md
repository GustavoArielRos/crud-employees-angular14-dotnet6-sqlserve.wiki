# O que é o CORS?

* ele serve para poder ser solicitado uma requisição http em um domínio("url) diferente
* no caso o backend tem um domínio(url) diferente do do front
* ai nesse caso temos que usar o CORS para que o método possa ser utilizado nos diferentes domínios além do domínio original
* resumindo, o cors permite que recursos restristo a somente um domínio possa ser usado em outros domínios

# habilitando o cors no backend

![image](https://github.com/user-attachments/assets/0c42919d-e6b4-4fa4-9d94-5187fba6b54e)

* perceba que eu estou permitindo várias ações
* com isso agora a resposta da requisição não fica presa ao domínio original e eu posso usar essa resposta em outro domínio

![image](https://github.com/user-attachments/assets/f5600fb0-0c94-4783-9c08-5e3c737dc713)

![image](https://github.com/user-attachments/assets/05fbb8fe-a018-4326-82a4-5ae727f27d8b)

* o fluxo é esse ,o front escolhe o método htp que quer usar(faz a requisição), o backend(onde possui todos métodos http) pega a informação do banco de 
  dados de acordo com a requisição, pega a informação e envia como resposta para o backend que envia como resposta para o front end 