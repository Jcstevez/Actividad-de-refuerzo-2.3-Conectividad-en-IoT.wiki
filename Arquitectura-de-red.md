# Arquitectura de red

## Diagrama lógico

                               Internet / WAN
                                      |
                             Router-ISP-SabanaCentro
                                      |
                          Backbone-SabanaCentro (Switch 2960-24TT)
                             /                        \
                    AP-Tomine                    Broker-PlataformaIoT
                 (WiFi, 203.0.113.x)              (Server-PT, MQTT broker
                    /    |    \                    + tablero web :8080)
                   /     |     \                          |
          Nodo-Nivel  Nodo-Caudal  Nodo-Meteo             |
           -Tomine      -Tomine     -Tomine                |
           (MCU-PT)     (MCU-PT)    (MCU-PT)               |
                 \       |        /                        |
                  Gateway-Tomine (SBC-PT)  --- MQTT PUBLISH -+
                                                             |
                                                Tablero-Autoridades
                                                (Laptop, MQTT client
                                                 + navegador web)

          AP-Neusa  y  AP-Sisga: puntos de acceso ya desplegados
          en la topología, reservados para los nodos de esos
          embalses en la siguiente fase del proyecto.


## Captura de la topología en Packet Tracer

<img width="1663" height="651" alt="image" src="https://github.com/user-attachments/assets/3905956a-42c2-48fb-934d-f13ee4f86570" />


## Inventario de dispositivos

| Dispositivo | Tipo (Packet Tracer) | Función |
|---|---|---|
| Nodo-Nivel-Tomine | MCU-PT | Sensor de nivel del embalse |
| Nodo-Caudal-Tomine | MCU-PT | Sensor de caudal |
| Nodo-Meteo-Tomine | MCU-PT | Estación meteorológica (temperatura) |
| Gateway-Tomine | SBC-PT | Recolecta las tres señales por cable IoT (GPIO) y publica por MQTT vía WiFi |
| AP-Tomine | HomeRouter-PT-AC | Punto de acceso WiFi del sitio del embalse de Tominé |
| AP-Neusa / AP-Sisga | HomeRouter-PT-AC | Puntos de acceso reservados para los embalses de Neusa y Sisgá |
| Backbone-SabanaCentro | Switch 2960-24TT | Núcleo de la red cableada que interconecta los tres sitios con la plataforma central |
| Router-ISP-SabanaCentro | Router 1941 | Salida/enrutamiento hacia la plataforma IoT |
| Broker-PlataformaIoT | Server-PT | Corre el broker MQTT (`mqttbroker.py`) y el servidor HTTP del tablero de control |
| Tablero-Autoridades | Laptop-PT | Cliente MQTT (`mqttclient`) usado por las autoridades para consultar el estado de los embalses, y navegador para ver el tablero web |

## Por qué esta arquitectura

- **Gateway por sitio, no un nodo publicando directo:** cada embalse tiene un `Gateway-*` (SBC) que centraliza las lecturas de sus sensores antes de publicarlas. Esto imita cómo funcionaría en campo: los sensores de bajo consumo hablan por un enlace corto (GPIO/cable IoT) hacia una pasarela con más cómputo, y es la pasarela la que sostiene la conexión WiFi/MQTT hacia la nube, en vez de que cada sensor individual tenga que manejar su propia sesión MQTT.
- **Un solo broker central:** todos los embalses publican al mismo `Broker-PlataformaIoT`, bajo topics separados por nodo (`sabanacentro/<Embalse>/...`). Esto permite que el tablero de las autoridades vea el estado de toda la región desde un único punto, y que agregar un embalse nuevo sea cuestión de sumar su gateway y su AP, sin tocar el resto de la red.
- **AP dedicado por embalse:** cada sitio tiene su propio punto de acceso porque en la vida real estos embalses están geográficamente separados; no comparten la misma WLAN física. El backbone cableado es lo que los une a nivel de red.