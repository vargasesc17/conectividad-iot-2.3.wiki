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
| **Protocolo** | HTTP local (MQTT prohibido) | MQTT 3.1.1 |
| **Tablero** | Servidor web embebido en el ESP32 | Cliente MQTT suscríptor |
| **Red** | WLAN local de la alcaldía | Enlace celular (LPWAN) hacia la nube |
| **Validación** | Prototipo físico | Simulación en Packet Tracer |

> **Nota:** la restricción de "No MQTT / tablero local en la WLAN" aplica al prototipo entregable del Challenge, no a esta actividad de refuerzo, cuyo objetivo es aprender la conectividad completa de un sistema IoT. Sobre el proceso de implementación, la actividad se desarrolló en dos etapas. La primera implementación se construyó sobre el modelo IoE de Packet Tracer, bajo el supuesto de que el simulador no ofrecía soporte directo de MQTT. Al identificarse posteriormente que sí incluye una implementación nativa y completa del protocolo, el sistema se migró a esa vía. Ambas etapas se documentan: la sección de Retos y Troubleshooting recoge el recorrido completo.

## Estructura del Documento

1️⃣ Introducción

- [Resumen General](wiki/Resumen-General)
- [Relación con el Challenge](wiki/Relación-con-el-Challenge)

2️⃣ Diseño del Componente de Conectividad

- [Tipo de Red y Justificación](wiki/Tipo-de-Red-y-Justificación)
- [Protocolos de Red](wiki/Protocolos-de-Red)
- [Esquema de Tópicos MQTT](wiki/Esquema-de-Tópicos-MQTT)
- [Diagrama del Ecosistema IoT](wiki/Diagrama-del-Ecosistema-IoT)
- [Direccionamiento de Red](wiki/Direccionamiento-de-Red)

3️⃣ Validación en Cisco Packet Tracer

- [Componentes Utilizados](wiki/Componentes-Utilizados)
- [Configuración Paso a Paso](wiki/Configuración-Paso-a-Paso)
- [Código Fuente de los Nodos](wiki/Código-Fuente-de-los-Nodos)
- [Evidencias de Funcionamiento](wiki/Evidencias-de-Funcionamiento)

4️⃣ [Retos y Troubleshooting](wiki/Retos-y-Troubleshooting)

5️⃣ [Limitaciones y Simplificaciones del Modelo](wiki/Limitaciones-y-Simplificaciones)

6️⃣ [Conclusiones](wiki/Conclusiones)

7️⃣ [Uso de la IA](wiki/Uso-de-la-Inteligencia-Artificial)

8️⃣ [Video de la Validación](https://youtu.be/pJm2BbpNG3g?si=esWWqxapqX9epvv6)

9️⃣ [Anexos](wiki/Anexos)

## Nodos de la Red

| Nodo | Ubicación | Variables monitoreadas |
| :--- | :--- | :--- |
| **Nodo-Neusa** | Embalse del Neusa (Cogua / Tausa) | Temperatura ambiente, humedad, temperatura del agua, luz, presión atmosférica |
| **Nodo-Cogua** | Municipio de Cogua | Temperatura ambiente, humedad, temperatura del agua, luz, presión atmosférica |
| **Nodo-Tomine** | Embalse de Tominé (Guatavita / Sesquilé) | Temperatura ambiente, humedad, temperatura del agua, luz, presión atmosférica |

## Roles de los Integrantes del Equipo

| Integrante | Rol Principal | Actividades y Contribuciones Clave |
| :--- | :--- | :--- |
| **David Santiago Murcia Barrera** | Supervisión funcionamiento de MQTT | Supervisó el proceso hecho en Packet Tracer, verificando fuentes para saber si se estaba haciendo correctamente |
| **Karol Briyith Esquivel Peña** | Documentación | Realizó partes de la Wiki documentando los procesos, troubleshooting y demás elementos dentro de la red. |
| **Carlos Andrés Vargas Escobar** | Diseñador de la topología | Diseñó la topología y los protocolos de red y aplicación en Packet Tracer, verificando servidores, paneles de control, nodos, etc. |