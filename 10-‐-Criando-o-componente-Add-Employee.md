![image](https://github.com/user-attachments/assets/84819831-362e-457f-a7e0-dda0ffdd60af)

* vou adicionar na app-routing um caminho que leve até esse componente

![image](https://github.com/user-attachments/assets/090a0ce7-2a07-4559-b627-166f1e16da0b)


* fazer um link que leva para esse caminho criado

![image](https://github.com/user-attachments/assets/9daef0d7-21e0-4595-b483-8e1f29f757b7)

# Fazendo a visualização do componente

* como vamos adicionar algo no banco de dados, usaremos um Form

![image](https://github.com/user-attachments/assets/b7032100-21df-4b24-8afc-477c820a4adc)

* para fazer esse form funcionar precisamos importar o module dele (biblioteca)

![image](https://github.com/user-attachments/assets/13a24882-4600-4d26-a89b-748ecf4e5163)

* eu preciso fazer a informação do html chegar na lógica do componente
* eu crio na lógica um local(variável por exemplo) que irá receber essa informação
* depois eu  uso no ngModel para transferir do html para a lógica

![image](https://github.com/user-attachments/assets/7bc6c55c-d1f9-472a-8a92-cc344643b246)

![image](https://github.com/user-attachments/assets/a7fefa3d-6310-47ce-86f7-053f1d6c7d78)

![image](https://github.com/user-attachments/assets/aa86f8f5-4004-4acc-a603-af1c68c27dff)


* fazer que quando ocorre o submit um método aconteça
* lembre-se esse método é criado na lógica do componente
* esse método "conversa" com o service que é onde realmente ocorre os métodos HTTPS no frontend
* antes de criar o método na lógica é melhor criar um método no service que é um POST

![image](https://github.com/user-attachments/assets/141d597d-af45-45c2-9f9d-0f880735010e)

* agora vamos criar o método que vai conversar com esse service na lógica

![image](https://github.com/user-attachments/assets/05b3029f-9f44-4f13-ba3f-f509ad33b260)

* o método da lógica chama o método do service que chama o método do backend
