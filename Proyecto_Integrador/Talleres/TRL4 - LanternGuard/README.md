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

> **Resumen del nivel alcanzado.** En esta etapa se integró y se probó en laboratorio el **subsistema de adquisición de imágenes** de LanternGuard: dos cámaras Arducam Mega controladas por un ESP32-S3, con recepción y almacenamiento de las fotografías en una computadora mediante **USB serial**, y con dos anillos LED comprobados en banco. Son pruebas de baja fidelidad, propias de TRL 4. La integración completa del prototipo (acelerómetro, LoRa, carcasa) y las pruebas en condiciones cercanas a las reales corresponden a TRL 5.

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

### 1.1. Evidencia

La evidencia de esta etapa consta de tres fotografías del montaje en banco y cinco capturas de pantalla de Arduino IDE, de la terminal de Python y de VS Code (sección 9.1).

### 1.2. Correspondencia con los criterios de TRL 4

Este trabajo se apoya en la Directiva N.º 001-2022-CONCYTEC-P (Anexo 1), que define los niveles de madurez tecnológica así:

- **TRL 4: validación tecnológica en entorno de laboratorio, con pruebas de baja fidelidad.** Se desarrolla un prototipo con componentes básicos integrados, que se prueba en un ambiente simulado, con resultados que ponen a prueba sus principales características. Sus indicadores son los resultados de ensayos a nivel laboratorio, el prototipo funcional con componentes básicos integrados y las pruebas de baja fidelidad.
- **TRL 5: validación tecnológica con pruebas de alta fidelidad.** La tecnología se prueba con todos sus componentes integrados, en un ambiente simulado cercano al real y con pruebas de sus características completas.

En ingeniería, TRL 4 se apoya además en pruebas de configuración del sistema y del entorno, y en la trazabilidad de los resultados. Por eso la sección 3 describe el montaje y el entorno de prueba, y las secciones 4, 5 y 9 registran los resultados y sus fuentes.

Para TRL 4, el equipo definió como **componentes básicos** los del subsistema de adquisición: el controlador ESP32-S3, las dos cámaras Arducam Mega y la recepción en la PC. Los anillos LED se comprobaron en el mismo montaje de banco. El acelerómetro, la comunicación LoRa y la carcasa se integrarán en TRL 5. Dentro de la metodología VDI 2206 del proyecto, esta etapa corresponde a la integración y verificación del subsistema de adquisición.

<p align="center"><strong>Tabla 1. Correspondencia con los indicadores de TRL 4</strong></p>

<div align="center">
<table>
<thead>
<tr>
<th align="center">Criterio de la Directiva</th>
<th align="center">Evidencia de este documento</th>
<th align="center">Estado</th>
<th align="center">Siguiente paso (TRL 5)</th>
</tr>
</thead>
<tbody>
<tr>
<td align="center">Prototipo con componentes básicos integrados</td>
<td align="center">ESP32-S3, dos Arducam Mega y PC por USB serial (Figuras 5 a 8). Anillos LED en el montaje (Figura 3)</td>
<td align="center">Cumple</td>
<td align="center">Integrar MPU6050, LoRa y LED sincronizado con la captura</td>
</tr>
<tr>
<td align="center">Prueba en ambiente simulado</td>
<td align="center">Banco de laboratorio en seco con una escena de interior (Figuras 1, 2, 7 y 8)</td>
<td align="center">Cumple en laboratorio</td>
<td align="center">Probar con una linterna o malla en condiciones cercanas a las reales</td>
</tr>
<tr>
<td align="center">Resultados que ponen a prueba las principales características</td>
<td align="center">Captura y recepción de una pareja de imágenes de dos cámaras (Tabla 6)</td>
<td align="center">Cumple en laboratorio</td>
<td align="center">Repetir las capturas y evaluar la calidad de imagen para inspección</td>
</tr>
<tr>
<td align="center">Resultados de ensayos a nivel laboratorio</td>
<td align="center">Figuras 4 a 8 y Tablas 5 y 6</td>
<td align="center">Cumple</td>
<td align="center">Adjuntar los JPEG originales, el firmware final y una bitácora con fechas</td>
</tr>
<tr>
<td align="center">Pruebas de baja fidelidad</td>
<td align="center">Montaje provisional en protoboard</td>
<td align="center">Cumple</td>
<td align="center">Pruebas de alta fidelidad con el prototipo ensamblado</td>
</tr>
</tbody>
</table>
</div>

