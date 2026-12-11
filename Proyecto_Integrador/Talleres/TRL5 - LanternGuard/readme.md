<h1 align="center">LanternGuard</h1>

<h2 align="center">TRL 5 — Validación tecnológica en entorno de laboratorio, pruebas de alta fidelidad</h2>

<p align="center"><strong>Prototipo integrado con boya y panel solar, módulo sumergible con dos cámaras Arducam Mega y malla de prueba.</strong></p>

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
        <td align="center"><strong>Proyecto</strong></td>
        <td align="center">LanternGuard</td>
      </tr>
      <tr>
        <td align="center"><strong>Curso</strong></td>
        <td align="center">Proyecto Integrador</td>
      </tr>
      <tr>
        <td align="center"><strong>Docentes</strong></td>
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
        <td align="center"><strong>Integrantes</strong></td>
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
        <td align="center"><strong>Periodo académico</strong></td>
        <td align="center">2026-2</td>
      </tr>
    </tbody>
  </table>
</div>

---

> **Resumen del nivel alcanzado.** En esta etapa se ensambló el **prototipo integrado** de LanternGuard a escala: una boya con panel solar y flotadores, un cable multihilo y un módulo sumergible con dos cámaras Arducam Mega, junto a una malla de prueba. El prototipo se probó en laboratorio, sin agua, con las imágenes enviadas por **LoRa** hasta el receptor en tres pruebas exitosas, y el prototipo integrado se muestra en video (Figura 3). Son pruebas de alta fidelidad, propias de TRL 5. La prueba con agua depende de mejorar el sellado de la carcasa. La validación en el mar o en una linterna de cultivo real, la medición de autonomía y el modelo de detección de bioincrustación corresponden a etapas posteriores.

## 1. Introducción y objetivo

LanternGuard es un sistema para monitorear la bioincrustación en linternas de cultivo de concha de abanico (*Argopecten purpuratus*), en apoyo al ODS 14 (vida submarina). El sistema obtiene imágenes de dos ángulos de la linterna y mide la inclinación del módulo, para apoyar las decisiones de mantenimiento.

En el [TRL 4](../TRL4%20-%20LanternGuard/README.md) se probó en banco el subsistema de adquisición de imágenes: dos cámaras, un ESP32-S3 y la recepción de los JPEG en una computadora. El objetivo de esta etapa fue pasar de ese montaje provisional a un **prototipo a escala con todos sus componentes integrados** y probarlo en un ambiente simulado cercano al real. Para ello, las dos cámaras y el ESP32-S3 se incorporaron al prototipo y se sumó la comunicación LoRa entre el módulo y el receptor.

**Pregunta que guió la etapa:** ¿puede el prototipo integrado de LanternGuard (boya, cable, módulo sumergible y cámaras) cumplir sus funciones principales en un ambiente de laboratorio cercano al real?

**Producto mínimo viable (PMV) de TRL 5:** un prototipo a escala, ensamblado y estandarizado, que captura imágenes de dos ángulos de una malla de prueba y entrega los datos al receptor.

**Resultados principales**

- Se ensambló el prototipo integrado: boya con panel solar y flotadores, cable multihilo, módulo sumergible con dos brazos para las cámaras y malla de prueba (Figuras 1 y 2).
- Se probó el conjunto en laboratorio y las imágenes llegaron al receptor por LoRa en tres pruebas exitosas (Figura 3 y Tabla 4).
- La carcasa de PETG, con tres piezas impresas, aún no se probó con agua por el riesgo de filtraciones (sección 7).
- Se documentó el paquete tecnológico disponible del prototipo (Tabla 5).
- Se identificaron las limitaciones del proyecto para las etapas siguientes (sección 7).

<h3>&emsp;&emsp;1.1. Correspondencia con los criterios de TRL 5</h3>

Este trabajo se apoya en la Directiva N.º 001-2022-CONCYTEC-P (Anexo 1), que define así el nivel:

- **TRL 5: validación tecnológica en entorno de laboratorio, con pruebas de alta fidelidad.** Se desarrolla la tecnología con los componentes integrados para ser validados. Considera prototipos a escala en un ambiente simulado cercano al real, con pruebas de sus características completas. En este nivel el paquete tecnológico adquiere importancia.

<p align="center"><strong>Tabla 1. Correspondencia con los indicadores de TRL 5</strong></p>

