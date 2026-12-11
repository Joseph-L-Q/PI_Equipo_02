<h1 align="center">LanternGuard</h1>

<h2 align="center">TRL 4 — Integración y validación preliminar en laboratorio</h2>

<p align="center"><strong>Adquisición de imágenes con dos cámaras Arducam Mega, iluminación LED y recepción local en Python. </strong></p>

<h2 align="center">Información académica</h2>

<div align="center">
  <table>
    <thead>
      <tr>
        <th align="center">Campo</th>
        <th align="center">Información</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><strong>Proyecto</strong></td>
        <td align="center">LanternGuard</td>
      </tr>
      <tr>
        <td><strong>Curso</strong></td>
        <td align="center">Proyecto Integrador</td>
      </tr>
      <tr>
        <td><strong>Docentes</strong></td>
        <td>
          <ul>
            <li>Umbert Lewis de la Cruz Rodriguez</li>
            <li>Renzo Jose Chan Rios</li>
            <li>Maria Angelica Rejas Nuñez</li>
            <li>Harry Anderson Rivera Tito</li>
          </ul>
        </td>
      </tr>
      <tr>
        <td><strong>Integrantes</strong></td>
        <td>
          <ul>
            <li>Antezana De la Cruz, María</li>
            <li>Santamaria Huaytan, Gabriela</li>
            <li>Bustos Montañez, Melissa</li>
            <li>Lombardi Quispe, Joseph</li>
            <li>Palacios Tanaka, Yoichi</li>
          </ul>
        </td>
      </tr>
      <tr>
        <td><strong>Periodo académico</strong></td>
        <td align="center">2026-2</td>
      </tr>
    </tbody>
  </table>
</div>

---

**Fecha de consolidación documental:** 19 de noviembre de 2026. Las evidencias son de pruebas recientes del equipo. No se cuenta con una bitácora que indique la fecha y la hora de cada ensayo.

> **Resumen del nivel alcanzado.** En esta etapa se integró y se probó en laboratorio el **subsistema de adquisición de imágenes** de LanternGuard: dos cámaras Arducam Mega controladas por un ESP32-S3, con recepción y almacenamiento de las fotografías en una computadora mediante **USB serial**, y con dos anillos LED comprobados en banco. Son pruebas de baja fidelidad, propias de TRL 4. La integración completa del prototipo (acelerómetro, LoRa, carcasa) y las pruebas en condiciones cercanas a las reales corresponden a TRL 5. La asignación formal del nivel corresponde a los docentes.

## 1. Introducción y objetivo

LanternGuard es un sistema para monitorear la bioincrustación en linternas de cultivo de concha de abanico (*Argopecten purpuratus*), en apoyo al ODS 14 (vida submarina). Para ello obtiene imágenes de dos ángulos de la linterna y mide la inclinación del módulo. El subsistema de adquisición que se prueba aquí es la base para el análisis posterior de las imágenes.

El objetivo de esta etapa fue pasar de las pruebas de concepto del [TRL3](../TRL3%20-%20LanternGuard/Readme.md) a un montaje de adquisición dual en laboratorio. Para ello se inicializaron dos cámaras, se solicitó una fotografía a cada una, se enviaron a una computadora y se comprobó que podían visualizarse.

**Pregunta que guió la etapa:** ¿pueden dos cámaras Arducam Mega, controladas por un ESP32-S3, capturar imágenes y entregarlas a una computadora en un montaje de laboratorio?

**Producto mínimo viable (PMV) de TRL 4:** un subsistema de adquisición dual que captura una pareja de fotografías y las guarda como archivos JPEG en la PC.

**Resultados principales**

- Se armó en banco el montaje con ESP32-S3, dos Arducam Mega y dos anillos LED (Figuras 1 a 3).
- Las dos cámaras iniciaron correctamente en una misma ejecución: `[SISTEMA] AMBAS CAMARAS LISTAS` (Figura 5).
- Se capturó y recibió en la PC la pareja 0001: 14827 bytes de JPEG de CAM1 y 16965 bytes de CAM2 (Tabla 6, Figura 6).
- Las dos imágenes se abrieron en VS Code con una resolución de 640 × 480 (Figuras 7 y 8).
- Los dos anillos LED se encendieron en banco (Figura 3).

