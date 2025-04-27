## Alcance del Proyecto  

1. Creación de perfiles: Los usuarios podrán tener perfiles propios con su información personal universitaria, lo que les permitirá la publicación de sus productos o las necesidades que poseen. Añadido a esto podrán calificar a otros perfiles, dependiendo que tan confiable o no son las personas con las ventas, entregas y demás responsabilidades que poseen al vender productos.  

2. Confirmación de inicio: Los usuarios podrán usar los sensores de huella o facial implementados en sus dispositivos para poder confirmar su identidad, basado en los parámetros de seguridad establecidos en el teléfono. 

3. Seguimiento en tiempo real: Mediante GPS los usuarios podrán verificar la posición del vendedor o comprador para la entrega del producto solicitado.  

4. Publicación de productos: Los usuarios podrán publicar de su galería o cámara las imágenes de los productos que están ofreciendo, además de la descripción y la información relevante de este mismo.  

5. Chat comprador-vendedor: Los Usuarios podrán comunicarse con los vendedores en caso de que estén interesados en algún producto ya sea para reservarlo o acordar el acuerdo entre estos.  

6. Chat de voz: Los usuarios podrán acceder a un chat de voz en caso de que quieran comunicarse de forma más directa con los vendedores o las tentativas a compradores.  

7. Confirmación de finalización de orden con NFC: Los usuarios podrán confirmar la recepción de la orden a través de NFC 

8. Verificación de usuario:  El sistema debe permitir a los estudiantes verificar mediante el carné estudiantil que verdaderamente pertenece a la comunidad universitaria.  

9. Comunidad universitaria: Los usuarios podrán ser de diferentes universidades que queden cerca entre sí, para así fortalecer el compañerismo y la solidaridad entre diferentes comunidades universitarias cercanas y promover dejar de lado el odio o repudio que pueden tener los estudiantes entre universidades. Las universidades pensadas para pertenecer a la comunidad son:  

* Universidad de Colombia 
* Pontificia Universidad javeriana 
* Universidad católica 
* Universidad Distrital Francisco José de Caldas 
* Universidad Santo tomas 
* Universidad ECCI 

10. Vistas: El usuario podrá usar la aplicación tanto en horizontal como vertical gracias al acelerómetro del dispositivo.  

## Clases Principales y Atributos 

1. Usuario 

* Identificación y perfil del usuario. 
* Puede ser comprador, vendedor o repartidor. 
* Historial de transacciones y reputación basada en calificaciones. 
* Métodos para autenticación y gestión de perfil. 

2. Material 

* Información de los materiales publicados. 
* Ubicación y categoría del material. 
* Métodos para gestionar publicaciones. 
* Transacción 
* Representa el proceso de intercambio de un material. 
* Estado de la transacción (pendiente, en proceso, finalizada, cancelada). 
* Asociación entre comprador, vendedor y repartidor. 

3. Chat 

* Permite la comunicación entre usuarios. 
* Envío y recepción de mensajes. 

4. Mensaje 
* Contiene la información de cada mensaje enviado en los chats. 

5. Ubicación 
* Maneja la localización de usuarios y materiales. 

6. Autenticación 
* Gestiona el inicio y cierre de sesión. 
* Verificación de identidad mediante escaneo de carnet universitario. 

7. Notificaciones 
* Sistema de alertas para avisos importantes (nuevos mensajes, estado del pedido, etc.). 

## Relaciones Clave 

* Usuario → Autenticación → Un usuario debe autenticarse antes de acceder a la aplicación. 
* Usuario → Transacción → Un usuario puede ser comprador, vendedor o repartidor en una transacción. 
* Usuario → Chat → Los usuarios pueden interactuar a través de mensajes. 
* Chat → Mensaje → Cada chat contiene múltiples mensajes. 
* Material → Transacción → Cada transacción está asociada a un material. 
* Ubicación → Usuario y Material → Se usa para geolocalización en tiempo real. 
* Usuario → Notificaciones → Los usuarios reciben alertas sobre nuevos mensajes o actualizaciones de pedidos. 

![Diagrama campus Go](https://github.com/user-attachments/assets/aa9673f4-9915-4239-9ea9-f111057f6021)