<p align="center"><em>Nota. La correspondencia se refiere al subsistema de adquisición de imágenes.</em></p>

## 2. Arquitectura prevista y arquitectura ensayada

**Arquitectura de campo prevista.** Dos cámaras con anillos de iluminación se ubicarán en lados opuestos de una linterna de cultivo, con disposición diagonal mediante soportes, sobre una estructura sumergible. Un controlador recibirá las imágenes y las lecturas del acelerómetro. Un cable llevará los datos hasta una boya con controlador, módulo LoRa de 915 MHz y alimentación con panel solar y batería. La estación en tierra recibirá los datos. Un aplicativo almacenará las imágenes y, en una fase posterior, un modelo estimará la bioincrustación y detectará roturas. La captura cada 15 días es el objetivo de operación.

**Arquitectura ensayada en TRL 4.** Dos Arducam Mega → ESP32-S3 → USB serial → programa Python en PC → archivos JPEG → previsualización en VS Code. El registro muestra que se recibió primero la imagen de CAM1 y después la de CAM2.

<p align="center"><strong>Tabla 2. Estado por subsistema</strong></p>

<div align="center">
<table>
<thead>
<tr>
<th align="center">Subsistema o enlace</th>
<th align="center">Evidencia disponible</th>
<th align="center">Resultado en TRL 4</th>
<th align="center">Siguiente etapa (TRL 5)</th>
</tr>
</thead>
<tbody>
<tr>
<td align="center">Dos cámaras y ESP32-S3</td>
<td align="center">Figuras 4 a 8</td>
<td align="center">Las dos cámaras iniciaron y se recibió una pareja de JPEG en la PC</td>
<td align="center">Repetir la prueba, comprobar su estabilidad y adjuntar el firmware final</td>
</tr>
<tr>
<td align="center">Dos anillos LED</td>
<td align="center">Figura 3</td>
<td align="center">Los dos anillos se encendieron en banco</td>
<td align="center">Sincronizar con la captura y medir consumo y calidad de luz</td>
</tr>
<tr>
<td align="center">MPU6050</td>
<td align="center">Pruebas I²C previas</td>
<td align="center">Detección y lecturas en pruebas independientes</td>
<td align="center">Integrar con las cámaras, con calibración y registro de lecturas</td>
</tr>
<tr>
<td align="center">Enlace USB serial al PC</td>
<td align="center">Figura 6</td>
<td align="center">Se recibieron y guardaron las imágenes de CAM1 y CAM2</td>
<td align="center">Definir el protocolo completo y la recuperación ante fallos</td>
</tr>
<tr>
<td align="center">LoRa 915 MHz</td>
<td align="center">Ensayos independientes de TRL3</td>
<td align="center">Comunicación probada por separado</td>
<td align="center">Transmitir la pareja de imágenes hasta una estación en tierra</td>
</tr>
<tr>
<td align="center">Boya, panel y batería</td>
<td align="center">Arquitectura objetivo</td>
<td align="center">Diseño previsto</td>
<td align="center">Medir autonomía y balance de energía</td>
</tr>
<tr>
<td align="center">Aplicativo e IA</td>
<td align="center">Objetivo de desarrollo</td>
<td align="center">Fuera del alcance de TRL 4</td>
<td align="center">Almacenamiento integrado y evaluación con datos reales</td>
</tr>
<tr>
<td align="center">Carcasa y operación marina</td>
<td align="center">Pruebas de sellado con agua, con filtraciones</td>
<td align="center">Carcasa en desarrollo</td>
<td align="center">Corregir el sellado y probar presión, corrosión e inmersión</td>
</tr>
</tbody>
</table>
</div>

