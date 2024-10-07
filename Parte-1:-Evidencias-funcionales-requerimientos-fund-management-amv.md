A continuación se presentan las evidencias del consumo de los servicios haciendo referencia a los criterios de aceptación.

El cliente debe poder suscribirse a un fondo (Apertura):

Para poder inscribirse a un fondo consumimos el servicio createTransaction 
Method: POST

Url: http://98.81.113.156:8089/api/transaction/create

body:{
    "userId": "6701771a358f08cadb718c57", 
    "fundId": "67017573358f08cadb718c4b",
    "transactionType": "OPENING", // tipo de transaccion (Apertura)
    "initialValue": 500000
}

User

![image](https://github.com/user-attachments/assets/664cf108-faa2-4630-8f8e-eadb60889932)

Fund

![image](https://github.com/user-attachments/assets/b7489a6a-669d-4c1e-a0a8-06823bdb3210)

Resultado

![image](https://github.com/user-attachments/assets/a543ed71-1e46-45ce-a585-da929369ce29)

Una vez creada la suscripción validamos en base de datos

![image](https://github.com/user-attachments/assets/7c372084-101c-4f24-be8a-da3d13ded46a)

Registro de transacción

![image](https://github.com/user-attachments/assets/afa85fac-1121-4ce8-b3fa-d041990ee0ac)

Suma monto inicial en el fondo

![image](https://github.com/user-attachments/assets/3beeaa3e-68f0-41cf-812f-5b1d2c196f01)








