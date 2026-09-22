# Bitácora de Proyecto — ParkFinder

**Materia:** I118 - Taller de Proyecto II  
**Grupo:** G2  
**Proyecto:** ParkFinder — Sistema de localización de vehículos en estacionamiento  
**Integrantes:** Maranzana, Valentina · Perez Del Llano, Thiago Tomás · Seijo, Gerónimo  

## 27/08/2026

### Preguntas

**¿Cuál es la escala del prototipo?**  
El sistema es una maqueta de 2 plazas, cada plaza cuenta con un sensor HC-SR04 y un LED bicolor.  

**¿Qué cámara se utiliza y cómo se dispone?**  
Una sola cámara, fija, dispuesta en columna frente a las plazas para la lectura de patentes, puede ser cámara USB o módulo de cámara de Raspberry Pi. El método de lectura queda a definir por el grupo.  

**¿Cómo se conectan los sensores?**  
Los HC-SR04 podrían conectarse a un ESP o directamente a la Raspberry Pi. Queda condicionado a la disponibilidad de un ESP.  

**¿Qué se espera respecto del OCR?**  
El docente menciona varias herramientas posibles y solicita que el grupo realice un *trade-off* y elija la que mejor se ajuste, priorizando mayor precisión, menor procesamiento y menor latencia.  

**¿El broker MQTT debe ser local o cloud?**  
Ambas opciones son válidas, el docente sugiere realizarlo de forma local.  

**¿Qué se exige respecto de la alimentación?**  
La plantilla de plan de proyecto aconseja que la alimentación se realice sin intermediarios.  

### Temas a investigar
- Motores OCR
- Broker MQTT (Mosquitto)


## 03/09/2026

### Preguntas

¿Broker MQTT local o cloud?  
Se decide Mosquitto local. Fundamento: aprendizaje de infraestructura, sin dependencia de internet, control total y suficiente para la escala del prototipo. Cloud queda documentado como alternativa evaluada y descartada.  

**¿Cómo se estructura la comunicación del sistema?**  
El sistema es de un solo nodo: todo reside en la Raspberry Pi (OCR, base de datos, broker y servidor web). Se adopta MQTT bajo el patrón publicación/suscripción incluso en nodo único, para desacoplar módulos y habilitar la incorporación futura de un ESP sin reescribir el sistema. Si el docente libera el requisito de MQTT, se contempla adquisición directa por GPIO.  

**¿Dónde reside la base de datos y con qué motor?**  
Se decide SQLite residente en la Raspberry Pi, por adecuación al volumen de datos y a la naturaleza de nodo único. Se descarta una base externa: agregaría dependencia de red y latencia sin beneficio real a esta escala.  

**¿Cómo se comunica la interfaz web con el sistema?**  
La interfaz se comunica con el backend por HTTP, con independencia de si se usa MQTT o no. El backend (Python, Flask/FastAPI) sirve la página y responde las consultas; reside en la Raspberry Pi.  

**¿Cómo se piensa el pipeline de OCR?**  
Se adopta una arquitectura de dos etapas: recorte de la región fija de la plaza (posición conocida por tener cámara y plazas fijas) y luego OCR sobre ese recorte. La captura se dispara por evento, al detectar ocupación el sensor, evitando el video continuo. Esto elimina el problema de asociación ante entradas simultáneas y reduce el costo computacional.  

**¿Qué motor de OCR se adopta?**  
Se decide Tesseract como motor inicial, por su bajo requerimiento computacional, adecuado a entorno controlado y texto legible, con validación empírica de precisión y latencia durante la integración. EasyOCR y PaddleOCR quedan como alternativas de contingencia. Se investigaron también enfoques YOLO + OCR y OpenALPR (este último descartado por falta de mantenimiento).  

**¿Qué lenguaje y stack se utiliza?**  
Se utilizara Python en el backend, por integrar OCR, MQTT y web para unificar la dependecia de tecnologias y el aprendizaje del grupo. Frontend pendiente a confirmacion, posiblemente se llevara a cabo en HTML, CSS y JavaScript.  

**¿Cómo se gestiona el riesgo de rendimiento del OCR?**  
Se documenta un plan de contingencia escalonado ante incumplimiento de latencia: (1) preprocesamiento y reducción del recorte; (2) motor OCR alternativo; (3) modelos en formato ONNX; (4) delegación de tareas de tiempo crítico a un microcontrolador. Criterio rector: medir antes de optimizar.  

**¿Cómo se resuelve la alimentación?**  
Se decide una fuente regulada independiente de 5 V. Dimensionamiento estimado en el peor caso (con ESP y cámara): ≈ 3320 mA; con margen del 25 %, ≈ 4150 mA. Se adopta una fuente de 5 V / 5 A (25 W). Los valores se validarán contra los datasheets de los componentes finales.  