## 3. Materiales, entorno y montaje

<p align="center"><strong>Tabla 3. Componentes y herramientas de las pruebas</strong></p>

<div align="center">
<table>
<thead>
<tr>
<th align="center">Elemento</th>
<th align="center">Cantidad o configuración</th>
<th align="center">Función y observación</th>
</tr>
</thead>
<tbody>
<tr>
<td align="center">ESP32-S3 Dev Module</td>
<td align="center">1 controlador de banco</td>
<td align="center">Adquisición de imágenes. Es distinto de la placa Heltec usada en los ensayos LoRa</td>
</tr>
<tr>
<td align="center">Arducam Mega</td>
<td align="center">2 módulos de 5 MP</td>
<td align="center">CAM1 y CAM2. En la prueba, las imágenes se visualizaron a 640 × 480</td>
</tr>
<tr>
<td align="center">Anillos WS2812B</td>
<td align="center">2 anillos de 8 LED</td>
<td align="center">Iluminación auxiliar. Datos en GPIO4 y GPIO5</td>
</tr>
<tr>
<td align="center">MPU6050</td>
<td align="center">Sensor usado en pruebas previas</td>
<td align="center">Mide aceleración e inclinación</td>
</tr>
<tr>
<td align="center">Protoboard y cables</td>
<td align="center">Montaje provisional</td>
<td align="center">Distribuyen las señales y la alimentación</td>
</tr>
<tr>
<td align="center">PC, USB y Arduino IDE</td>
<td align="center">Arduino IDE 2.3.11</td>
<td align="center">Programación. Selección ESP32S3 Dev Module, COM13 y 115200 baudios</td>
</tr>
<tr>
<td align="center">Python y VS Code</td>
<td align="center">Script <code>recibir_foto.py</code></td>
<td align="center">Solicita, recibe y guarda las fotografías</td>
</tr>
</tbody>
</table>
</div>

<p align="center"><strong><em>Figura 1. Vista general del montaje electrónico en banco.</em></strong></p>

<p align="center"><img src="evidencias/fotos/01_montaje_general.jpg" alt="Montaje general sobre mesa con cableado, protoboard y dos anillos"></p>

<p align="center"><em>Nota. Distribución provisional de los componentes en banco, sin encapsular ni sumergir.</em></p>

<p align="center"><strong><em>Figura 2. Detalle del controlador y las conexiones en protoboard.</em></strong></p>

<p align="center"><img src="evidencias/fotos/02_montaje_protoboard.jpg" alt="Controlador y conexiones provisionales en protoboard"></p>

<p align="center"><em>Nota. Detalle del controlador ESP32-S3 y de las conexiones provisionales.</em></p>

### 3.1. Conexiones de referencia

<p align="center"><strong>Tabla 4. Conexiones del montaje de referencia</strong></p>

<div align="center">
<table>
<thead>
<tr>
<th align="center">Dispositivo</th>
<th align="center">Señal</th>
<th align="center">GPIO o conexión</th>
</tr>
</thead>
<tbody>
<tr>
<td align="center">Ambas cámaras, bus compartido</td>
<td align="center">SCK</td>
<td align="center">GPIO12</td>
</tr>
<tr>
<td align="center">Ambas cámaras, bus compartido</td>
<td align="center">MISO</td>
<td align="center">GPIO13</td>
</tr>
<tr>
<td align="center">Ambas cámaras, bus compartido</td>
<td align="center">MOSI</td>
<td align="center">GPIO11</td>
</tr>
<tr>
<td align="center">CAM1</td>
<td align="center">CS independiente</td>
<td align="center">GPIO10</td>
</tr>
<tr>
<td align="center">CAM2</td>
<td align="center">CS independiente</td>
<td align="center">GPIO21</td>
</tr>
<tr>
<td align="center">Cámaras</td>
<td align="center">Alimentación y referencia</td>
<td align="center">5 V y GND común</td>
</tr>
<tr>
<td align="center">Anillo 1</td>
<td align="center">Datos</td>
<td align="center">GPIO4</td>
</tr>
<tr>
<td align="center">Anillo 2</td>
<td align="center">Datos</td>
<td align="center">GPIO5</td>
</tr>
<tr>
<td align="center">MPU6050, pruebas previas</td>
<td align="center">SDA / SCL</td>
<td align="center">GPIO8 / GPIO7</td>
</tr>
<tr>
<td align="center">MPU6050, pruebas previas</td>
<td align="center">Dirección I²C</td>
<td align="center">0x68</td>
</tr>
</tbody>
</table>
</div>