El documento mantiene el formato del TRL3: secciones numeradas, tablas de configuración y resultados, y figuras con descripción. La numeración de tablas y figuras comienza de nuevo en este documento y los archivos del TRL3 no se modificaron.

### 1.1. Evidencia utilizada

Se usan ocho archivos entregados por el equipo: tres fotografías del montaje y cinco capturas de pantalla de Arduino IDE, de la terminal de Python y de VS Code. Los parámetros de conexión provienen de las instrucciones del equipo. Los valores de recepción y los mensajes de inicio se compararon con las capturas. Los resultados del MPU6050 son antecedentes de pruebas previas reportadas por el equipo, y este paquete no incluye un registro de sus lecturas.

### 1.2. Correspondencia con los criterios de TRL 4

Este trabajo se apoya en la Directiva N.º 001-2022-CONCYTEC-P (Anexo 1), que define los niveles de madurez tecnológica así:

- **TRL 4: validación tecnológica en entorno de laboratorio, con pruebas de baja fidelidad.** Se desarrolla un prototipo con componentes básicos integrados, que se prueba en un ambiente simulado, con resultados que ponen a prueba sus principales características. Sus indicadores son los resultados de ensayos a nivel laboratorio, el prototipo funcional con componentes básicos integrados y las pruebas de baja fidelidad.
- **TRL 5: validación tecnológica con pruebas de alta fidelidad.** La tecnología se prueba con todos sus componentes integrados, en un ambiente simulado cercano al real y con pruebas de sus características completas.

La presentación del curso agrega que, en ingeniería, TRL 4 requiere pruebas de configuración del sistema y del entorno, y trazabilidad de los resultados. Por eso la sección 3 describe el montaje y el entorno de prueba, y las secciones 4, 5 y 9 registran los resultados y sus fuentes.

Para TRL 4, el equipo definió como **componentes básicos** los del subsistema de adquisición: el controlador ESP32-S3, las dos cámaras Arducam Mega y la recepción en la PC. Los anillos LED se comprobaron en el mismo montaje de banco. El acelerómetro, la comunicación LoRa y la carcasa se integrarán en TRL 5. Dentro de la metodología VDI 2206 del proyecto, esta etapa corresponde a la integración y verificación del subsistema de adquisición.

<p align="center"><strong>Tabla 1. Correspondencia con los indicadores de TRL 4</strong></p>

| Criterio de la Directiva | Evidencia de este documento | Estado | Siguiente paso (TRL 5) |
|---|---|---|---|
| Prototipo con componentes básicos integrados | ESP32-S3, dos Arducam Mega y PC por USB serial (Figuras 5 a 8). Anillos LED en el montaje (Figura 3) | Cumple | Integrar MPU6050, LoRa y LED sincronizado con la captura |
| Prueba en ambiente simulado | Banco de laboratorio en seco con una escena de interior (Figuras 1, 2, 7 y 8) | Cumple en laboratorio | Probar con una linterna o malla en condiciones cercanas a las reales |
| Resultados que ponen a prueba las principales características | Captura y recepción de una pareja de imágenes de dos cámaras (Tabla 6) | Cumple en laboratorio | Repetir las capturas y evaluar la calidad de imagen para inspección |
| Resultados de ensayos a nivel laboratorio | Figuras 4 a 8 y Tablas 5 y 6 | Cumple | Adjuntar los JPEG originales, el firmware final y una bitácora con fechas |
| Pruebas de baja fidelidad | Montaje provisional en protoboard | Cumple | Pruebas de alta fidelidad con el prototipo ensamblado |

*Nota. La tabla es una autoevaluación del equipo basada en los indicadores de la Directiva y se limita al subsistema de adquisición.*

## 2. Arquitectura prevista y arquitectura ensayada

