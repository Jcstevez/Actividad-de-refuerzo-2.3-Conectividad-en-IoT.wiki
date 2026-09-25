# Problemas encontrados y decisiones de diseño

## "X" persistente en el evento de Gateway-Tomine (Simulación)

**Síntoma:** en el panel de Simulación, filtrando por MQTT, aparecía una X en un evento del Gateway-Tomine aunque el resto de la comunicación (CONNECT, PUBLISH, recepción en el broker) se veía correcta.

**Diagnóstico:** el punto de acceso WiFi de Packet Tracer retransmite en broadcast cualquier paquete que recibe de un cliente asociado — incluyendo, de vuelta, una copia del paquete que el propio Gateway-Tomine acababa de enviar. El gateway recibe esa copia, revisa que no va dirigida a él y la descarta; Packet Tracer marca ese descarte con una X.

**Decisión:** se descartó eliminar el WiFi del Gateway-Tomine (cambiarlo a Ethernet), porque el escenario del proyecto requiere explícitamente que los nodos de campo se comuniquen de forma inalámbrica — es parte del requisito de la actividad, no un detalle accesorio. Se documentó el comportamiento como un artefacto conocido del simulador y se verificó, con las pruebas de la sección anterior, que no afecta la entrega real de los datos.

## El SUBSCRIBE no aparecía en ningún log

**Síntoma:** ni `mqttclient display-all-messages` en el laptop ni `mqttbroker display-all-events` en el broker mostraban un SUBSCRIBE.

**Diagnóstico:** el cliente MQTT del laptop solo se conectaba y suscribía cuando alguien abría manualmente la app de MQTT Client desde el escritorio del dispositivo y pulsaba "Connect" — un paso que no persiste si se reabre el archivo o se reinicia la simulación. En una corrida limpia, nadie disparaba ese paso, así que el SUBSCRIBE simplemente nunca ocurría.

**Decisión:** se movió el connect + subscribe al propio programa Python del laptop (`Dashboard_Cliente`), para que ocurra automáticamente al arrancar el dispositivo, sin depender de una interacción manual en la GUI. Esto también hace la demo más confiable: no hay un paso que se pueda olvidar antes de grabar el video.

## Confusión entre `display-all-messages` y `display-all-events` en el cliente

Vale la pena dejarlo explícito porque no es evidente a primera vista: en el cliente MQTT, `display-all-messages` solo lista los **PUBLISH recibidos** (los datos en sí); el CONNECT y el SUBSCRIBE del propio cliente solo aparecen con `display-all-events`. En el broker, en cambio, `display-all-events` sí trae todo el flujo completo (conexiones, suscripciones y publicaciones de todos los clientes) en un mismo log.