<p align="center"><em>Nota. Configuración de referencia del montaje de laboratorio. El esquema definitivo se presentará junto con el firmware final.</em></p>

## 4. Metodología y secuencia experimental

A continuación se describe la secuencia seguida en el laboratorio.

1. **Montaje físico.** Se conectaron el controlador y los periféricos sobre una protoboard con cables (Figuras 1 y 2).
2. **Prueba de iluminación.** Se encendieron los dos anillos LED (Figura 3).
3. **Diagnóstico de inicio.** Se agregaron mensajes de SPI y de inicio de cada cámara. La Figura 4 termina en `[CAM1] Inicializando`, sin un resultado final.
4. **Revisión de SPI y CS.** Tras los bloqueos y reinicios, se revisaron la selección de SPI y CS y las conexiones.
5. **Inicio de las dos cámaras.** CAM1 y CAM2 devuelven `0` y el programa muestra `[SISTEMA] AMBAS CAMARAS LISTAS` (Figura 5).
6. **Recepción local.** El programa Python pide dos fotografías, recibe sus datos por USB serial, guarda los JPEG e indica los bytes descartados. La terminal confirma `[LISTO] Pareja 0001 recibida` (Figura 6).
7. **Revisión visual.** Se abren `camara1_0001.jpg` y `camara2_0001.jpg` en VS Code, con 640 × 480 en las previsualizaciones (Figuras 7 y 8).
8. **Opción de repetir.** La terminal ofrece `ENTER - Capturar ambas camaras` y `S - Salir`.

### 4.1. Validación visual de la iluminación

<p align="center"><strong><em>Figura 3. Dos anillos LED encendidos en el banco.</em></strong></p>

<p align="center"><img src="evidencias/fotos/03_anillos_led_funcionando.jpg" alt="Dos anillos LED iluminados en el montaje experimental"></p>

<p align="center"><em>Nota. Los dos anillos emiten luz. La medición de iluminancia, consumo y temperatura, y la sincronización con las cámaras, se realizarán en TRL 5.</em></p>

### 4.2. Inicio de las cámaras

<p align="center"><strong><em>Figura 4. Diagnóstico inicial sin confirmación de arranque de CAM1.</em></strong></p>

<p align="center"><img src="evidencias/capturas/07_inicializacion_doble.png" alt="Arduino IDE con SPI preparado y último mensaje CAM1 Inicializando"></p>

<p align="center"><em>Nota. La consola muestra <code>PI LOM - PRUEBA SPI</code>, <code>[SPI] Preparado</code> y <code>[CAM1] Inicializando</code>. Corresponde al diagnóstico previo, antes de que iniciaran las dos cámaras.</em></p>

<p align="center"><strong><em>Figura 5. Inicio correcto de las dos cámaras en un ensayo posterior.</em></strong></p>

<p align="center"><img src="evidencias/capturas/08_pruebas_arduino.png" alt="Monitor serial con CAM1 Resultado 0, CAM2 Resultado 0 y ambas cámaras listas"></p>

<p align="center"><em>Nota. La consola muestra <code>[CAM1] Resultado: 0</code>, <code>[CAM2] Resultado: 0</code> y <code>[SISTEMA] AMBAS CAMARAS LISTAS</code>. El código visible compara los estados con <code>CAM_ERR_SUCCESS</code>.</em></p>