<div align="center">
<table>
<thead>
<tr>
<th align="center">Indicador</th>
<th align="center">Evidencia de este documento</th>
<th align="center">Estado</th>
<th align="center">Siguiente paso (TRL 6)</th>
</tr>
</thead>
<tbody>
<tr>
<td align="center">Prototipo estandarizado con componentes integrados</td>
<td align="center">Boya, cable, módulo sumergible, cámaras y malla ensamblados (Figuras 1 y 2, Tabla 3)</td>
<td align="center">Cumple</td>
<td align="center">Cerrar la carcasa definitiva y repetir el ensamble con el mismo procedimiento</td>
</tr>
<tr>
<td align="center">Entorno simulado cercano al real</td>
<td align="center">Prueba del prototipo ensamblado con la malla de prueba, sin agua (sección 3.2)</td>
<td align="center">Cumple en laboratorio, en seco</td>
<td align="center">Probar con agua, con la carcasa sellada, y luego en un entorno controlado o piloto</td>
</tr>
<tr>
<td align="center">Pruebas de las características esperadas</td>
<td align="center">Video del prototipo (Figura 3) y Tabla 4</td>
<td align="center">Evidencia en Figura 3 y Tabla 4</td>
<td align="center">Informe de desempeño con repeticiones y métricas</td>
</tr>
<tr>
<td align="center">Resultados de ensayos de laboratorio en condiciones cercanas a las reales</td>
<td align="center">Tabla 4 y Figura 3</td>
<td align="center">Evidencia en Tabla 4 y Figura 3</td>
<td align="center">Ensayos en condiciones operacionales</td>
</tr>
<tr>
<td align="center">Paquete tecnológico</td>
<td align="center">Tabla 5</td>
<td align="center">Parcial</td>
<td align="center">Completar manuales, esquemas y archivos de fabricación</td>
</tr>
</tbody>
</table>
</div>

<p align="center"><em>Nota. Los indicadores corresponden a la Directiva N.º 001-2022-CONCYTEC-P, Anexo 1.</em></p>

<h3>&emsp;&emsp;1.2. Alcance de la validación</h3>

El prototipo cumple lo que pide TRL 5 en cuanto a integración: sus componentes están ensamblados en una estructura a escala y se probaron sus funciones principales, que son capturar imágenes de dos ángulos y entregarlas al receptor por LoRa. Estas pruebas se hicieron en laboratorio y en seco.

La Directiva espera un ambiente simulado cercano al real. En este proyecto ese ambiente es el medio acuático, y todavía no se probó con agua porque la carcasa de PETG presentó filtraciones en las pruebas de sellado. Esa es la limitación principal del proyecto y se detalla en la sección 7. Por eso el equipo presenta los resultados como validación de la integración y del funcionamiento en seco, y plantea el sellado de la carcasa y la prueba con agua como los siguientes pasos hacia TRL 6.

## 2. Arquitectura del prototipo

**Arquitectura prevista.** Dos cámaras con anillos de iluminación se ubican en lados opuestos de una linterna de cultivo, mediante brazos, en un módulo sumergible. Un cable lleva los datos hasta una boya con controlador, módulo LoRa de 915 MHz y alimentación con panel solar y batería. La estación en tierra recibe los datos. Un aplicativo almacenará las imágenes y, en una fase posterior, un modelo estimará la bioincrustación. La captura cada 15 días es el objetivo de operación.

**Arquitectura del prototipo de TRL 5.** Boya con panel solar y flotadores → cable multihilo → módulo sumergible con dos brazos y dos cámaras → malla de prueba. Respecto al TRL 4, los componentes dejan de estar sobre una protoboard y pasan a una estructura impresa en 3D, con la boya y el módulo sumergible separados y unidos por cable.

<p align="center"><strong>Tabla 2. Estado por subsistema</strong></p>