**Arquitectura de campo prevista.** Dos cámaras con anillos de iluminación se ubicarán en lados opuestos de una linterna de cultivo, con disposición diagonal mediante soportes, sobre una estructura sumergible. Un controlador recibirá las imágenes y las lecturas del acelerómetro. Un cable llevará los datos hasta una boya con controlador, módulo LoRa de 915 MHz y alimentación con panel solar y batería. La estación en tierra recibirá los datos. Un aplicativo almacenará las imágenes y, en una fase posterior, un modelo estimará la bioincrustación y detectará roturas. La captura cada 15 días es el objetivo de operación.

**Arquitectura ensayada en TRL 4.** Dos Arducam Mega → ESP32-S3 → USB serial → programa Python en PC → archivos JPEG → previsualización en VS Code. El registro muestra que se recibió primero la imagen de CAM1 y después la de CAM2.

<p align="center"><strong>Tabla 2. Estado por subsistema</strong></p>

| Subsistema o enlace | Evidencia disponible | Resultado en TRL 4 | Siguiente etapa (TRL 5) |
|---|---|---|---|
| Dos cámaras y ESP32-S3 | Figuras 4 a 8 | Las dos cámaras iniciaron y se recibió una pareja de JPEG en la PC | Repetir la prueba, comprobar su estabilidad y adjuntar el firmware final |
| Dos anillos LED | Figura 3 | Los dos anillos se encendieron en banco | Sincronizar con la captura y medir consumo y calidad de luz |
| MPU6050 | Pruebas I²C previas reportadas por el equipo | Antecedente de detección y lecturas | Integrar con las cámaras, con calibración y registro de lecturas |
| Enlace USB serial al PC | Figura 6 | Se recibieron y guardaron las imágenes de CAM1 y CAM2 | Definir el protocolo completo y la recuperación ante fallos |
| LoRa 915 MHz | Ensayos independientes de TRL3 | Comunicación probada por separado | Transmitir la pareja de imágenes hasta una estación en tierra |
| Boya, panel y batería | Arquitectura objetivo | Diseño previsto | Medir autonomía y balance de energía |
| Aplicativo e IA | Objetivo de desarrollo | Fuera del alcance de TRL 4 | Almacenamiento integrado y evaluación con datos reales |
| Carcasa y operación marina | Pruebas de sellado con agua reportadas por el equipo, con filtraciones; sin registro en este paquete | Carcasa en desarrollo, aún no hermética | Corregir el sellado y probar presión, corrosión e inmersión |

## 3. Materiales, entorno y montaje

<p align="center"><strong>Tabla 3. Componentes y herramientas de las pruebas</strong></p>

| Elemento | Cantidad o configuración reportada | Función y observación |
|---|---|---|
| ESP32-S3 Dev Module | 1 controlador de banco | Adquisición de imágenes. No debe confundirse con la placa Heltec de los ensayos LoRa |
| Arducam Mega | 2 módulos de 5 MP | CAM1 y CAM2. Los 5 MP identifican al módulo; no son la resolución obtenida en la prueba |
| Anillos WS2812B | 2 anillos de 8 LED | Iluminación auxiliar. Datos en GPIO4 y GPIO5, según el equipo |
| MPU6050 | Sensor usado en pruebas previas | Mide aceleración e inclinación. No hay lecturas nuevas adjuntas |
| Protoboard y cables | Montaje provisional | Distribuyen las señales y la alimentación |
| PC, USB y Arduino IDE | Arduino IDE 2.3.11 | Programación. Se ven seleccionados ESP32S3 Dev Module, COM13 y 115200 baudios |
| Python y VS Code | Script `recibir_foto.py` | Solicita, recibe y guarda las fotografías |

<p align="center"><strong><em>Figura 1. Vista general del montaje electrónico en banco.</em></strong></p>

![Montaje general sobre mesa con cableado, protoboard y dos anillos](evidencias/fotos/01_montaje_general.jpg)

*Nota. Fotografía proporcionada por el equipo. Muestra la distribución provisional de los componentes en banco, sin encapsular ni sumergir.*

<p align="center"><strong><em>Figura 2. Detalle del controlador y las conexiones en protoboard.</em></strong></p>

![Controlador y conexiones provisionales en protoboard](evidencias/fotos/02_montaje_protoboard.jpg)