<p align="center"><strong>Tabla 5. Puesta en marcha de las cámaras</strong></p>

<div align="center">
<table>
<thead>
<tr>
<th align="center">Situación</th>
<th align="center">Evidencia</th>
<th align="center">Acción</th>
<th align="center">Resultado</th>
</tr>
</thead>
<tbody>
<tr>
<td align="center">Reinicios o bloqueo durante <code>begin()</code></td>
<td align="center">Registro del equipo y bitácora previa de TRL3</td>
<td align="center">Revisión del cableado, de la selección SPI/CS y de los mensajes de diagnóstico</td>
<td align="center">Continuó la puesta en marcha con nuevos diagnósticos</td>
</tr>
<tr>
<td align="center">Último mensaje visible en CAM1</td>
<td align="center">Figura 4</td>
<td align="center">Diagnósticos de inicio sucesivos</td>
<td align="center">Sin resultado de CAM1 ni de CAM2 en esa captura</td>
</tr>
<tr>
<td align="center">Inicio de ambas cámaras</td>
<td align="center">Figura 5</td>
<td align="center">Versión posterior del ensayo</td>
<td align="center">Dos resultados <code>0</code>: ambas cámaras listas</td>
</tr>
<tr>
<td align="center">Datos recibidos que no forman parte del JPEG guardado</td>
<td align="center">Figura 6</td>
<td align="center">Python identifica el JPEG y descarta el resto</td>
<td align="center">Se guardan archivos que pueden verse; el análisis de los bytes sobrantes se hará en TRL 5</td>
</tr>
<tr>
<td align="center">Imágenes oscuras y con orientaciones distintas</td>
<td align="center">Figuras 7 y 8</td>
<td align="center">Sin corrección controlada</td>
<td align="center">Ajuste de iluminación, exposición y orientación en TRL 5</td>
</tr>
</tbody>
</table>
</div>

## 5. Resultados experimentales de captura dual

<p align="center"><strong><em>Figura 6. Recepción y guardado local de la pareja 0001 en Python.</em></strong></p>

<p align="center"><img src="evidencias/capturas/04_recepcion_dual_python.png" alt="Terminal Python con tamaños de CAM1 y CAM2 y confirmación Pareja 0001 recibida"></p>

<p align="center"><em>Nota. La salida muestra la solicitud de dos fotografías, las cantidades recibidas, los tamaños de los JPEG, los descartes y las rutas donde se guardaron. La comunicación de este ensayo es USB serial.</em></p>

<p align="center"><strong>Tabla 6. Datos de la recepción de la pareja 0001</strong></p>

<div align="center">
<table>
<thead>
<tr>
<th align="center">Magnitud</th>
<th align="center">CAM1</th>
<th align="center">CAM2</th>
</tr>
</thead>
<tbody>
<tr>
<td align="center">Bytes recibidos</td>
<td align="center">16424</td>
<td align="center">18472</td>
</tr>
<tr>
<td align="center">Bytes del JPEG guardado</td>
<td align="center">14827</td>
<td align="center">16965</td>
</tr>
<tr>
<td align="center">Bytes descartados</td>
<td align="center">1597</td>
<td align="center">1507</td>
</tr>
<tr>
<td align="center">Comprobación aritmética</td>
<td align="center">16424 = 14827 + 1597</td>
<td align="center">18472 = 16965 + 1507</td>
</tr>
<tr>
<td align="center">Archivo en la PC</td>
<td align="center"><code>imagenes/camara1_0001.jpg</code></td>
<td align="center"><code>imagenes/camara2_0001.jpg</code></td>
</tr>
<tr>
<td align="center">Resolución en la previsualización</td>
<td align="center">640 × 480</td>
<td align="center">640 × 480</td>
</tr>
<tr>
<td align="center">Imagen abierta</td>
<td align="center">Figura 7</td>
<td align="center">Figura 8</td>
</tr>
</tbody>
</table>
</div>

<p align="center"><em>Nota. Valores tomados de la terminal de Python (Figura 6).</em></p>

