# Actividad de Refuerzo #2.3 — Conectividad en IoT

### Red distribuida de monitoreo hídrico para la región Sabana Centro (Cundinamarca)

## Contexto

### De un prototipo aislado a una red de vigilancia regional

El Challenge de monitoreo hídrico resuelve la medición en un punto crítico: un dispositivo que mide variables meteorológicas y de nivel, procesa la información localmente y alerta *in situ* a la comunidad. Pero la crisis hídrica de la Sabana de Bogotá no ocurre en un solo embalse.

La CAR ha identificado 20 municipios de Cundinamarca en riesgo extremo por desabastecimiento, y el sistema de embalses que regula el abastecimiento de la región —Neusa, Sisga, Tominé— está distribuido a lo largo de decenas de kilómetros. Un nodo aislado en un embalse no le dice nada a las autoridades sobre el estado de los otros, ni permite comparar tendencias entre cuencas, ni consolidar una visión regional para tomar decisiones de racionamiento.

**El problema de esta actividad:** ¿cómo se conectan múltiples nodos de monitoreo, dispersos geográficamente, a una plataforma central que las autoridades puedan consultar desde un solo tablero?

### Objetivo

Diseñar y validar el componente de conectividad de una red inalámbrica de sensores (WSN) que integre tres nodos de monitoreo hídrico ubicados en puntos críticos de Sabana Centro, empleando MQTT, un gateway y una plataforma IoT, y comprobar su funcionamiento mediante simulación en Cisco Packet Tracer.

### Relación con el Challenge

| | Challenge #2 | Refuerzo #2.3 (esta actividad) |
| :--- | :--- | :--- |
| **Alcance** | Un dispositivo en un punto crítico | Red de 3 nodos distribuidos |
| **Protocolo** | HTTP local (MQTT prohibido) | MQTT + HTTP |
| **Tablero** | Servidor web embebido en el ESP32 | Plataforma IoT externa |
| **Red** | WLAN local de la alcaldía | Enlace celular (LPWAN) hacia la nube |
| **Validación** | Prototipo físico | Simulación en Packet Tracer |

> **Nota:** la restricción de "No MQTT / tablero local en la WLAN" aplica al prototipo entregable del Challenge, no a esta actividad de refuerzo, cuyo objetivo es aprender la conectividad completa de un sistema IoT.

## Estructura del Documento

1️⃣ Introducción

- [[Resumen General](https://claude.ai/chat/wiki/Resumen-General-Conectividad)](wiki/Resumen-General-Conectividad)
- [[Relación con el Challenge](https://claude.ai/chat/wiki/Relaci%C3%B3n-con-el-Challenge)](wiki/Relación-con-el-Challenge)

2️⃣ Diseño del Componente de Conectividad

- [[Tipo de Red y Justificación](https://claude.ai/chat/wiki/Tipo-de-Red-y-Justificaci%C3%B3n)](wiki/Tipo-de-Red-y-Justificación)
- [[Protocolos de Red](https://claude.ai/chat/wiki/Protocolos-de-Red)](wiki/Protocolos-de-Red)
- [[Esquema de Tópicos MQTT](https://claude.ai/chat/wiki/Esquema-de-T%C3%B3picos-MQTT)](wiki/Esquema-de-Tópicos-MQTT)
- [[Diagrama del Ecosistema IoT](https://claude.ai/chat/wiki/Diagrama-del-Ecosistema-IoT)](wiki/Diagrama-del-Ecosistema-IoT)
- [[Direccionamiento de Red](https://claude.ai/chat/wiki/Direccionamiento-de-Red)](wiki/Direccionamiento-de-Red)

3️⃣ Validación en Cisco Packet Tracer

- [[Componentes Utilizados](https://claude.ai/chat/wiki/Componentes-Utilizados)](wiki/Componentes-Utilizados)
- [[Configuración Paso a Paso](https://claude.ai/chat/wiki/Configuraci%C3%B3n-Paso-a-Paso)](wiki/Configuración-Paso-a-Paso)
- [[Código Fuente de los Nodos](https://claude.ai/chat/wiki/C%C3%B3digo-Fuente-de-los-Nodos)](wiki/Código-Fuente-de-los-Nodos)
- [[Evidencias de Funcionamiento](https://claude.ai/chat/wiki/Evidencias-de-Funcionamiento)](wiki/Evidencias-de-Funcionamiento)

4️⃣ [[Retos y Troubleshooting](https://claude.ai/chat/wiki/Retos-y-Troubleshooting)](wiki/Retos-y-Troubleshooting)

5️⃣ [[Limitaciones y Simplificaciones del Modelo](https://claude.ai/chat/wiki/Limitaciones-y-Simplificaciones)](wiki/Limitaciones-y-Simplificaciones)

6️⃣ [[Conclusiones](https://claude.ai/chat/wiki/Conclusiones-Conectividad)](wiki/Conclusiones-Conectividad)

7️⃣ [[Uso de la IA](https://claude.ai/chat/wiki/Uso-de-la-Inteligencia-Artificial-Conectividad)](wiki/Uso-de-la-Inteligencia-Artificial-Conectividad)

8️⃣ [[Video de la Validación](https://claude.ai/chat/wiki/Video-%E2%80%90-Validaci%C3%B3n-de-Conectividad)](wiki/Video-%E2%80%90-Validación-de-Conectividad)

9️⃣ [[Referencias](https://claude.ai/chat/wiki/Referencias-Conectividad)](wiki/Referencias-Conectividad)

## Nodos de la Red

| Nodo | Ubicación | Variables monitoreadas |
| :--- | :--- | :--- |
| **Nodo-Neusa** | Embalse del Neusa (Cogua / Tausa) | Temperatura ambiente, humedad, temperatura del agua, luz, presión atmosférica |
| **Nodo-Cogua** | Municipio de Cogua | Temperatura ambiente, humedad, temperatura del agua, luz, presión atmosférica |
| **Nodo-Tomine** | Embalse de Tominé (Guatavita / Sesquilé) | Temperatura ambiente, humedad, temperatura del agua, luz, presión atmosférica |

## Roles de los Integrantes del Equipo

| Integrante | Rol Principal | Actividades y Contribuciones Clave |
| :--- | :--- | :--- |
| **David Santiago Murcia Barrera** | *(por definir)* | *(por definir)* |
| **Karol Briyith Esquivel Peña** | *(por definir)* | *(por definir)* |
| **Carlos Andrés Vargas Escobar** | *(por definir)* | *(por definir)* |