<div align="center">
<table>
<thead>
<tr>
<th align="center">Subsistema</th>
<th align="center">Evidencia</th>
<th align="center">Estado en TRL 5</th>
<th align="center">Siguiente etapa</th>
</tr>
</thead>
<tbody>
<tr>
<td align="center">Boya con flotadores y panel solar</td>
<td align="center">Figuras 1 y 2</td>
<td align="center">Ensamblada e integrada al prototipo</td>
<td align="center">Medir el balance de energía</td>
</tr>
<tr>
<td align="center">Cable multihilo boya–módulo</td>
<td align="center">Figura 2</td>
<td align="center">Instalado entre la boya y el módulo sumergible</td>
<td align="center">Probar sellado y longitud real</td>
</tr>
<tr>
<td align="center">Módulo sumergible con dos brazos</td>
<td align="center">Figura 2</td>
<td align="center">Ensamblado, con las cámaras en carcasas inclinadas</td>
<td align="center">Cerrar la carcasa y probar estanqueidad</td>
</tr>
<tr>
<td align="center">Dos cámaras Arducam Mega y ESP32-S3</td>
<td align="center">Tabla 4 y Figura 3</td>
<td align="center">Integradas en el prototipo; captura probada (Tabla 4)</td>
<td align="center">Repetir y medir calidad de imagen</td>
</tr>
<tr>
<td align="center">Anillos LED y MPU6050</td>
<td align="center">Tabla 4 y Figura 3</td>
<td align="center">Anillos LED integrados y encendidos en el prototipo; el MPU6050 no se registró en esta prueba (ensayo propio en TRL 3)</td>
<td align="center">Sincronizar con la captura y calibrar</td>
</tr>
<tr>
<td align="center">LoRa 915 MHz</td>
<td align="center">Tabla 4</td>
<td align="center">Imágenes enviadas al receptor por LoRa en 3 pruebas exitosas</td>
<td align="center">Transmitir las imágenes a una estación en tierra</td>
</tr>
<tr>
<td align="center">Carcasa de PETG</td>
<td align="center">Figura 2</td>
<td align="center">3 piezas impresas; sin prueba con agua por riesgo de filtración</td>
<td align="center">Mejorar el sellado o cambiar de material y probar</td>
</tr>
<tr>
<td align="center">Aplicativo y modelo de detección</td>
<td align="center">Objetivo de desarrollo</td>
<td align="center">Fuera del alcance de TRL 5</td>
<td align="center">Evaluación con datos reales</td>
</tr>
</tbody>
</table>
</div>

## 3. Materiales, prototipo y entorno de prueba

<h3>&emsp;&emsp;3.1. Prototipo ensamblado</h3>

<p align="center"><strong><em>Figura 1. Vista superior del prototipo.</em></strong></p>

<p align="center"><img width="1280" height="960" alt="Vista superior del prototipo con panel solar, estructura impresa en 3D, flotadores de botellas y malla negra dentro de un balde verde" src="https://github.com/user-attachments/assets/2c3f3aa6-91b4-45a2-b2c6-d43cddb277d3" /></p>


<p align="center"><em>Nota. La boya tiene un panel solar sobre una caja de electrónica, una estructura impresa en 3D y botellas plásticas como flotadores. Debajo cuelga el módulo sumergible con la malla negra.</em></p>

<p align="center"><strong><em>Figura 2. Prototipo completo suspendido.</em></strong></p>


<p align="center"><img width="1085" height="1450" alt="Prototipo completo suspendido: boya con panel solar, cable multihilo, módulo sumergible con dos brazos y malla negra" src="https://github.com/user-attachments/assets/56faf09c-a323-4174-8ed4-5a9f27e31199" /></p>

<p align="center"><em>Nota. De arriba hacia abajo: boya con panel solar y flotadores, cable multihilo, módulo sumergible con dos brazos de carcasas inclinadas para las cámaras, y malla negra de prueba.</em></p>

