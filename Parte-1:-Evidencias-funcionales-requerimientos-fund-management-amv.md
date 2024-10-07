A continuación se presentan las evidencias del consumo de los servicios haciendo referencia a los criterios de aceptación.

El cliente debe poder suscribirse a un fondo (Apertura):

Para poder inscribirse a un fondo consumimos el servicio createTransaction 
Method: POST

Url: http://localhost:8060/api/transaction/create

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


