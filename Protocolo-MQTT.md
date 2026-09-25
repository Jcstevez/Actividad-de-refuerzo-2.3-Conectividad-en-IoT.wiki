# Protocolo MQTT: diseño de topics y flujo de mensajes

Packet Tracer no trae una librería MQTT "real"; implementa el protocolo a través de dos módulos Python propios (`mqttbroker` y `mqttclient`) que corren dentro del Server-PT y de los dispositivos IoT/laptop. Sobre esos módulos se construyó la lógica de la aplicación.

## Estructura de topics

Cada nodo publica bajo un espacio de nombres jerárquico por región y por embalse:

| Topic | Contenido |
|---|---|
| `sabanacentro/<Embalse>/datos` | JSON con las 3 variables + metadata |
| `sabanacentro/<Embalse>/agua_pct` | Valor individual (nivel) |
| `sabanacentro/<Embalse>/humedad_pct` | Valor individual |
| `sabanacentro/<Embalse>/temp_c` | Valor individual |

El tablero de las autoridades se suscribe con un wildcard a todo el árbol de la región, usando `mqttclient.subscribe("sabanacentro/#")`.

Esto significa que, si mañana se agregan `Gateway-Neusa` o `Gateway-Sisga`, el tablero **no necesita ningún cambio**: el wildcard `#` ya los va a recoger automáticamente en cuanto empiecen a publicar.

## Payload

El topic `.../datos` lleva un JSON compacto, por ejemplo:

```json
{"nodo": "Tomine", "muestra": 42, "agua_pct": 55.3, "humedad_pct": 61.0, "temp_c": 18.4}
```

`muestra` es un contador incremental que sirve para confirmar en las pruebas que cada lectura nueva realmente llega (no es un valor repetido ni una publicación fantasma).

## Secuencia de mensajes (handshake completo)

1. **CONNECT** — el Gateway-Tomine (y el laptop de autoridades) se conectan al broker en `203.0.113.10`.
2. **CONNACK** — el broker confirma la conexión.
3. **SUBSCRIBE** — Tablero-Autoridades se suscribe a `sabanacentro/#`.
4. **SUBACK** — el broker confirma la suscripción.
5. **PUBLISH** — cada 15 segundos, Gateway-Tomine publica el JSON de `.../datos` y, además, cada variable por separado.
6. El broker reenvía (o, en este caso, registra y sirve vía HTTP) esos datos a quien esté suscrito.

## Cómo auditar el flujo en vivo

Todo esto se puede verificar desde la consola de cualquiera de los dos extremos, sin necesidad de abrir el panel de Simulación:

| Comando | Dónde se ejecuta | Qué muestra |
|---|---|---|
| `mqttbroker display-all-events` | Broker-PlataformaIoT | Todo el historial: conexiones, suscripciones y publicaciones |
| `mqttclient display-all-events` | Tablero-Autoridades | Incluye el CONNECT y el SUBSCRIBE del propio cliente |
| `mqttclient display-all-messages` | Tablero-Autoridades | Solo los PUBLISH recibidos |

## Por qué el gateway publica y no "reporta" directo al tablero

Separar el broker del cliente que consulta (en vez de que el gateway le hable directo al laptop) es justamente lo que hace que el sistema escale: el Gateway-Tomine no necesita saber quién lo está consultando ni cuántos clientes hay — solo publica. Cualquier autoridad que se conecte al broker y se suscriba empieza a recibir los datos, incluso si se conecta después de que el sistema ya lleva rato corriendo.