*Nota. Fotografía complementaria del montaje. La conexión exacta de cada cable debe compararse con el firmware y con el esquema definitivo.*

### 3.1. Conexiones de referencia

<p align="center"><strong>Tabla 4. Conexiones reportadas para el montaje de referencia</strong></p>

| Dispositivo | Señal | GPIO o conexión reportada |
|---|---|---|
| Ambas cámaras, bus compartido | SCK | GPIO12 |
| Ambas cámaras, bus compartido | MISO | GPIO13 |
| Ambas cámaras, bus compartido | MOSI | GPIO11 |
| CAM1 | CS independiente | GPIO10 |
| CAM2 | CS independiente | GPIO21 |
| Cámaras | Alimentación y referencia | 5 V y GND común, según el equipo |
| Anillo 1 | Datos | GPIO4 |
| Anillo 2 | Datos | GPIO5 |
| MPU6050, pruebas previas | SDA / SCL | GPIO8 / GPIO7 |
| MPU6050, pruebas previas | Dirección I²C | 0x68 reportada |

*Nota. Es una tabla de referencia del ensayo, no un esquema final. El esquema definitivo se publicará junto con el firmware final.*

El paquete técnico del equipo incluye también una variante de diagnóstico con buses SPI independientes (CAM2 con SCK16/MISO17/MOSI18/CS21). Esa variante no se había probado físicamente, por lo que no se presenta como la configuración final. La Tabla 4 conserva el bus compartido reportado por el equipo, que debe confirmarse con el sketch definitivo.

## 4. Metodología y secuencia experimental

La secuencia siguiente reconstruye lo observado y lo reportado por el equipo. No se registraron las horas ni el número de intentos.

1. **Montaje físico.** Se conectaron el controlador y los periféricos sobre una protoboard con cables (Figuras 1 y 2).
2. **Prueba de iluminación.** Se encendieron los dos anillos LED (Figura 3).
3. **Diagnóstico de inicio.** Se agregaron mensajes de SPI y de inicio de cada cámara. La Figura 4 termina en `[CAM1] Inicializando`, sin un resultado final.
4. **Revisión de SPI y CS.** Tras los bloqueos y reinicios, el equipo revisó la selección de SPI y CS y las conexiones. No hay un registro que permita saber qué cambio dio el resultado final.
5. **Inicio de las dos cámaras.** CAM1 y CAM2 devuelven `0` y el programa muestra `[SISTEMA] AMBAS CAMARAS LISTAS` (Figura 5).
6. **Recepción local.** El programa Python pide dos fotografías, recibe sus datos por USB serial, guarda los JPEG e indica los bytes descartados. La terminal confirma `[LISTO] Pareja 0001 recibida` (Figura 6).
7. **Revisión visual.** Se abren `camara1_0001.jpg` y `camara2_0001.jpg` en VS Code, con 640 × 480 en las previsualizaciones (Figuras 7 y 8).
8. **Opción de repetir.** La terminal ofrece `ENTER - Capturar ambas camaras` y `S - Salir`.

### 4.1. Validación visual de la iluminación

<p align="center"><strong><em>Figura 3. Dos anillos LED encendidos en el banco.</em></strong></p>

![Dos anillos LED iluminados en el montaje experimental](evidencias/fotos/03_anillos_led_funcionando.jpg)

*Nota. Se ve que los dos anillos emiten luz. La medición de iluminancia, consumo y temperatura, y la sincronización con las cámaras, se realizarán en TRL 5.*

### 4.2. Fallo observado y avance del inicio de las cámaras

<p align="center"><strong><em>Figura 4. Diagnóstico inicial sin confirmación de arranque de CAM1.</em></strong></p>

![Arduino IDE con SPI preparado y último mensaje CAM1 Inicializando](evidencias/capturas/07_inicializacion_doble.png)

*Nota. El archivo se llama `07_inicializacion_doble.png`, pero solo muestra `PI LOM - PRUEBA SPI`, `[SPI] Preparado` y `[CAM1] Inicializando`. Corresponde al diagnóstico previo, antes de que iniciaran las dos cámaras.*

