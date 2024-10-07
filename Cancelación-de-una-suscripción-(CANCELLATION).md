Para cancelar una suscripción  utilizamos el servicio para crear la transacción.

Method: Post

Url: http://98.81.113.156:8089/api/transaction/create

body:{
    "userId": "6701771a358f08cadb718c57",
    "fundId": "67017573358f08cadb718c4b",
    "transactionType": "CANCELLATION",
    "subscriptionId": "670460503081201e2e013389"  
}

Nota: para el proceso de cancelación es de vital importancia que se indique el id de la suscripción.

Resultado

![image](https://github.com/user-attachments/assets/b020b579-eebf-4957-837b-2fcf3c4c8ea1)

Validar que monto inicial haya sido descontado en monto total del fondo al que estaba suscrito.

![image](https://github.com/user-attachments/assets/b45df300-9c49-4dc4-94fc-efed0dc50fcf)

Validar cambio de estado en la suscripción

![image](https://github.com/user-attachments/assets/b79a3fa1-b654-4ead-aded-54a21724d8a7)

Generación de transacción

![image](https://github.com/user-attachments/assets/736e611b-d655-4f25-af14-d135c432962f)








