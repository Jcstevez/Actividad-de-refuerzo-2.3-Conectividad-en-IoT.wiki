# Pruebas y validación

## Conectividad de red

- **Ping de extremo a extremo:** desde Tablero-Autoridades hacia Broker-PlataformaIoT (`203.0.113.10`) — 4/4 paquetes exitosos, confirmando ruta cableada + WiFi funcionando en ambos sentidos.
- **Tabla ARP en AP-Tomine:** confirma que Gateway-Tomine está correctamente asociado al punto de acceso.

<img width="531" height="124" alt="image" src="https://github.com/user-attachments/assets/48a2a0ae-792d-4f4f-8d43-b36c150f851d" />


## Handshake MQTT

Se validó con `mqttbroker display-all-events` en el broker que la secuencia completa ocurre en orden en cada arranque de la simulación: CONNECT, CONNACK, SUBSCRIBE (topic `sabanacentro/#`), SUBACK, y luego PUBLISH desde Gateway-Tomine repitiéndose cada 15 segundos.

<img width="1636" height="527" alt="image" src="https://github.com/user-attachments/assets/4915929f-f4e2-4289-9c8e-e28feeb3566c" />


## Entrega de datos al tablero web

Se confirmó recargando el tablero en distintos momentos de la simulación y comparando los valores entre una carga y la siguiente:

| Recarga | Nivel | Caudal | Lectura # |
|---|---|---|---|
| 1 | 55.3 % | 27.5 m3/s | 41 |
| 2 (10 s después) | 54.9 % | 28.6 m3/s | 42 |

El cambio en el número de lectura y en los valores confirma que el dashboard no muestra un dato estático — está leyendo lo último que llegó realmente por MQTT.

## Comandos CLI verificados

| Comando | Dónde | Resultado esperado |
|---|---|---|
| `mqttbroker display-all-events` | Broker-PlataformaIoT | Lista completa CONNECT/SUBSCRIBE/PUBLISH desde que arrancó la simulación |
| `mqttclient display-all-events` | Tablero-Autoridades | Incluye el CONNECT y el SUBSCRIBE propios del cliente |
| `mqttclient display-all-messages` | Tablero-Autoridades | Solo los PUBLISH recibidos (payloads de datos), sin eventos de control |

## Comportamiento en modo Simulación (Event List)

Al filtrar por MQTT en el panel de Simulación, el evento de publicación de Gateway-Tomine hacia el broker se ve completo (In Layers / Out Layers correctos, PDU con el JSON esperado). El único punto que queda marcado con una "X" en esa vista es un evento adicional en el propio Gateway-Tomine: el punto de acceso WiFi retransmite (broadcast) el paquete que el gateway acaba de enviar, y el gateway lo descarta por no ir dirigido a él. Es un comportamiento del simulador de Packet Tracer al manejar tráfico WiFi (el medio es compartido/broadcast por naturaleza), **no un fallo de la aplicación MQTT**: el broker sí recibe el PUBLISH original y el tablero sí se actualiza, como confirman las pruebas anteriores.

## Escalabilidad de la arquitectura

No se implementaron nodos físicos en Neusa y Sisgá en esta entrega, pero se dejó la red preparada para ello: AP-Neusa y AP-Sisga ya están desplegados y configurados, y como el tablero se suscribe con el wildcard `sabanacentro/#`, agregar `Gateway-Neusa`/`Gateway-Sisga` con sus nodos correspondientes no requeriría ningún cambio en el broker ni en el tablero.