**¿Cuál es el alcance de la interfaz web?**  
Un tótem de consulta por patente orientado al conductor. Un panel de estado general del estacionamiento queda como evolución futura, fuera del alcance inicial.  

### Avances
Se comenzó la redacción del plan de proyecto, especificando la problemática y los objetivos, e identificando las distintas partes de hardware y software. Asimismo, se prepararon las consultas a plantear al docente en la clase 3/9/26.

## 08/09/2026  

### Reunión con el docente y definiciones de arquitectura  

En esta instancia se confirmaron con el docente varias decisiones que estaban pendientes y se definió el enfoque de trabajo para las entregas. Se registran a continuación las consultas resueltas y las decisiones tomadas.  

### Consultas resueltas con el docente  

**¿Se implementa MQTT aunque el sistema sea acotado (sin ESP32)?**  
Sí. Se confirma que la arquitectura de mensajería MQTT se implementa como parte del proyecto. El sistema se estructura sobre el patrón de publicación/suscripción, con un broker Mosquitto local.  

**¿Se dispondrá de un ESP32?**  
Sí, se prevé contar con un ESP32. El microcontrolador se encargará de la lectura de los sensores HC-SR04 y del control de los LED, publicando el estado de cada plaza hacia la Raspberry Pi por MQTT. Esto libera a la unidad central de las tareas de temporización fina del sensado.  

**¿Cómo se alimenta el sistema?**  
La cátedra proveerá una fuente de PC adaptada para su uso en el prototipo. Se mantiene el criterio de alimentación mediante un circuito independiente, sin tomar energía desde las placas de desarrollo.  

**Sobre la latencia como objetivo de diseño.**  
Se distingue entre la latencia tolerable en un escenario real y la deseable para la demostración. En un uso real, la latencia admisible es amplia, ya que el conductor consulta la interfaz varios minutos después de estacionar. Sin embargo, para la demostración esa demora resultaría excesiva. Por lo tanto, se adopta como objetivo de diseño una latencia suficientemente baja para una demostración fluida, cuyo valor concreto se fijará y validará empíricamente sobre la maqueta.  

**Sobre el motor de OCR.**  
Se ratifica iniciar el desarrollo con Tesseract, por su bajo requerimiento computacional y su buen desempeño sobre texto legible en entorno controlado. La evaluación empírica comparativa con EasyOCR y PaddleOCR, junto con el ajuste del preprocesamiento, se traslada a la segunda instancia de avance (noviembre) como mejora, sin bloquear el camino crítico.  

**Sobre el pipeline de reconocimiento.**  
Se confirma el enfoque de dos etapas: recorte de la región fija de cada plaza, cuya posición es conocida por tratarse de cámara y plazas fijas, seguido del OCR sobre ese recorte. La captura se dispara por el evento de ocupación del sensor, evitando el procesamiento de video continuo. Este enfoque elimina el problema de asociación ante entradas simultáneas y reduce el costo computacional.  

**Sobre el riesgo de capacidad de la Raspberry Pi.**  
El docente advierte que la Raspberry Pi 3 podría no tener capacidad suficiente para ejecutar la totalidad de los procesos previstos. Se define un plan de contingencia escalonado, de menor a mayor esfuerzo:  
1. Optimización del procesamiento de imagen (recorte menor, escala de grises, binarización, menor resolución).  
2.  Sustitución del motor de OCR por una alternativa más eficiente.  
3. Empleo de modelos en formato optimizado para inferencia (ONNX).  
4. Delegación del procesamiento de OCR a un nodo externo.  
Este último punto es viable precisamente por la arquitectura MQTT adoptada: el desacople entre quien solicita el procesamiento y quien lo ejecuta permite trasladar el OCR a otra máquina sin reescribir el sistema.   

### Avances  

Se aplicaron al Plan de Proyecto las definiciones anteriores: reformulación del tratamiento de la latencia (eliminando la noción de tiempo real), confirmación de la arquitectura con ESP32 y MQTT, incorporación del plan de contingencia por capacidad de la Raspberry, y redacción de la sección de avances cronológicos organizada por camino crítico. Se elaboró asimismo el diagrama de bloques del sistema.  
<p align="center">
  <img width="500" alt="Esquematico" src="https://github.com/user-attachments/assets/0a3a7dc2-5067-432f-b172-2d795ec7f110" />
</p>

## 22/09/2026
 
### Investigación y desarrollo — Módulo OCR
 
### Investigación de la tipografía de las patentes argentinas
 
