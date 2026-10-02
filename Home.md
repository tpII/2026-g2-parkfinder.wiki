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

## 24/09/2026

### Investigación — Comunicación ESP32 ↔ Raspberry Pi (MQTT)

Se comenzó la investigación del módulo de comunicación entre el ESP32 (sensores HC-SR04 y LED bicolor) y la Raspberry Pi 3 (broker, backend, OCR, base de datos y servidor web). En esta etapa no se realizaron pruebas prácticas: el objetivo fue comprender el protocolo y definir el diseño de la comunicación.

### Conceptos de MQTT relevados

MQTT es un protocolo de mensajería liviano que funciona sobre TCP (puerto 1883). Se basa en el patrón **publicación/suscripción**: los clientes no se comunican directamente, sino a través de un intermediario, el **broker** (Mosquitto, en la Raspberry). El ESP32 **publica** mensajes en un **tópico** y el backend, **suscripto** a ese tópico, los recibe. Ni el ESP32 ni el backend se conocen entre sí, solo conocen al broker.

- **Tópicos:** nombres jerárquicos separados por `/`. El comodín `+` reemplaza un nivel, por lo que una sola suscripción a `parkfinder/plaza/+/estado` recibe el estado de todas las plazas. Esto permite agregar plazas sin modificar el backend.
- **QoS (calidad de servicio):** la garantía de entrega entre cada cliente y el broker. QoS 0: el mensaje se envía una vez y puede perderse. QoS 1: se reenvía hasta recibir confirmación; no se pierde, pero puede llegar duplicado. QoS 2: llega exactamente una vez, con mayor costo. TCP garantiza la entrega mientras la conexión está activa; QoS cubre los casos en que la conexión se corta (caída del WiFi o reinicio del broker).
- **Mensajes retenidos:** el broker guarda el último mensaje de un tópico y lo entrega a quien se suscriba después.
- **Keep alive y LWT (*Last Will and Testament*):** el cliente se reporta periódicamente al broker; si deja de hacerlo, el broker publica en su nombre un mensaje de "testamento" definido al conectarse. Permite detectar que el ESP32 se desconectó.

### ¿Cómo se entera la Raspberry de que el ESP32 publicó?

La suscripción se realiza una sola vez, al iniciar el backend. La conexión TCP con el broker queda abierta y, cuando el ESP32 publica, el broker **envía** el mensaje por esa conexión (*push*); el backend no consulta periódicamente si hay novedades. Mientras no llegan mensajes, el bucle de red de la biblioteca queda en espera, prácticamente sin consumo de CPU. Al llegar un mensaje, la biblioteca invoca automáticamente una función definida por el grupo (*callback*).

### Decisiones tomadas

| Tema | Decisión | Fundamento |
|------|----------|------------|
| Color del LED | Lo decide el ESP32 localmente | Respuesta inmediata e independiente de la red. En consecuencia, el ESP32 solo publica y no necesita suscribirse. |
| Frecuencia de publicación | Solo ante un cambio de estado (llega o se retira un vehículo) | Cada mensaje representa un evento con significado y se reduce el tráfico. |
| Tópicos | `parkfinder/plaza/<n>/estado` | Escalable mediante el comodín `+`. |
| Formato del mensaje | JSON | Transporta todos los datos que requiere la base de datos. |
| Marca de tiempo | La asigna la Raspberry al recibir el mensaje | El ESP32 no dispone de reloj confiable y la maqueta puede no tener internet para sincronizar la hora (NTP). |

Borrador del mensaje:

```json
{ "plaza": 1, "estado": "ocupada", "distancia_cm": 12.4, "seq": 57 }
```

El campo `seq` es un contador que aumenta con cada mensaje y permite detectar duplicados o mensajes perdidos.

### Consecuencias de publicar solo ante cambios (propuestas a validar)

Al publicar únicamente ante cambios, cada mensaje es crítico: si se pierde el aviso de ingreso de un vehículo, la Raspberry no ejecuta el OCR y el error no se corrige solo, como sí ocurriría con una publicación periódica. Por eso se propone:

1. **QoS 1** tanto al publicar (ESP32) como al suscribirse (backend).
2. **Backend idempotente:** como QoS 1 puede entregar duplicados, el backend compara con el último estado conocido de la plaza y descarta el mensaje si no hubo cambio, evitando repetir el OCR.
3. **Mensajes retenidos**, para que el backend recupere el estado actual de cada plaza tras un reinicio.
4. **Publicar el estado de todas las plazas al (re)conectarse** el ESP32, por si hubo cambios durante la desconexión.
5. **LWT** en `parkfinder/esp32/estado` (`"online"` / `"offline"`).
6. **Filtrado de ruido previo a publicar:** una lectura falsa del HC-SR04 dispararía un OCR innecesario. El cambio de estado debe confirmarse con varias lecturas antes de publicarse (a coordinar con el módulo de sensores).

### Biblioteca MQTT del ESP32: `umqtt.simple`

Se revisó el código fuente de `umqtt.simple` (micropython-lib) y se identificaron sus limitaciones: publica con QoS 0 o 1 (QoS 2 no está implementado), soporta LWT y mensajes retenidos, pero no mantiene la conexión por sí sola (hay que llamar a `ping()` o `check_msg()` en el bucle principal) y no se reconecta automáticamente. Tampoco reenvía un mensaje que falló tras reconectar, por lo que el módulo de comunicación deberá guardar los mensajes pendientes y reintentarlos.

### Organización del código del ESP32

Se propone separar el código en módulos, siguiendo el criterio adoptado para los motores de OCR:

```
main.py          -> bucle principal
sensores.py      -> lectura de HC-SR04 y control de LED
comunicacion.py  -> WiFi + MQTT
```

La interfaz de `comunicacion.py` se reduce a `conectar()`, `publicar_estado(plaza, estado, distancia_cm)` y `atender()` (mantener la conexión, reconectar y reenviar pendientes). De esta forma, el módulo de sensores no depende de MQTT, y la comunicación puede probarse sin los sensores armados, publicando datos simulados.

### Configuración de Mosquitto

A partir de la versión 2.0, Mosquitto sin configuración solo acepta conexiones desde la propia Raspberry. Para que el ESP32 pueda conectarse es necesario declarar `listener 1883` y definir la autenticación (`allow_anonymous true` para pruebas, o usuario y contraseña). Además, conviene asignar a la Raspberry una IP fija en la red.

## 01/10/2026

### Puesta en marcha de la Raspberry Pi 3 B+ y migración del módulo OCR

### Hardware recibido y estado inicial

Se recibió: 
- Raspberry Pi 3 Model B+ 
- Pendrive USB de 32 GB como almacenamiento.
- 2 Sensores HC-SR04
- Camara web USB 

Se inspeccionó el pendrive desde la PC en modo solo lectura. Contenía una instalación previa de Raspberry Pi OS Bookworm de 64 bits con escritorio, ya utilizada y actualizada, pero sin las credenciales de acceso. Con autorización para formatearlo, se decidió instalar un sistema limpio.

### Elección del sistema operativo

Se eligió **Raspberry Pi OS (Legacy) Lite de 64 bits**, basado en Debian 12 Bookworm, con Python 3.11:

- **Lite (sin escritorio):** con 1 GB de RAM, el entorno gráfico ocupa memoria que necesitan los motores OCR. Sin escritorio, el sistema arranca usando unos 140 MB y deja cerca de 760 MB disponibles.
- **64 bits:** PyTorch (necesario para EasyOCR) y PaddlePaddle solo se distribuyen compilados para ARM de 64 bits, por lo que era condición para comparar los tres motores.
- **Bookworm / Python 3.11** en lugar de la versión más nueva (Trixie, Python 3.13): la 3.11 es la que tiene más paquetes ya compilados para ARM, lo que evita compilar librerías pesadas en la propia Pi.

La imagen se grabó con Raspberry Pi Imager, preconfigurando el nombre del equipo (`parkfinder`), el usuario, la red WiFi, el país (AR), la zona horaria y el acceso remoto por SSH. Para SSH se usó **autenticación por clave pública** en lugar de contraseña: se generó un par de claves en la PC y se cargó la clave pública en la imagen, lo que permite conectarse y ejecutar comandos remotos sin escribir contraseñas.

### Configuración del sistema base

Se actualizó el sistema y se instalaron Tesseract (versión 5.3.0 de los repositorios de Debian), git, tmux (permite que las tareas largas sigan corriendo aunque se corte la conexión SSH) y el soporte de entornos virtuales de Python. El área de intercambio (*swap*), espacio del disco que el sistema usa como memoria cuando la RAM no alcanza, se amplió de 512 MB a 2 GB para que la instalación y carga de los motores pesados no agote la memoria.

