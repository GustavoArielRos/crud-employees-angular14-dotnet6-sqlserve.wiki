* vamos criar o componente pelo terminal "ng g c nome-componente"

# Caminho do componente

* temos que agora criar um route , um caminho URL para chegar a esse componente

![image](https://github.com/user-attachments/assets/b57d2765-9026-49ab-be12-e10bedbabd37)

* agora o caminho para essa url vai ficar no componente employee

![image](https://github.com/user-attachments/assets/cb1039c3-2f4a-4d1e-a683-98d506e832d4)

![image](https://github.com/user-attachments/assets/eda77480-ad19-4d62-bc72-eb2aa8eedc23)

* haverão dois métodos( um para visualizar especificamente um empregado e outro para editar esse empregado)

# Método para visualizar um Empregado(get{id})

## Lógica do Componente

![image](https://github.com/user-attachments/assets/1a1ce1b1-cc5e-4169-bd5d-b4089d8a18cd)

![image](https://github.com/user-attachments/assets/e3dcd4ec-a355-4221-8016-effbc1132ddd)


## Visualização do componente

* readonly (somente leitura)

![image](https://github.com/user-attachments/assets/8299a32a-8da9-46b4-8abd-3ad2fa425461)

![image](https://github.com/user-attachments/assets/f7f5d99f-7690-48aa-836f-9ea0bb32a609)


## Service do método

* obs: toda requisição sempre retorna uma resposta, e no caso eu posso usar a resposta ou não

![image](https://github.com/user-attachments/assets/069e4fd7-5d23-45fd-8f2a-666fd4b9f7cd)



## Método na API (backend)

![image](https://github.com/user-attachments/assets/6c61e7d2-a494-4db5-a376-e924235815c3)


# Método para editar um Empregado(put)

## Lógica do Componente

![image](https://github.com/user-attachments/assets/95130bc6-db48-4dda-9086-510e92cf7f49)


## Visualização do componente

![image](https://github.com/user-attachments/assets/0da68c11-cd74-4479-971a-3946576be1e7)


## Service do método

![image](https://github.com/user-attachments/assets/bf537b35-9e28-49a6-bf4a-7ba269de1536)

## Método na API (backend)

![image](https://github.com/user-attachments/assets/acb3d5c5-fff0-4845-9b09-faf32e803aff)

* html -> logica -> service -> api backend -> service -> logica -> html