Para construir un banco de pruebas representativo, primero se investigó la tipografía y los formatos reales de las patentes argentinas. Se identificó que utilizan la tipografía FE-Schrift, una fuente diseñada para placas vehiculares cuyos caracteres tienen formas deliberadamente diferenciadas para dificultar la falsificación (por ejemplo, que una P no pueda convertirse en R agregando un trazo). La fuente es de descarga libre, lo que permitió imprimir las patentes de prueba y, más adelante, generar datos de entrenamiento sintéticos.
 
Se contemplan los dos formatos vigentes: el anterior, de 3 letras y 3 números (`ABC 123`), y el Mercosur, de 2 letras, 3 números y 2 letras (`AB 123 CD`).
 
### Construcción del banco de pruebas físico
 
Para contar con imágenes reales de patentes a escala de la maqueta, se armó un banco de pruebas: un conjunto fijo de imágenes con su resultado correcto conocido, que permite medir de forma repetible el desempeño de cada variante del sistema.
 
Se imprimieron patentes con la tipografía FE-Schrift y se montaron sobre papel y cartón en 4 tamaños (grande, media, chica y mini), con 4 patentes por caja. Luego se fotografiaron con celular. Al tratarse de fotos tomadas a mano, cada versión tiene distinta resolución y encuadre. Esto difiere del sistema real, donde la cámara estará fija y se calibrará una única vez.

<p align="center">
<img width="500" alt="Patentes-tamaño" src="https://github.com/user-attachments/assets/91613046-c323-45e5-80a9-294cecb922f4" /> 
</p>

### Banco de imágenes degradadas
 
Para evaluar el sistema en condiciones peores que las fotos limpias, se realizó una degradación sintética: se aplicaron artificialmente defectos de cámara (baja resolución, desenfoque, ruido y compresión JPG) sobre los recortes limpios. Se generaron tres niveles por recorte (leve, medio y fuerte), obteniendo un banco total de 144 imágenes (36 originales y 108 degradadas).
 
Los primeros parámetros resultaron demasiado suaves: casi todas las patentes grandes se seguían leyendo perfecto incluso en el nivel fuerte, por lo que no servían para medir mejoras. Se recalibraron hasta encontrar el punto en que el OCR realmente comienza a fallar. Con la misma degradación, los tamaños grande y media resultaron mucho más tolerantes que chica y mini, ya que tienen más píxeles por carácter.
 
<p align="center">
<img width="500" alt="grado-degradacion (1)" src="https://github.com/user-attachments/assets/4f116b3d-e229-46fb-92f6-abf9ce6e87ce" />
</p>
 
### Línea de base: Tesseract sin procesar
 
Antes de aplicar mejoras, se midió el desempeño de Tesseract sin ningún procesamiento, como punto de comparación. Se configuraron dos parámetros: el PSM (*Page Segmentation Mode*), que indica al motor qué estructura esperar en la imagen (página, línea, palabra o carácter), y una lista blanca, que restringe los caracteres que puede devolver.
 
Se eligió `--psm 8` (una palabra) con lista blanca `A-Z0-9`. El modo de una línea (`--psm 7`) devolvía resultados vacíos, y sin lista blanca aparecían signos de puntuación espurios (por ejemplo, `KGF 480,`).
 
El resultado fue de **93/144 (64.6%)**, e incluso sin degradar solo se leyeron correctamente 28 de 36 patentes (78%). Los errores más frecuentes fueron confusiones entre letras (W↔N) y caracteres omitidos (`BJ741CY` → `B741CY`).
 
| tamaño | sin degradar | leve | medio | fuerte |
|---|:---:|:---:|:---:|:---:|
| grande | 9/12 | 11/12 | 11/12 | 8/12 |
| media | 6/8 | 6/8 | 7/8 | 2/8 |
| chica | 7/8 | 5/8 | 5/8 | 1/8 |
| mini | 6/8 | 6/8 | 3/8 | 0/8 |
 
### Preprocesamiento de imagen
 
Con el objetivo de mejorar la lectura, se probó limpiar la imagen antes del OCR. Se evaluaron dos técnicas principales. La binarización convierte la imagen a solo blanco y negro según un umbral: el método de Otsu calcula un umbral global y el adaptativo calcula uno por zona. El filtro de mediana reemplaza cada píxel por la mediana de sus vecinos, eliminando ruido puntual sin perder los bordes.
 
El primer intento (gris, Otsu, mediana y morfología, ajustado sobre 5 casos) dio **83/144 (57.6%)**, peor que sin procesar. Al aislar cada paso sobre el subconjunto mini, se comprobó que la binarización era la que perjudicaba: Tesseract ya binariza internamente mediante Leptonica, y lo hace mejor que un umbral global aplicado a mano.
 