<p align="center"><strong><em>Figura 5. Inicio correcto de las dos cámaras en un ensayo posterior.</em></strong></p>

![Monitor serial con CAM1 Resultado 0, CAM2 Resultado 0 y ambas cámaras listas](evidencias/capturas/08_pruebas_arduino.png)

*Nota. La consola muestra `[CAM1] Resultado: 0`, `[CAM2] Resultado: 0` y `[SISTEMA] AMBAS CAMARAS LISTAS`. El código visible compara los estados con `CAM_ERR_SUCCESS`. Confirma el inicio de ambas cámaras en esa ejecución.*

<p align="center"><strong>Tabla 5. Bitácora de problemas y resolución observada</strong></p>

| Situación | Evidencia o procedencia | Acción reportada | Resultado |
|---|---|---|---|
| Reinicios o bloqueo durante `begin()` | Relato del equipo y bitácora previa de TRL3 | Revisión del cableado, de la selección SPI/CS y de los mensajes de diagnóstico | No se identificó una sola causa |
| Último mensaje visible en CAM1 | Figura 4 | Diagnósticos de inicio sucesivos | Sin resultado de CAM1 ni de CAM2 en esa captura |
| Inicio de ambas cámaras | Figura 5 | Versión posterior del ensayo | Dos resultados `0` |
| Datos recibidos que no forman parte del JPEG guardado | Figura 6 | Python identifica el JPEG y descarta el resto | Se guardan archivos que pueden verse; el origen de los bytes sobrantes se analizará en TRL 5 |
| Imágenes oscuras y con orientaciones distintas | Figuras 7 y 8 | Sin corrección controlada | Ajustar iluminación, exposición y orientación en TRL 5 |

## 5. Resultados experimentales de captura dual

<p align="center"><strong><em>Figura 6. Recepción y guardado local de la pareja 0001 en Python.</em></strong></p>

![Terminal Python con tamaños de CAM1 y CAM2 y confirmación Pareja 0001 recibida](evidencias/capturas/04_recepcion_dual_python.png)

*Nota. La salida muestra la solicitud de dos fotografías, las cantidades recibidas, los tamaños de los JPEG, los descartes y las rutas donde se guardaron. La comunicación de este ensayo es USB serial.*

<p align="center"><strong>Tabla 6. Datos de la recepción documentada</strong></p>

| Magnitud | CAM1 | CAM2 |
|---|---:|---:|
| Bytes recibidos reportados | 16424 | 18472 |
| Bytes del JPEG guardado reportados | 14827 | 16965 |
| Bytes descartados reportados | 1597 | 1507 |
| Comprobación aritmética | 16424 = 14827 + 1597 | 18472 = 16965 + 1507 |
| Archivo reportado en la PC | `imagenes/camara1_0001.jpg` | `imagenes/camara2_0001.jpg` |
| Resolución en la previsualización | 640 × 480 | 640 × 480 |
| Imagen abierta | Figura 7 | Figura 8 |

*Nota. Los tamaños son los valores que muestra la terminal. La comprobación aritmética verifica que las sumas coinciden.*

En la pareja registrada se reportan **34896 bytes recibidos**, **31792 bytes JPEG guardados** y **3104 bytes descartados**, sumando las dos cámaras. Las sumas son coherentes. Para saber qué contenían los bytes descartados (por ejemplo encabezados o mensajes de depuración) hace falta el flujo serial sin procesar, que se registrará en TRL 5.

La evidencia documenta **una pareja completada** (pareja 0001).

### 5.1. Fotografías guardadas y calidad observada

<p align="center"><strong><em>Figura 7. Previsualización del JPEG de CAM1 en VS Code.</em></strong></p>

![Captura de pantalla de camara1_0001.jpg abierta en VS Code con imagen oscura](evidencias/capturas/05_fotografia_camara_1.png)

*Nota. Es una captura de pantalla en PNG, no el JPEG original de la cámara. Se reconoce una escena de interior con poca luz.*

<p align="center"><strong><em>Figura 8. Previsualización del JPEG de CAM2 en VS Code.</em></strong></p>