El código se copia desde la PC con un empaquetado por SSH que respeta los archivos ignorados por git, de modo que en la Pi queda la misma estructura del repositorio con su propio entorno virtual. Solo se instala el núcleo (`ocr/requirements.txt`: OpenCV, numpy y pytesseract); los motores pesados se instalaron de a uno para medirlos.

Como prueba inicial se ejecutó en la Pi el mismo banco de 144 imágenes usado en la PC, con el mismo código. Funcionó sin cambios y dio **97/144 (67.4%)**, contra 101/144 en la PC.

### Comparación de motores en la Raspberry Pi

Se repitió la comparación de motores sobre el mismo banco, ahora en el hardware final, midiendo además el tiempo de carga del motor y el pico de memoria. Para poder medir un motor sin tener instalados los otros, se modificó el script de comparación para cargar solo el motor pedido.

| motor | aciertos PC | aciertos Pi | tiempo/imagen PC | tiempo/imagen Pi | carga | pico RAM | disco |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **Tesseract** | 101 (70.1%) | **97 (67.4%)** | 0.457 s | **1.91 s** | 0.1 s | **110 MB** | ~30 MB |
| EasyOCR | 98 (68.1%) | 97 (67.4%) | 1.099 s | 17.18 s (mediana 7.79 s) | 56 s | 774 MB | ~1 GB |
| PaddleOCR | 107 (74.3%) | — | 3.102 s | no ejecuta | 22–64 s | — | ~0.7 GB |

#### Tesseract

Tarda 1.91 s por imagen, unas 4.2 veces más que en la PC, con un pico de 110 MB y carga instantánea. Corrió sin sobrecalentamiento.

#### EasyOCR

Al instalarlo, el gestor de paquetes descargaba la versión de PyTorch preparada para placas de video NVIDIA (varios GB de librerías CUDA inútiles en la Pi). Se instaló primero la versión de PyTorch solo para CPU y después EasyOCR.

Iguala a Tesseract en precisión (97/144), pero tarda 17.2 s de promedio por imagen, con picos de hasta 106 s, y usa 774 MB de los 906 MB disponibles, por lo que el sistema tuvo que recurrir al swap. La corrida completa llevó 43 minutos (2.6 en la PC). Durante la prueba la Pi llegó a 65.5 °C y redujo su frecuencia de 1.4 a 1.2 GHz. Aun tomando la mediana (7.8 s), que descarta los picos causados por la temperatura, es unas 4.7 veces más lento que Tesseract sin ganar precisión.

#### PaddleOCR

La última versión de PaddleOCR disponible para ARM con Python 3.11 es la 3.2.2 (en la PC se usa la 3.3.1). Se realizaron cinco intentos:

| intento | modelos | resultado |
|---|---|---|
| instalación directa | — | error al importar OpenCV: PaddleX instala la versión con interfaz gráfica, que requiere librerías de pantalla ausentes en un sistema sin escritorio |
| OpenCV sin interfaz gráfica | — | PaddleX exige el paquete con interfaz gráfica por nombre y 12 dependencias más |
| librería gráfica del sistema + dependencias completas | PP-OCRv6_medium_det + PP-OCRv6_medium_rec (los mismos que en la PC) | carga en 64 s; **falla de segmentación** al leer la primera imagen |
| diagnóstico con una sola imagen | PP-OCRv6_medium | **falla de segmentación** |
| diagnóstico con modelos livianos | PP-OCRv5_mobile_det + PP-OCRv5_mobile_rec | carga en 43 s; **falla de segmentación** |

La falla de segmentación es un error interno del motor (código C++), no de memoria: al momento del fallo había unos 770 MB libres. Que falle igual con modelos medianos y livianos indica que el problema podria ser de la versión de Paddle para este procesador. No se probaron versiones anteriores, porque aun funcionando, en la PC ya era el más lento (6.8 veces más que Tesseract).

#### Decisión

Se eligió **Tesseract** como motor del sistema: iguala a EasyOCR en precisión, es varias veces más rápido, usa siete veces menos memoria y carga al instante, mientras que PaddleOCR no ejecuta en la Pi. También se descartó el esquema híbrido (un segundo motor cuando Tesseract falla), porque costaría segundos por patente y unos 800 MB de RAM en una Pi que además tiene que correr el broker MQTT, la base de datos y el servidor web.

Luego de esto, se desinstalaron EasyOCR y PaddleOCR y se recreó el entorno solo con el núcleo (de 2 GB a 205 MB).

### Diferencia de precisión entre PC y Raspberry Pi