<p align="center"><strong>Tabla 3. Componentes del prototipo</strong></p>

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
<td align="center">Estructura de boya</td>
<td align="center">Impresa en 3D, color blanco</td>
<td align="center">Soporta el panel, la electrónica y los flotadores</td>
</tr>
<tr>
<td align="center">Flotadores</td>
<td align="center">Botellas plásticas en soportes laterales</td>
<td align="center">Dan flotabilidad a la boya</td>
</tr>
<tr>
<td align="center">Panel solar</td>
<td align="center">1 panel sobre la boya</td>
<td align="center">Alimentación prevista del sistema</td>
</tr>
<tr>
<td align="center">Cable multihilo</td>
<td align="center">1 cable entre la boya y el módulo</td>
<td align="center">Lleva alimentación y datos</td>
</tr>
<tr>
<td align="center">Módulo sumergible</td>
<td align="center">Carcasa impresa en 3D con dos brazos</td>
<td align="center">Aloja la electrónica y sostiene las dos cámaras en lados opuestos</td>
</tr>
<tr>
<td align="center">ESP32-S3 Dev Module</td>
<td align="center">1 controlador</td>
<td align="center">Adquisición de imágenes</td>
</tr>
<tr>
<td align="center">Arducam Mega</td>
<td align="center">2 módulos de 5 MP</td>
<td align="center">CAM1 y CAM2, una por cada lado</td>
</tr>
<tr>
<td align="center">Anillos WS2812B</td>
<td align="center">2 anillos de 8 LED</td>
<td align="center">Iluminación auxiliar</td>
</tr>
<tr>
<td align="center">MPU6050</td>
<td align="center">1 sensor</td>
<td align="center">Mide aceleración e inclinación</td>
</tr>
<tr>
<td align="center">Módulo LoRa 915 MHz</td>
<td align="center">1 módulo</td>
<td align="center">Comunicación prevista boya–tierra</td>
</tr>
<tr>
<td align="center">Piezas de PETG</td>
<td align="center">3 piezas impresas en 3D</td>
<td align="center">Forman la carcasa del módulo. Se adquirió pegamento para sellarlas</td>
</tr>
<tr>
<td align="center">Malla negra</td>
<td align="center">1 malla de prueba</td>
<td align="center">Representa la malla de la linterna</td>
</tr>
<tr>
<td align="center">PC, Python y Arduino IDE</td>
<td align="center">Arduino IDE 2.3.11, script <code>recibir_foto.py</code></td>
<td align="center">Programación, recepción y guardado de imágenes</td>
</tr>
</tbody>
</table>
</div>

<h3>&emsp;&emsp;3.2. Entorno de prueba</h3>

El prototipo se probó en laboratorio, **sin agua**, para proteger la electrónica de posibles filtraciones. El módulo sumergible se ubicó con la malla de prueba dentro de un tanque seco (Figura 1) y las cámaras capturaron imágenes de la malla. La prueba con agua queda pendiente hasta mejorar el sellado de la carcasa (sección 7). La iluminación fue la de los anillos LED del módulo y la del ambiente del laboratorio. La distancia de las cámaras a la malla no se midió en esta etapa.

## 4. Metodología y secuencia experimental

1. **Ensamble.** Se montaron la boya, el cable y el módulo sumergible con sus dos brazos, y se colocó la malla de prueba (Figuras 1 y 2).
2. **Energizado y arranque.** Se energizó el sistema y se verificó el inicio de las dos cámaras.
3. **Captura.** Se solicitó la captura de las dos cámaras sobre la malla de prueba.
4. **Entrega de datos.** Las imágenes se enviaron por LoRa hasta el receptor.
5. **Registro.** Se grabó el prototipo integrado en video (Figura 3).

## 5. Resultados experimentales

<p align="center"><strong><em>Figura 3. Video del prototipo integrado.</em></strong></p>

<p align="center"><a href="03_prototipo_integrado.mp4"><img width="832" alt="Video del prototipo integrado sobre el tanque seco: boya con panel solar y flotadores, y módulo sumergible con la malla de prueba" src="03_prototipo_integrado_portada.jpg" /></a></p>

<p align="center"><a href="03_prototipo_integrado.mp4">Ver el video (03_prototipo_integrado.mp4)</a></p>

<p align="center"><em>Nota. El video recorre el prototipo integrado montado sobre el tanque seco durante la jornada de prueba. Duración: 17 s. Los resultados de captura y envío se resumen en la Tabla 4.</em></p>

<p align="center"><strong>Tabla 4. Resultados de la prueba integrada</strong></p>

<div align="center">
<table>
<thead>
<tr>
<th align="center">Función probada</th>
<th align="center">Evidencia</th>
<th align="center">Resultado</th>
</tr>
</thead>
<tbody>
<tr>
<td align="center">Captura de imágenes de los dos lados de la malla</td>
<td align="center">Registro de la prueba del equipo</td>
<td align="center">Exitosa en 3 pruebas</td>
</tr>
<tr>
<td align="center">Transmisión de las imágenes por LoRa 915 MHz</td>
<td align="center">Registro de la prueba del equipo</td>
<td align="center">Las imágenes llegaron al receptor en 3 pruebas exitosas</td>
</tr>
<tr>
<td align="center">Entrega y guardado de imágenes en el receptor</td>
<td align="center">Registro de la prueba del equipo</td>
<td align="center">Imágenes JPEG recibidas y guardadas en la PC; el tamaño en bytes y la resolución no se registraron en esta etapa</td>
</tr>
<tr>
<td align="center">Encendido de los anillos LED y lectura del MPU6050</td>
<td align="center">Registro de la prueba del equipo</td>
<td align="center">Anillos LED encendidos; la lectura del MPU6050 no se registró en esta prueba</td>
</tr>
<tr>
<td align="center">Prueba con agua</td>
<td align="center">Sección 7</td>
<td align="center">No realizada, por el riesgo de filtración en la carcasa</td>
</tr>
</tbody>
</table>
</div>