![Captura de pantalla de camara2_0001.jpg abierta en VS Code con orientación distinta](evidencias/capturas/06_fotografia_camara_2.png)

*Nota. Es una captura de pantalla en PNG, no el JPEG original. Se ve una orientación distinta y poca luz. La calibración de la orientación y de la exposición se realizará en TRL 5.*

### 5.2. Estado del MPU6050

El equipo reporta que el sensor fue detectado por I²C en la dirección `0x68` y que hizo lecturas previas con SDA en GPIO8 y SCL en GPIO7. Su función prevista es estimar la inclinación y la estabilidad del módulo. En esta etapa no se registraron lecturas junto con las cámaras. Su integración, con calibración y lecturas sincronizadas con cada captura, corresponde a TRL 5.

El MPU6050 no debe confundirse con el sensor ultrasónico que se usó como fuente de datos de prueba en la sección 5.1 del TRL3, porque ese sensor no mide aceleración.

## 6. Alcance de la validación y proyección a TRL 5

Esta etapa valida el subsistema de adquisición de imágenes en laboratorio. Para TRL 5, el equipo continuará con los siguientes puntos:

- **Repetición de las capturas.** Se registrarán los intentos, los fallos y los tiempos, además de los JPEG originales y el flujo serial sin procesar.
- **Archivos de respaldo.** Se adjuntarán el firmware final y el script `recibir_foto.py` completo, y se confirmará el bus SPI compartido con la ejecución exitosa.
- **Calidad de imagen.** Se mejorará la iluminación, la exposición y la orientación, y se probará con una malla, con bioincrustación de referencia y con agua.
- **Integración.** Se integrarán el MPU6050, LoRa y la iluminación sincronizada con la captura.
- **Energía.** Se medirán la corriente, la tensión y el consumo por captura, y se probará con panel solar y batería.
- **Carcasa y ambiente marino.** Las pruebas de sellado con agua reportadas por el equipo mostraron filtraciones, por lo que se corregirá el sellado y se probarán la estanqueidad, la presión y la inmersión.
- **Aplicativo y modelo.** Se desarrollará y evaluará el aplicativo y el modelo que estimará el porcentaje de bioincrustación.

Las limitaciones del proyecto se detallarán en el documento de TRL 5.

## 7. Plan hacia TRL 5

Los criterios de cierre son propuestas del equipo. Los valores numéricos se definirán con los docentes antes de cada ensayo.

<p align="center"><strong>Tabla 7. Pruebas planificadas para TRL 5</strong></p>

| Prioridad | Prueba | Registro necesario | Criterio de cierre propuesto |
|---|---|---|---|
| 1 | Unificar montaje, firmware y biblioteca | Esquema por señal, versiones y código completo | Una sola configuración que pueda repetirse |
| 2 | Repetir la captura dual | Número de intentos definido antes, registro completo y JPEG originales | Informar éxitos e intentos, con dos JPEG que se abren en cada pareja |
| 3 | Analizar el protocolo y los descartes | Flujo serial sin procesar y longitudes de cada trama | Explicar los bytes ajenos al JPEG y detectar transferencias incompletas |
| 4 | Comparar con luz encendida y apagada | Misma escena y distancia; imágenes originales y consumo | Medir la mejora visual y la uniformidad con un criterio acordado |
| 5 | Calibrar e integrar el MPU6050 | Lecturas con unidades y hora de cada captura | Asociar una lectura válida a cada pareja |
| 6 | Transmitir la pareja por LoRa 915 MHz | Registros del emisor y del receptor, tamaño, tiempo e integridad | Reconstruir en el receptor los dos JPEG y compararlos con el original |
| 7 | Medir la energía del conjunto | Corriente y tensión en reposo, con luz, al capturar y al transmitir | Estimar la energía por ciclo y contrastarla con la autonomía objetivo |
| 8 | Validar la carcasa y la operación acuática | Protocolo de sellado y presión, duración y revisión posterior | Documentar si hay filtraciones antes de sumergir la electrónica |
| 9 | Aplicativo y modelo | Imágenes almacenadas por fecha y datos etiquetados | Recuperar las imágenes y evaluar el modelo con referencias reales |

