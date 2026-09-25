# Contexto y objetivo

## El problema

La Sabana de Bogotá y Cundinamarca vienen enfrentando una presión creciente sobre sus fuentes de agua: menos lluvia en las cuencas altas, más evaporación y una demanda que no da tregua sobre los embalses que abastecen a la región (Tominé, Neusa y Sisgá, entre otros). Las autoridades locales necesitan poder consultar el estado de estos embalses sin depender de reportes manuales o visitas periódicas al sitio.

Este ejercicio de la actividad de **Conectividad IoT** busca resolver una parte concreta de ese problema: **cómo diseñar y validar, a nivel de red, un sistema de telemetría que lleve datos de sensores distribuidos en los embalses hasta un punto central donde las autoridades puedan consultarlos en tiempo real**, usando el protocolo estándar de IoT para este tipo de escenarios: MQTT.

## Objetivo del ejercicio

Simular en Cisco Packet Tracer una red que:

- Despliegue nodos sensores en el embalse de Tominé (nivel, caudal y temperatura), cada uno conectado por WiFi a una pasarela (gateway) local.
- Publique esas lecturas por MQTT hacia un broker central alojado en la plataforma IoT de la Sabana Centro.
- Permita a un equipo de las autoridades (laptop) suscribirse al broker y consultar los datos, tanto por consola (CLI) como desde un navegador web.
- Dimensione la red para escalar a los otros dos embalses (Neusa y Sisgá), que ya cuentan con su punto de acceso inalámbrico desplegado en la topología, listos para recibir sus propios nodos sensores en una siguiente iteración.

Este documento no cubre el diseño del hardware físico (eso corresponde a otra entrega del curso); se enfoca exclusivamente en la **arquitectura de red, el protocolo de comunicación y su validación**, que es lo que pide esta actividad.