<p align="center"><em>Nota. Los resultados corresponden a la prueba de funcionamiento realizada por el equipo. Se hicieron varias pruebas y tres fueron exitosas. El total de intentos no se registró.</em></p>

## 6. Paquete tecnológico

El paquete tecnológico reúne los conocimientos necesarios para reproducir y operar el prototipo. En TRL 5 se documenta lo que ya existe y lo que falta.

<p align="center"><strong>Tabla 5. Paquete tecnológico del prototipo</strong></p>

<div align="center">
<table>
<thead>
<tr>
<th align="center">Elemento</th>
<th align="center">Contenido</th>
<th align="center">Estado</th>
</tr>
</thead>
<tbody>
<tr>
<td align="center">Diseño y especificaciones</td>
<td align="center">Arquitectura y componentes (secciones 2 y 3)</td>
<td align="center">Disponible en este documento</td>
</tr>
<tr>
<td align="center">Listado de partes</td>
<td align="center">Tabla 3</td>
<td align="center">Disponible en este documento</td>
</tr>
<tr>
<td align="center">Modelos de prototipo</td>
<td align="center">Fotografías y video del prototipo (Figuras 1 a 3)</td>
<td align="center">Disponible</td>
</tr>
<tr>
<td align="center">Instructivo de ensamble</td>
<td align="center">Secuencia de montaje (sección 4)</td>
<td align="center">Resumen disponible; detalle por completar</td>
</tr>
<tr>
<td align="center">Firmware y programa de recepción</td>
<td align="center">Sketch final de Arduino y <code>recibir_foto.py</code></td>
<td align="center">Por adjuntar al repositorio</td>
</tr>
<tr>
<td align="center">Archivos de fabricación</td>
<td align="center">Modelos 3D de la estructura y de la carcasa</td>
<td align="center">Por adjuntar al repositorio</td>
</tr>
<tr>
<td align="center">Manual de operación y mantenimiento</td>
<td align="center">Uso del sistema y cuidados</td>
<td align="center">Por elaborar en TRL 6</td>
</tr>
<tr>
<td align="center">Normas y propiedad intelectual</td>
<td align="center">Normas aplicables y tipo de protección</td>
<td align="center">Por definir</td>
</tr>
</tbody>
</table>
</div>

## 7. Limitaciones del proyecto

- **Entorno de prueba.** Las pruebas se hicieron en laboratorio y sin agua. No se validó el prototipo sumergido, en el mar ni en una linterna de cultivo real.
- **Repeticiones y estabilidad.** El número de repeticiones es limitado. Hubo tres pruebas exitosas. Falta una campaña con más capturas para medir la tasa de éxito y la estabilidad.
- **Calidad de imagen.** Falta evaluarla con agua turbia, oleaje, distintas condiciones de luz y bioincrustación real. En TRL 4 las imágenes tuvieron poca luz y orientaciones distintas, y se visualizaron a 640 × 480 aunque las cámaras son de 5 MP.
- **Carcasa y material.** El módulo usa tres piezas impresas en PETG. Las pruebas de sellado con agua mostraron filtraciones y, aunque se adquirió pegamento para sellar, no se hizo la prueba con agua del prototipo completo porque una filtración dañaría la electrónica. No se ha demostrado hermeticidad, ni resistencia a presión, corrosión o inmersión. Se debe evaluar otro material o proceso de fabricación que resista las filtraciones.
- **Energía.** No se ha medido el consumo ni la autonomía con panel solar y batería. La captura cada 15 días es un objetivo, no un resultado validado.
- **Comunicación a tierra.** Las imágenes llegaron por LoRa al receptor en laboratorio. Falta validar el alcance y la confiabilidad entre la boya y una estación en tierra en condiciones reales.
- **Protocolo de recepción.** En la recepción serial del TRL 4 se descartaron bytes. Falta analizar su contenido y definir la recuperación ante fallos de transferencia.
- **Análisis de imágenes.** No existe aún un modelo que detecte y cuantifique la bioincrustación. No hay métricas de precisión.
- **Escala.** El prototipo es a escala y trabaja con una sola linterna.

