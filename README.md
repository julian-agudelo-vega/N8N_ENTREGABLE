# README - Instalación y Configuración de n8n

## Objetivo

El objetivo de este documento es describir el proceso de instalación de **n8n**, los problemas encontrados durante la instalación inicial, la solución aplicada mediante una reinstalación limpia y la configuración inicial de la plataforma hasta lograr su correcto funcionamiento.

---

# 1. Instalación inicial

Inicialmente intenté instalar **n8n** de manera global utilizando **npm**.

```bash
npm update -g n8n
```

Para verificar que la instalación se hubiera realizado correctamente ejecuté los siguientes comandos:

```bash
npm list -g --depth=0
```

y

```bash
where.exe n8n
```

Los resultados confirmaban que **n8n** estaba instalado globalmente y que el ejecutable existía dentro del sistema.

---

# 2. Problema al iniciar n8n

Después de instalar la aplicación intenté iniciarla mediante:

```bash
n8n
```

y también con:

```bash
n8n start
```

Sin embargo, en ambos casos aparecía el siguiente error:

```
Error: Command "start" not found
```

Para descartar otros problemas también realicé varias verificaciones:

- Consulté la versión de Node.js.
- Verifiqué la ubicación del ejecutable con `where.exe`.
- Intenté ejecutar directamente el binario de n8n mediante Node.js.

A pesar de estas comprobaciones, el error persistía, por lo que se concluyó que la instalación había quedado corrupta o existía un conflicto entre archivos de una instalación anterior.

---

# 3. Solución aplicada

Como solución se decidió eliminar completamente la instalación existente de **n8n**.

Primero se desinstaló el paquete global:

```bash
npm uninstall -g n8n
```

Posteriormente se limpió la caché de npm para eliminar posibles archivos temporales o configuraciones dañadas.

```bash
npm cache clean --force
```

Finalmente se realizó una instalación completamente limpia utilizando nuevamente npm.

```bash
npm install -g n8n
```

Durante la instalación aparecieron algunas advertencias relacionadas con dependencias (*peer dependencies*), pero estas no impidieron que la instalación finalizara correctamente.

---

# 4. Verificación de la instalación

Después de completar la instalación limpia, ejecuté nuevamente:

```bash
n8n
```

Esta vez el programa inició correctamente sin mostrar errores.

El servidor local de **n8n** quedó disponible desde el navegador, permitiendo acceder al editor de flujos de trabajo.

---

# 5. Configuración inicial

Al iniciar n8n por primera vez apareció el asistente de configuración inicial.

Se completaron los siguientes datos:

- Tipo de empresa.
- Rol dentro de la organización.
- Usuario principal de las automatizaciones.
- Tamaño de la empresa.
- Medio por el cual conocí n8n.

Una vez finalizado este proceso, fue posible ingresar al panel principal de la plataforma y comenzar a crear flujos de automatización.

---

# Resultado

Después de realizar una reinstalación limpia y completar la configuración inicial, **n8n** quedó funcionando correctamente.

Se solucionó el error:

```
Error: Command "start" not found
```

y fue posible iniciar la aplicación normalmente mediante:

```bash
n8n
```

Con esto quedó listo el entorno para desarrollar y ejecutar automatizaciones utilizando n8n.


# IMAGENES DEL PROCESO

- ![alt text](image-2.png)

- ![alt text](image.png)

-![alt text](image-1.png)

-![alt text](image-3.png)

## workflow hola mundo 

- ![alt text](image-4.png)

- ![alt text](image-5.png)

## reflexion final

- Como estudiante, esta actividad me permitió comprender que la instalación y configuración de herramientas como n8n no siempre es un proceso inmediato y que pueden surgir errores durante el desarrollo. En este caso, fue necesario identificar el problema, realizar una reinstalación limpia y verificar que todo funcionara correctamente antes de comenzar a trabajar. Esta experiencia fortaleció mis habilidades para resolver problemas técnicos, seguir procedimientos de manera organizada y documentar cada paso realizado. Además, pude familiarizarme con el entorno de n8n y crear mi primer workflow, lo que representa un primer paso para desarrollar automatizaciones y seguir ampliando mis conocimientos en programación e inteligencia artificial.