| variante (subconjunto mini, 32 imágenes) | aciertos |
|---|:---:|
| sin procesar | 15 |
| gris + Otsu | 5 |
| gris + Otsu + mediana | 7 |
| gris + Otsu + morfología | 3 |
 
Luego se realizó un barrido de 24 combinaciones sobre el banco completo, y ninguna con binarización superó a la línea de base. Sin binarizar, en cambio, sí hubo mejora:
 
| variante sin binarizar | aciertos /144 |
|---|:---:|
| gris | 94 |
| gris + mediana 3 | **101** |
| gris + mediana 5 | 97 |
 
Se adoptó la configuración de escala de grises con filtro de mediana de 3, sin binarizar, que en el pipeline final alcanzó **100/144 (69.4%)**.
 
### Validación de formato y corrección por posición
 
Para corregir confusiones entre letras y números, y detectar lecturas inválidas, se incorporó una validación mediante expresiones regulares (regex), que son patrones que describen la forma válida de un texto: `^[A-Z]{3}[0-9]{3}$` para el formato anterior y `^[A-Z]{2}[0-9]{3}[A-Z]{2}$` para el Mercosur.
 
Conociendo qué posiciones deben ser letras y cuáles números, se corrigen los caracteres confundibles (0↔O, 1↔I, 8↔B, 5↔S, 2↔Z). Si la longitud leída no coincide con ningún formato, no se fuerza ninguna corrección. El resultado subió a **101/144 (70.1%)**; por ejemplo, `AFS20GN` se corrigió a `AF520GN`.
 
El aporte es chico porque la mayoría de los errores restantes son entre letras, no entre letras y números. Además, se detectó una limitación importante: la regex valida la forma de la patente, no su contenido. De las 144 imágenes, 31 se marcan correctamente como lectura fallida, pero **12 pasan la validación siendo incorrectas** (por ejemplo, `QN372ZP` en lugar de `QW372ZP`), lo que constituye un error silencioso.
 
Se evaluó comparar cada lectura contra las 16 patentes conocidas mediante distancia de edición (la cantidad mínima de cambios para transformar un texto en otro), lo que elevaba el resultado a 120/144. Se descartó porque asume una lista cerrada de patentes y oculta la causa real del error en lugar de resolverla.

#### Diagnóstico de confusiones letra↔letra
 
Para decidir si los errores restantes (Q↔G, W↔H, W↔M) se debían a la calidad de la imagen o al motor, se aisló el carácter mal leído y se lo volvió a leer por separado. Un primer intento usando las cajas por carácter de Tesseract no funcionó, ya que los recortes tomaban bordes o dos caracteres juntos. Se corrigió dividiendo la caja de la palabra completa en franjas proporcionales.
 
En las imágenes limpias, Tesseract leyó correctamente el carácter aislado (`W`, `Q`), aunque lo había leído mal dentro de la palabra (`H`, `G`). Esto indica que, en imágenes limpias, la causa es el motor y no la imagen. En las imágenes degradadas el resultado fue mixto.

### Comparación de motores sobre el banco completo
 
Para poder cambiar de motor sin modificar el resto del sistema, se implementó una interfaz de motor intercambiable: un contrato común `leer(imagen) → (texto, confianza)` que todos los motores cumplen. Los tres motores pasan por la misma validación y corrección. Tesseract recibe la imagen preprocesada, mientras que EasyOCR y PaddleOCR reciben la original, ya que tienen su propio procesamiento interno.
 
| motor | total /144 | sin degr.+leve+medio /108 | fuerte /36 | tiempo/imagen (PC) |
|---|:---:|:---:|:---:|:---:|
| Tesseract | 101 (70.1%) | 88 (81.5%) | **13 (36.1%)** | **0.457 s** |
| EasyOCR | 98 (68.1%) | 90 (83.3%) | 8 (22.2%) | 1.099 s |
| PaddleOCR | **107 (74.3%)** | **102 (94.4%)** | 5 (13.9%) | 3.102 s |
 
No hay un motor mejor en términos absolutos. PaddleOCR es el más preciso en condiciones realistas, pero es 6.8 veces más lento que Tesseract y el que peor responde ante degradación extrema. La elección queda sujeta a la medición de tiempos en la Raspberry Pi 3.  

### Próximos pasos
 
- El paso más urgente es medir tiempo y memoria de los tres motores en la Raspberry Pi 3, ya que de ese dato depende la elección final.
- El entrenamiento del Motor con la fuente especifica (fine-tuning) queda a la espera, hasta ver los resultados con las imagenes sacadas con la camara del proyecto.