## 8. Conclusiones

1. Se ensambló un prototipo integrado y a escala de LanternGuard, con boya y panel solar, cable multihilo, módulo sumergible con dos brazos para cámaras y malla de prueba (Figuras 1 y 2).
2. El prototipo se probó en laboratorio, sin agua. Capturó imágenes de la malla de prueba y las envió por LoRa hasta el receptor en tres pruebas exitosas (Tabla 4). El prototipo integrado se muestra en video (Figura 3).
3. Según la Directiva N.º 001-2022-CONCYTEC-P, estos resultados corresponden a TRL 5: prototipo con componentes integrados, probado en laboratorio en un ambiente simulado en seco, con la prueba en agua pendiente (Tabla 1).
4. La carcasa de PETG es la principal limitación: presentó filtraciones y no se probó con agua. El paquete tecnológico está en construcción: ya cuenta con el diseño, el listado de partes y las evidencias, y le faltan el firmware, los archivos de fabricación y los manuales (Tabla 5).
5. Las limitaciones de la sección 7 definen el trabajo hacia TRL 6, que requiere demostrar el prototipo en un entorno operacional controlado y con informe de desempeño.

## 9. Hacia TRL 6

- Repetir las capturas y medir la tasa de éxito.
- Cerrar y probar la estanqueidad de la carcasa.
- Medir consumo y autonomía con panel solar y batería.
- Transmitir las imágenes por LoRa hasta una estación en tierra.
- Probar con una linterna de cultivo en un entorno controlado.
- Desarrollar el aplicativo y el modelo de detección de bioincrustación.
- Elaborar el informe de desempeño del prototipo.

## 10. Trazabilidad y fuentes del proyecto

<p align="center"><strong>Tabla 6. Relación entre los antecedentes y los resultados de esta entrega</strong></p>

<div align="center">
<table>
<thead>
<tr>
<th align="center">Fuente</th>
<th align="center">Aporte</th>
<th align="center">Relación con TRL 5</th>
</tr>
</thead>
<tbody>
<tr>
<td align="center"><a href="../TRL3%20-%20LanternGuard/Readme.md">TRL3 — documento principal</a></td>
<td align="center">Simulaciones y pruebas de banco</td>
<td align="center">Antecedente</td>
</tr>
<tr>
<td align="center"><a href="../TRL4%20-%20LanternGuard/README.md">TRL4 — documento principal</a></td>
<td align="center">Adquisición dual de imágenes en banco, con la pareja 0001</td>
<td align="center">Base del prototipo integrado</td>
</tr>
<tr>
<td align="center">Figuras 1 a 3</td>
<td align="center">Fotografías y video del prototipo</td>
<td align="center">Evidencia del ensamble y del funcionamiento</td>
</tr>
<tr>
<td align="center">Directiva N.º 001-2022-CONCYTEC-P, Anexo 1</td>
<td align="center">Definición e indicadores de TRL 5</td>
<td align="center">Criterios usados en la Tabla 1</td>
</tr>
<tr>
<td align="center">Presentación «TRL 5, 6 y 7: desarrollo tecnológico» (DUIE – UPCH)</td>
<td align="center">Indicadores y elementos del paquete tecnológico</td>
<td align="center">Criterios usados en las Tablas 1 y 5</td>
</tr>
</tbody>
</table>
</div>

<h3>&emsp;&emsp;10.1. Inventario de evidencias</h3>

<p align="center"><strong>Tabla 7. Inventario de evidencias</strong></p>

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
<td align="center"><a href="https://github.com/user-attachments/assets/2c3f3aa6-91b4-45a2-b2c6-d43cddb277d3">Fotografía de la Figura 1</a></td>
<td align="center">Fotografía del prototipo</td>
</tr>
<tr>
<td align="center">2</td>
<td align="center"><a href="https://github.com/user-attachments/assets/56faf09c-a323-4174-8ed4-5a9f27e31199">Fotografía de la Figura 2</a></td>
<td align="center">Fotografía del prototipo</td>
</tr>
<tr>
<td align="center">3</td>
<td align="center"><a href="03_prototipo_integrado.mp4">03_prototipo_integrado.mp4</a></td>
<td align="center">Video del prototipo integrado</td>
</tr>
</tbody>
</table>
</div>