En la pareja 0001 se recibieron **34896 bytes**, de los cuales **31792 bytes** corresponden a los JPEG guardados y **3104 bytes** se descartaron, sumando las dos cámaras. Las sumas son coherentes. El análisis del contenido de los bytes descartados, por ejemplo encabezados o mensajes de depuración, se realizará en TRL 5.

La evidencia documenta **una pareja completada** (pareja 0001).

### 5.1. Fotografías guardadas

<p align="center"><strong><em>Figura 7. Previsualización del JPEG de CAM1 en VS Code.</em></strong></p>

<p align="center"><img src="evidencias/capturas/05_fotografia_camara_1.png" alt="Captura de pantalla de camara1_0001.jpg abierta en VS Code con imagen oscura"></p>

<p align="center"><em>Nota. Previsualización del archivo <code>camara1_0001.jpg</code> en VS Code (captura de pantalla). Se reconoce una escena de interior con poca luz.</em></p>

<p align="center"><strong><em>Figura 8. Previsualización del JPEG de CAM2 en VS Code.</em></strong></p>

<p align="center"><img src="evidencias/capturas/06_fotografia_camara_2.png" alt="Captura de pantalla de camara2_0001.jpg abierta en VS Code con orientación distinta"></p>

<p align="center"><em>Nota. Previsualización del archivo <code>camara2_0001.jpg</code> en VS Code (captura de pantalla). Se ve una orientación distinta y poca luz. La calibración de la orientación y de la exposición se realizará en TRL 5.</em></p>

### 5.2. Estado del MPU6050

El sensor MPU6050 se probó antes por separado: se detectó por I²C en la dirección `0x68` y se hicieron lecturas con SDA en GPIO8 y SCL en GPIO7. Su función prevista es estimar la inclinación y la estabilidad del módulo. En esta etapa no se tomaron lecturas junto con las cámaras. Su integración, con calibración y lecturas sincronizadas con cada captura, corresponde a TRL 5.

El MPU6050 es distinto del sensor ultrasónico que se usó como fuente de datos de prueba en la sección 5.1 del TRL3, ya que ese sensor no mide aceleración.

## 6. Alcance de la validación y proyección a TRL 5

Esta etapa valida el subsistema de adquisición de imágenes en laboratorio. Para TRL 5, el equipo continuará con los siguientes puntos:

- **Repetición de las capturas.** Se registrarán los intentos, los fallos y los tiempos, además de los JPEG originales y el flujo serial sin procesar.
- **Archivos de respaldo.** Se adjuntarán el firmware final y el script `recibir_foto.py` completo, y se confirmará el bus SPI compartido con la ejecución exitosa.
- **Calidad de imagen.** Se mejorará la iluminación, la exposición y la orientación, y se probará con una malla, con bioincrustación de referencia y con agua.
- **Integración.** Se integrarán el MPU6050, LoRa y la iluminación sincronizada con la captura.
- **Energía.** Se medirán la corriente, la tensión y el consumo por captura, y se probará con panel solar y batería.
- **Carcasa y ambiente marino.** Se corregirá el sellado, porque las pruebas con agua mostraron filtraciones, y se probarán la estanqueidad, la presión y la inmersión.
- **Aplicativo y modelo.** Se desarrollará y evaluará el aplicativo y el modelo que estimará el porcentaje de bioincrustación.

## 7. Plan hacia TRL 5

Los criterios de cierre son propuestos; los valores numéricos se definirán antes de cada ensayo.

<p align="center"><strong>Tabla 7. Pruebas planificadas para TRL 5</strong></p>

