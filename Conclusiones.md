# Conclusiones y trabajo futuro

## Conclusiones

- Se logró simular de punta a punta un sistema de telemetría MQTT para monitoreo de embalses: desde la lectura simulada de sensores en campo hasta un tablero web consultable por las autoridades, pasando por un broker central que desacopla a los publicadores de los consumidores de la información.
- Separar los nodos sensores del gateway de sitio (en vez de que cada sensor hable MQTT por su cuenta) resultó clave para mantener la red simple y fácil de escalar a los demás embalses.
- El hecho de que Packet Tracer implemente MQTT con sus propios módulos Python (no una librería estándar) obligó a leer y entender el código fuente de `mqttbroker`/`mqttclient` para poder extenderlo (el hook de `ultimos` y el servidor HTTP), en vez de simplemente configurar parámetros desde la GUI.
- Un comportamiento cosmético del simulador de WiFi (el eco de broadcast en el AP) puede generar señales confusas en el panel de Simulación si no se valida también con los logs de la aplicación — la lección aplicada acá fue no confiar únicamente en la vista visual de Packet Tracer, sino cruzarla con evidencia funcional real (pings, CLI, datos cambiando en el tablero).

## Trabajo futuro

- Desplegar `Gateway-Neusa` y `Gateway-Sisga` con sus propios nodos sensores, aprovechando que AP-Neusa y AP-Sisga y el wildcard de suscripción del tablero ya están listos para recibirlos sin cambios adicionales.
- Persistir el histórico de lecturas (por ejemplo, guardando cada PUBLISH en una estructura con marca de tiempo) para poder mostrar tendencias en el tablero, no solo el último valor.
- Agregar autenticación real al broker (usuario/contraseña) en vez de dejarlo abierto, ahora que la topología y el flujo de datos ya están validados.