Con el mismo código y las mismas imágenes, la Pi acierta 4 patentes menos que la PC. Las diferencias son confusiones entre letras parecidas (W↔N, Q↔O, U↔L). Se comprobó que el modelo de lenguaje de Tesseract (`eng.traineddata`) es **el mismo archivo byte a byte** en ambos equipos, por lo que la diferencia no está en el modelo y podria esta en la version instalada:

| | PC | Raspberry Pi |
|---|---|---|
| versión de Tesseract | 5.4.0 | 5.3.0 |
| instrucciones de cálculo | AVX2 (Intel) | NEON (ARM) |
| paralelismo (OpenMP) | no | sí |

La red neuronal de Tesseract hace sus cálculos con instrucciones distintas en cada procesador, lo que produce diferencias numéricas mínimas que alcanzan para cambiar el resultado en letras ambiguas. Se evaluó compilar Tesseract 5.4 en la Pi, pero se decidió mantener la versión 5.3.0 de los repositorios de Debian por su mantenimiento y actualizaciones de seguridad (Por el momento). Como referencia de precisión del proyecto se toma la de la Pi.

### Optimización: una sola llamada a Tesseract

El motor llamaba dos veces a Tesseract por imagen: una para obtener el texto y otra para la confianza. Como la segunda función ya devuelve ambos datos, se unificó en una sola llamada y se verificó que el texto leído fuera idéntico en las 144 imágenes, tanto en la PC como en la Pi.

| | 2 llamadas | 1 llamada | 1 llamada, 1 hilo |
|---|:---:|:---:|:---:|
| tiempo/imagen PC | 0.437 s | 0.216 s | — |
| tiempo/imagen Pi | 1.908 s | **0.969 s** | **0.962 s** |
| aciertos Pi | 97/144 | 97/144 | 97/144 |

El tiempo en la Pi se redujo a la mitad. Además, limitar Tesseract a un solo núcleo no lo hace más lento, ya que en imágenes tan chicas repartir el trabajo entre núcleos no aporta. Se adoptó esa configuración para dejar tres núcleos libres para el resto del sistema.

Durante esta revisión se detectó que la confianza que devuelve Tesseract es 0 en casi todas las lecturas, aun cuando son correctas (139 de 144 en la PC), por or eso no se usa la confianza para decidir entre lecturas y seguimos intentando solucionar esto.

### Cámara del proyecto

Se probó la cámara USB adquirida. Según el fabricante es de 1080p y 180° de ángulo de visión. Tanto Windows como Linux la reconocen correctamente con el controlador estándar de cámaras USB (UVC), y se identifica como un sensor MT9M114 de 1.2 megapíxeles.

Sin embargo, la cámara **no entrega imagen**. En Windows devuelve cuadros completamente negros a un cuadro por segundo. En la Raspberry Pi, con dos herramientas distintas (OpenCV y `v4l2-ctl`), el envío de video se inicia sin errores pero no llega ningún dato. Al repetirse el mismo comportamiento en dos sistemas operativos, con distintos controladores y programas, se concluyó que se trata de una **falla de hardware de la cámara**, y se informó al profesor.

### Pruebas con la webcam de una notebook

Para no detener el desarrollo, se tomaron fotos con la webcam de una notebook (1280×720), de calidad similar a la de una webcam USB. Se colocaron dos patentes de formato anterior (`XSO 059` y `MPT 236`) una al lado de la otra, simulando dos autos en plazas contiguas, y se fotografiaron a 20, 30, 40 y 50 cm con dos tomas por distancia, con luz de día.

<img width="800" alt="d30b_XSO059_MPT236" src="https://github.com/user-attachments/assets/26ab0bda-c0ef-4218-a29d-1e395676025c" />

### Captura de imágenes

Se implementó el módulo de captura con el mismo criterio de intercambiabilidad que los motores: el resto del sistema pide una imagen sin saber de dónde viene. Hay dos fuentes:

- **Cámara:** usa el sistema de video de Linux en la Pi. Antes de cada captura descarta los cuadros acumulados, para que la foto corresponda al momento del evento y no a un instante anterior. Si la cámara no entrega imagen, lo informa en unos segundos en lugar de quedar bloqueada.
- **Carpeta de fotos:** permite probar el sistema completo sin cámara, por ejemplo con las fotos de la notebook.

### Recorte por plaza

