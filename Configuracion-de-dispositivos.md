# Configuración de dispositivos

## Nodos sensores (Nodo-Nivel-Tomine, Nodo-Caudal-Tomine, Nodo-Meteo-Tomine)

Cada nodo es un MCU-PT programado en Python que simula la lectura de un sensor analógico (0–1023) y la envía por GPIO (D0) al Gateway-Tomine mediante el cable IoT que los conecta físicamente en la topología. La variación de la lectura se genera con un patrón pseudoaleatorio acotado a un rango realista, para que el comportamiento en el tablero se vea como el de un sensor real (sin saltos bruscos entre una muestra y la siguiente) y no como un valor fijo o un `random()` sin control.

## Gateway-Tomine

Es el punto donde converge la lógica del sitio. Su programa (`main.py`) hace tres cosas:

1. **Lee** las tres señales de los nodos vía GPIO.
2. **Convierte** la lectura cruda (0–1023) a la unidad física correspondiente (`%` para nivel y humedad, `°C` para temperatura, `m3/s` para caudal), usando una función de mapeo lineal parametrizable por sensor.
3. **Publica** por MQTT al broker cada 15 segundos, reintentando la conexión si se cae.

```python
def ciclo_sensores():
    numero = 0
    while True:
        if not conectado:
            mqttclient.connect(BROKER_IP, MQTT_USER, MQTT_PASS)
            delay(5000)
        if conectado:
            numero += 1
            publicar_muestra(numero)
            delay(INTERVALO_MS)
```

La reconexión automática es intencional: si el WiFi del sitio se cae momentáneamente, el gateway no se queda "muerto" esperando una intervención manual — reintenta la conexión en el siguiente ciclo.

## AP-Tomine / AP-Neusa / AP-Sisga

Puntos de acceso WiFi configurados en modo **WPA2**, cada uno con su propio SSID y contraseña por sitio (evita que un dispositivo de un embalse se conecte por error a la red de otro). AP-Tomine es el único que hoy tiene tráfico real, porque es el único embalse con nodos desplegados; AP-Neusa y AP-Sisga están configurados y en la topología, listos para cuando se agreguen sus respectivos gateways.

## Broker-PlataformaIoT

Corre dos servicios sobre el mismo Server-PT:

- El **broker MQTT** (`mqttbroker.py`), que acepta conexiones, procesa CONNECT/SUBSCRIBE/PUBLISH y mantiene el registro de eventos consultable por CLI.
- El **servidor HTTP** del tablero de control (ver la sección [Tablero de control](Tablero-de-control)), escuchando en el puerto 8080.

Ambos comparten el mismo proceso Python, lo que permite que el servidor HTTP lea directamente el último valor publicado por cada nodo sin tener que "re-suscribirse" a sí mismo.

## Tablero-Autoridades

El laptop de las autoridades corre un cliente MQTT (`Dashboard_Cliente`) que se conecta y se suscribe automáticamente al arrancar el dispositivo — no depende de que alguien abra manualmente la app de MQTT Client y pulse "connect":

```python
mqttclient.connect("203.0.113.10", "", "")
delay(3000)
mqttclient.subscribe("sabanacentro/#")
```

Esto es clave para la demo: apenas se enciende el laptop en la simulación, en pocos segundos ya está recibiendo datos, sin pasos manuales adicionales.