<div align="center">
<table>
<thead>
<tr>
<th align="center">Prioridad</th>
<th align="center">Prueba</th>
<th align="center">Registro necesario</th>
<th align="center">Criterio de cierre propuesto</th>
</tr>
</thead>
<tbody>
<tr>
<td align="center">1</td>
<td align="center">Unificar montaje, firmware y biblioteca</td>
<td align="center">Esquema por señal, versiones y código completo</td>
<td align="center">Una sola configuración que pueda repetirse</td>
</tr>
<tr>
<td align="center">2</td>
<td align="center">Repetir la captura dual</td>
<td align="center">Número de intentos definido antes, registro completo y JPEG originales</td>
<td align="center">Informar éxitos e intentos, con dos JPEG que se abren en cada pareja</td>
</tr>
<tr>
<td align="center">3</td>
<td align="center">Analizar el protocolo y los descartes</td>
<td align="center">Flujo serial sin procesar y longitudes de cada trama</td>
<td align="center">Explicar los bytes ajenos al JPEG y detectar transferencias incompletas</td>
</tr>
<tr>
<td align="center">4</td>
<td align="center">Comparar con luz encendida y apagada</td>
<td align="center">Misma escena y distancia; imágenes originales y consumo</td>
<td align="center">Medir la mejora visual y la uniformidad con un criterio acordado</td>
</tr>
<tr>
<td align="center">5</td>
<td align="center">Calibrar e integrar el MPU6050</td>
<td align="center">Lecturas con unidades y hora de cada captura</td>
<td align="center">Asociar una lectura válida a cada pareja</td>
</tr>
<tr>
<td align="center">6</td>
<td align="center">Transmitir la pareja por LoRa 915 MHz</td>
<td align="center">Registros del emisor y del receptor, tamaño, tiempo e integridad</td>
<td align="center">Reconstruir en el receptor los dos JPEG y compararlos con el original</td>
</tr>
<tr>
<td align="center">7</td>
<td align="center">Medir la energía del conjunto</td>
<td align="center">Corriente y tensión en reposo, con luz, al capturar y al transmitir</td>
<td align="center">Estimar la energía por ciclo y contrastarla con la autonomía objetivo</td>
</tr>
<tr>
<td align="center">8</td>
<td align="center">Validar la carcasa y la operación acuática</td>
<td align="center">Protocolo de sellado y presión, duración y revisión posterior</td>
<td align="center">Documentar si hay filtraciones antes de sumergir la electrónica</td>
</tr>
<tr>
<td align="center">9</td>
<td align="center">Aplicativo y modelo</td>
<td align="center">Imágenes almacenadas por fecha y datos etiquetados</td>
<td align="center">Recuperar las imágenes y evaluar el modelo con referencias reales</td>
</tr>
</tbody>
</table>
</div>

En cada prueba se registrará la fecha, el responsable, las versiones del firmware y del receptor, la alimentación, las condiciones de la escena, los tamaños por cámara, el resultado y la causa del fallo.

## 8. Conclusiones

1. Se integró y se probó en laboratorio el subsistema de adquisición de imágenes de LanternGuard: dos cámaras Arducam Mega controladas por un ESP32-S3, con recepción de las fotografías en una computadora por USB serial.
2. Las dos cámaras iniciaron correctamente y se recibió la pareja 0001, con 14827 bytes de JPEG de CAM1 y 16965 bytes de CAM2. Ambas imágenes se abrieron en VS Code con una resolución de 640 × 480.
3. Los dos anillos LED se encendieron en el montaje de banco. El acelerómetro MPU6050 y la comunicación LoRa cuentan con ensayos previos independientes, que se integrarán al montaje en TRL 5.
4. Según la Directiva N.º 001-2022-CONCYTEC-P, estos resultados corresponden a TRL 4: prototipo con componentes básicos integrados, probado en laboratorio mediante pruebas de baja fidelidad (Tabla 1).
5. En TRL 5 se integrará el prototipo completo (MPU6050, LoRa, iluminación sincronizada y carcasa) y se probará en condiciones cercanas a las reales, con pruebas de alta fidelidad (Tabla 7).

## 9. Trazabilidad y fuentes del proyecto

<p align="center"><strong>Tabla 8. Relación entre los antecedentes y los resultados de esta entrega</strong></p>