Como la cámara estará fija, cada plaza ocupa siempre la misma zona de la imagen. Se definió una **zona por plaza**, más grande que la patente porque el auto no siempre estaciona en el mismo lugar exacto, y dentro de ella se busca la patente.

El primer enfoque fue buscar el contorno rectangular del marco de la patente, como en el recorte del banco de pruebas, pero no funcionó: el marco tiene poco contraste con el soporte y su contorno queda abierto. Se cambió a buscar **la fila de caracteres**: manchas oscuras más altas que anchas, de altura similar, alineadas y cercanas entre sí. El grupo más grande que cumple estas condiciones es la patente, y se recorta con un margen.

En una de las tomas a 50 cm la S y la O aparecían unidas y no se reconocían como caracteres, lo que separaba la X del resto de la fila. Se amplió la separación máxima permitida entre caracteres para cubrir ese caso.

| distancia | ancho de la patente en la imagen | aciertos |
|---|:---:|:---:|
| 20 cm | ~310 px | 4/4 |
| 30 cm | ~208 px | 4/4 |
| 40 cm | ~155 px | 4/4 |
| 50 cm | ~122 px | 4/4 |

El recorte tarda entre 1 y 16 ms. También se verificó que las zonas sin patente (pared, mochila, monitor con texto, un cuadro, el costado de la caja) devuelvan "sin patente", que es lo que debe ocurrir con una plaza vacía.

### Confusión entre 0 y G

En algunas tomas Tesseract leyó `XSOG59` en lugar de `XSO059` (2 de 8 tomas). Al probar distintas variantes de preprocesamiento el error persistió, por lo que se debe al motor: el 0 de la tipografía FE-Schrift tiene un corte que lo asemeja a una G.

Se agregó a la corrección por posición el reemplazo de G por 0 cuando la G aparece en una posición que debe ser número. Se verificó que no modifica ningún resultado del banco de 144 imágenes. Queda como cambio **provisorio**: en las fotos de la notebook hay una sola patente con 0 y una con 6, y el 6 se leyó bien en las 8 tomas. Falta confirmar con más patentes que un 6 no se confunda también con G, en cuyo caso el reemplazo produciría una patente válida pero incorrecta.

### Pipeline y base de datos

Se implementó el orquestador del sistema, que atiende dos eventos por plaza:

- **Plaza ocupada:** captura la imagen, recorta la zona de esa plaza y lee la patente. Realiza hasta tres capturas y se queda con la lectura válida más repetida; si las dos primeras coinciden, no hace la tercera. Si ninguna lectura es válida, la plaza se registra como ocupada con patente desconocida.
- **Plaza libre:** cierra el registro de esa plaza.

Los datos se guardan en una base SQLite con dos tablas: `estadias` (qué patente ocupa cada plaza, con hora de ingreso y egreso), que es la que podria consultar el tótem, y `lecturas`, con el detalle de cada lectura y la latencia de cada etapa, para diagnóstico.

Con dos tomas distintas por escena, la votación resolvió los casos de lectura inválida: la lectura inválida no suma votos y la otra toma aporta la correcta. En una simulación completa (entrada de los dos autos, consulta de cada patente como lo haría el tótem y salida) se encontraron 8/8 patentes.

| etapa (Raspberry Pi) | mediana |
|---|:---:|
| captura | 44 ms |
| recorte | 9 ms |
| OCR (dos lecturas) | 1610 ms |
| **total por patente** | **1.67 s** |

### Reinicio de la Raspberry Pi y reloj del sistema

En un momento, detuvimos las pruebas y se apago la Raspberry, al volver el reloj arrancó con 2.6 horas de atraso hasta sincronizarse por internet. La Raspberry Pi no tiene un reloj con batería y, al encender, recupera la última hora guardada. Para no registrar estadías con una hora incorrecta, el pipeline espera a que el reloj esté sincronizado antes de guardar cualquier evento.

### Próximos pasos

- Instalar el broker MQTT en la Pi e implementar el programa que recibe los avisos del ESP32 (plaza ocupada / plaza libre) y ejecuta el pipeline.
- Configurar el pipeline como servicio del sistema, para que arranque solo al encender la Pi.
- Releer periódicamente las plazas ocupadas con patente desconocida.
- Fotografiar patentes con 0 y 6 para confirmar o descartar el reemplazo de G por 0.
- Con la nueva cámara: calibrar las zonas de las plazas en la maqueta, definir la demora entre el aviso del sensor y la captura, y medir la latencia completa desde el aviso del ESP32 hasta el registro.