En cada prueba se registrará la fecha, el responsable, las versiones del firmware y del receptor, la alimentación, las condiciones de la escena, los tamaños por cámara, el resultado y la causa del fallo.

## 8. Conclusiones

1. Se integró y se probó en laboratorio el subsistema de adquisición de imágenes de LanternGuard: dos cámaras Arducam Mega controladas por un ESP32-S3, con recepción de las fotografías en una computadora por USB serial.
2. Las dos cámaras iniciaron correctamente y se recibió la pareja 0001, con 14827 bytes de JPEG de CAM1 y 16965 bytes de CAM2. Ambas imágenes se abrieron en VS Code con una resolución de 640 × 480.
3. Los dos anillos LED se encendieron en el montaje de banco. El acelerómetro MPU6050 y la comunicación LoRa cuentan con ensayos previos independientes, que se integrarán al montaje en TRL 5.
4. Según la Directiva N.º 001-2022-CONCYTEC-P, estos resultados corresponden a TRL 4: prototipo con componentes básicos integrados, probado en laboratorio mediante pruebas de baja fidelidad (Tabla 1).
5. En TRL 5 se integrará el prototipo completo (MPU6050, LoRa, iluminación sincronizada y carcasa) y se probará en condiciones cercanas a las reales, con pruebas de alta fidelidad (Tabla 7).

## 9. Trazabilidad y fuentes del proyecto

<p align="center"><strong>Tabla 8. Relación entre los antecedentes y los resultados de esta entrega</strong></p>

| Fuente | Aporte | Relación con TRL4 |
|---|---|---|
| [TRL3 — documento principal](../TRL3%20-%20LanternGuard/Readme.md) | Simulaciones y pruebas de banco; reconstrucción local de imágenes | Antecedente que se conserva sin cambios |
| [TRL3 — integración electrónica y software](../TRL3%20-%20LanternGuard/Integracion_electronica_y_software.md) | Bitácora previa con la captura dual pendiente y ensayos LoRa separados | La recepción local de una pareja actualiza el estado de la captura dual |
| Instrucciones del equipo en el ZIP de entrega | Materiales, conexiones reportadas, pruebas previas y límites | Fuente de los parámetros de montaje |
| Figuras 1 a 8 | Fotografías, capturas de Arduino, de Python y de VS Code | Evidencia de banco, de inicio de cámaras y de recepción |
| ZIP técnico de referencia | Variante de diagnóstico con dos buses SPI | Referencia de diagnóstico; no es el firmware final |
| Directiva N.º 001-2022-CONCYTEC-P, Anexo 1 | Definición e indicadores de TRL 4 y TRL 5 | Criterios usados en la Tabla 1 |

### 9.1. Inventario de evidencias versionadas

| Figura | Archivo original recibido | Tipo |
|---|---|---|
| 1 | [01_montaje_general.jpg](evidencias/fotos/01_montaje_general.jpg) | Fotografía del banco |
| 2 | [02_montaje_protoboard.jpg](evidencias/fotos/02_montaje_protoboard.jpg) | Fotografía complementaria |
| 3 | [03_anillos_led_funcionando.jpg](evidencias/fotos/03_anillos_led_funcionando.jpg) | Fotografía del encendido |
| 4 | [07_inicializacion_doble.png](evidencias/capturas/07_inicializacion_doble.png) | Captura con el último mensaje de CAM1 |
| 5 | [08_pruebas_arduino.png](evidencias/capturas/08_pruebas_arduino.png) | Captura con ambas cámaras listas |
| 6 | [04_recepcion_dual_python.png](evidencias/capturas/04_recepcion_dual_python.png) | Captura de la recepción serial |
| 7 | [05_fotografia_camara_1.png](evidencias/capturas/05_fotografia_camara_1.png) | Previsualización; no es el JPEG original |
| 8 | [06_fotografia_camara_2.png](evidencias/capturas/06_fotografia_camara_2.png) | Previsualización; no es el JPEG original |

Los ocho archivos se conservan sin recortes ni cambios respecto al ZIP recibido.