<div align="center">
<table>
<thead>
<tr>
<th align="center">Fuente</th>
<th align="center">Aporte</th>
<th align="center">Relación con TRL4</th>
</tr>
</thead>
<tbody>
<tr>
<td align="center"><a href="../TRL3%20-%20LanternGuard/Readme.md">TRL3 — documento principal</a></td>
<td align="center">Simulaciones y pruebas de banco; reconstrucción local de imágenes</td>
<td align="center">Antecedente de esta etapa</td>
</tr>
<tr>
<td align="center"><a href="../TRL3%20-%20LanternGuard/Integracion_electronica_y_software.md">TRL3 — integración electrónica y software</a></td>
<td align="center">Bitácora previa con la captura dual pendiente y ensayos LoRa separados</td>
<td align="center">La recepción local de una pareja actualiza el estado de la captura dual</td>
</tr>
<tr>
<td align="center">Instrucciones de montaje del equipo</td>
<td align="center">Materiales, conexiones y pruebas previas</td>
<td align="center">Fuente de los parámetros de montaje</td>
</tr>
<tr>
<td align="center">Figuras 1 a 8</td>
<td align="center">Fotografías, capturas de Arduino, de Python y de VS Code</td>
<td align="center">Evidencia de banco, de inicio de cámaras y de recepción</td>
</tr>
<tr>
<td align="center">Material técnico de diagnóstico</td>
<td align="center">Variante de dos buses SPI</td>
<td align="center">Referencia de diagnóstico; no es el firmware final</td>
</tr>
<tr>
<td align="center">Directiva N.º 001-2022-CONCYTEC-P, Anexo 1</td>
<td align="center">Definición e indicadores de TRL 4 y TRL 5</td>
<td align="center">Criterios usados en la Tabla 1</td>
</tr>
</tbody>
</table>
</div>

### 9.1. Inventario de evidencias

<p align="center"><strong>Tabla 9. Inventario de evidencias</strong></p>

<div align="center">
<table>
<thead>
<tr>
<th align="center">Figura</th>
<th align="center">Archivo</th>
<th align="center">Tipo</th>
</tr>
</thead>
<tbody>
<tr>
<td align="center">1</td>
<td align="center"><a href="evidencias/fotos/01_montaje_general.jpg">01_montaje_general.jpg</a></td>
<td align="center">Fotografía del banco</td>
</tr>
<tr>
<td align="center">2</td>
<td align="center"><a href="evidencias/fotos/02_montaje_protoboard.jpg">02_montaje_protoboard.jpg</a></td>
<td align="center">Fotografía complementaria</td>
</tr>
<tr>
<td align="center">3</td>
<td align="center"><a href="evidencias/fotos/03_anillos_led_funcionando.jpg">03_anillos_led_funcionando.jpg</a></td>
<td align="center">Fotografía del encendido</td>
</tr>
<tr>
<td align="center">4</td>
<td align="center"><a href="evidencias/capturas/07_inicializacion_doble.png">07_inicializacion_doble.png</a></td>
<td align="center">Captura con el último mensaje de CAM1</td>
</tr>
<tr>
<td align="center">5</td>
<td align="center"><a href="evidencias/capturas/08_pruebas_arduino.png">08_pruebas_arduino.png</a></td>
<td align="center">Captura con ambas cámaras listas</td>
</tr>
<tr>
<td align="center">6</td>
<td align="center"><a href="evidencias/capturas/04_recepcion_dual_python.png">04_recepcion_dual_python.png</a></td>
<td align="center">Captura de la recepción serial</td>
</tr>
<tr>
<td align="center">7</td>
<td align="center"><a href="evidencias/capturas/05_fotografia_camara_1.png">05_fotografia_camara_1.png</a></td>
<td align="center">Previsualización de la imagen de CAM1</td>
</tr>
<tr>
<td align="center">8</td>
<td align="center"><a href="evidencias/capturas/06_fotografia_camara_2.png">06_fotografia_camara_2.png</a></td>
<td align="center">Previsualización de la imagen de CAM2</td>
</tr>
</tbody>
</table>
</div>
