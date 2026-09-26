# Tablero de control web

Además del cliente MQTT por consola, el broker expone un **tablero web** para que las autoridades puedan consultar el estado de los embalses desde un navegador, sin necesidad de usar la CLI.

## Cómo funciona

El broker mantiene en memoria un diccionario `ultimos`, que guarda el último payload recibido por topic:

```python
elif in_packet["cmd"] == "PUBLISH":
    ultimos[in_packet["topic"]] = in_packet["payload"]
    pdu_info.addInMessage("The MQTT broker receives a PUBLISH message from the MQTT client.")
```

Sobre ese diccionario corre un servidor HTTP embebido (módulo `http` de Packet Tracer) que arma una tabla HTML con los datos más recientes de cada embalse:

```python
HTTPServer.route("/*", pagina)
HTTPServer.start(8080)
```

La página se autoactualiza cada 10 segundos con una etiqueta de refresco automático, así que las autoridades no tienen que refrescar manualmente el navegador para ver datos nuevos.

## Acceso

Desde cualquier dispositivo conectado a la red (por ejemplo, el navegador del laptop de Tablero-Autoridades), el tablero se abre en `http://203.0.113.10:8080`.

## Qué se ve

<img width="945" height="481" alt="image" src="https://github.com/user-attachments/assets/6a396816-97fa-4ff0-8e90-6274d4496854" />


Una tabla con una fila por embalse, mostrando nivel, caudal, temperatura y el número de muestra recibida (útil para confirmar visualmente que los datos siguen llegando y no se congelaron). Mientras un embalse no tenga datos publicados todavía, la tabla muestra "Esperando datos de los embalses..." en vez de una fila vacía o un error — así el tablero nunca se ve roto, solo pendiente de datos.

## Por qué no se guarda en un archivo o base de datos

Para el alcance de este ejercicio, el estado vive en memoria del propio proceso del broker. Esto es suficiente porque el objetivo es demostrar el flujo de comunicación de punta a punta (sensor → gateway → broker → tablero), no la persistencia histórica de los datos; eso quedaría como una extensión natural del proyecto (ver [Conclusiones](Conclusiones)).