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

### Biblioteca MQTT del ESP32: arduino-mqtt

Se utilizará la biblioteca **MQTT de Joël Gähwiler** (repositorio `256dpi/arduino-mqtt`), que a diferencia de PubSubClient permite publicar con **QoS 0, 1 y 2**, además de mensajes retenidos y LWT. Según su documentación, `loop()` debe llamarse en cada vuelta del programa principal para mantener la conexión (*keep alive* por defecto de 10 s) y la biblioteca no se reconecta automáticamente: si `connected()` devuelve falso, hay que volver a llamar a `connect()`. Tampoco reenvía un mensaje que falló, por lo que el módulo de comunicación deberá guardar los cambios no confirmados y reenviarlos al reconectarse.

### Organización del código del ESP32

Se propone separar el código en módulos, siguiendo el criterio adoptado para los motores de OCR. En Arduino cada módulo es un par de archivos: el `.h` declara qué funciones ofrece y el `.cpp` cómo las implementa.

```
parkfinder_esp32.ino     -> setup() y loop(): une los módulos
sensores.h / .cpp        -> lectura de HC-SR04 y control de LED
comunicacion.h / .cpp    -> WiFi + MQTT
```

La interfaz de comunicación se reduce a `comunicacionConectar()`, `publicarEstado(plaza, ocupada, distanciaCm)` y `comunicacionAtender()` (mantener la conexión, reconectar y reenviar los cambios pendientes). De esta forma, el módulo de sensores no depende de MQTT, y la comunicación puede probarse sin los sensores armados, publicando datos simulados.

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

## 06/10/2026

### Sensado de ocupación y modularización del firmware del ESP32

El objetivo fue poner en marcha el sensado de ocupación con el ESP32 (lectura del HC-SR04, filtrado de ruido, LED bicolor y segunda plaza) y modularizar el código para preparar la incorporación de la comunicación MQTT. El ESP32 se programa con **Arduino IDE** (C++), por resultar el entorno más simple y con más documentación disponible para el HC-SR04 y para MQTT.

### Lectura del sensor HC-SR04 (plaza 1)

| Sensor | Conexión |
|--------|----------|
| VCC | VIN del ESP32 (5 V del USB) |
| GND | GND |
| Trig | GPIO 13 |
| Echo | GPIO 12, a través de un divisor de tensión (1 kΩ en serie y 2 kΩ a GND) |

El divisor es necesario porque el Echo entrega 5 V y los GPIO del ESP32 admiten como máximo 3,3 V.

Un pulso de 10 µs en Trig dispara una ráfaga ultrasónica de 40 kHz, y el ancho del pulso en Echo corresponde al tiempo de ida y vuelta del sonido. La distancia se calcula como `tiempo (µs) × 0,0343 / 2`. El pulso se mide con `pulseIn()` con un *timeout* de 30 ms (alcance de unos 5 m); si no hay eco, `pulseIn()` devuelve 0 y la función de medición lo informa como -1. El primer programa imprimió la distancia y avisó correctamente cuando un objeto entraba en un umbral de 10 cm.

### Estado de la plaza y filtrado de ruido

Se modificó el programa para informar solo los cambios de estado (`Plaza 1: ocupada (x cm)` / `Plaza 1: libre`), considerando las lecturas sin eco como plaza libre. Para evitar falsos cambios, por ejemplo al pasar la mano frente al sensor, se implementaron dos técnicas, que resuelven la propuesta de filtrado:

- **Histéresis:** la plaza se ocupa con una distancia de 10 cm o menos, y se libera recién con más de 13 cm. Así un objeto en el límite no hace oscilar el estado.
- **Confirmación por lecturas consecutivas:** el estado cambia solo si varias lecturas seguidas coinciden. Con 5 lecturas cada 100 ms (0,5 s), pasar la mano todavía generaba una detección; con **15 lecturas (~1,5 s)** funcionó correctamente.

### LED bicolor

Se usa un LED bicolor de 2 patas (dos LED en antiparalelo) con una resistencia en serie. No hay un pin "rojo" y otro "verde": el color depende del sentido de la corriente, es decir, de cuál de los dos pines está en alto (rojo = ocupada, verde = libre). En el código se mantienen los nombres `pinLedRojo` y `pinLedVerde`, aclarando esto en el comentario.

En la primera prueba, con el LED entre GPIO 33 y GPIO 32, **no encendió en ningún sentido**, ni siquiera con un programa que alternaba el sentido de la corriente cada 2 s sin depender del sensor. Las patas estaban en filas distintas de la protoboard (36 y 37), por lo que no había cortocircuito; la hipótesis fue que podrían estar mal conectadas en la protoboard.

Luego se unificó en un solo programa el sensor de la plaza 1 con su filtrado y el LED, reubicado en **GPIO 25 y 26**. La función `actualizarLed()` se llama solo cuando se confirma un cambio de estado, y al arrancar la plaza se inicia como libre (verde). En esta ubicación el LED funcionó correctamente.

### Segunda plaza (sin resolver)

Se reestructuró el código para que sea escalable: cada plaza es un `struct` con su número, pines, estado y contador de confirmación, y todas se guardan en un arreglo que se recorre con la misma lógica de filtrado. Los sensores se miden de a uno, para que uno no capte el eco del otro.

El sensor de la plaza 2, con su propio divisor, **devuelve siempre -1** (sin eco):

| Prueba | Resultado |
|--------|-----------|
| Impresión de depuración de la distancia de la plaza 2 (Trig GPIO 25, Echo GPIO 26) | -1 constante |
| Intercambio de los módulos de los sensores | La plaza 2 sigue en -1 |
| Plaza 1 desconectada, para descartar interferencias | La plaza 2 sigue en -1 |
| Cambio de pines a Trig GPIO 27 y Echo GPIO 34 | La plaza 2 sigue en -1 |

Como se descartaron el código, los pines y el módulo del sensor, la causa más probable es el cableado de la plaza 2 en la protoboard.

### Arquitectura del firmware

Se adoptó la estructura planteada por el equipo, con un módulo por responsabilidad, cada uno con su `.h` (que es lo que incluye el programa principal) y su `.cpp`:

- **`sensores`:** mide la distancia, aplica el filtrado, actualiza el LED y avisa cuando hay un cambio de estado.
- **`comunicacion`** (a implementar): conexión WiFi y MQTT, y publicación de cada cambio de estado.
- **`parkfinder_esp32.ino`:** programa principal que mide y publica.

Ajustes acordados para la comunicación:

- **Al reconectar al broker se envía el estado actual de las plazas que no se pudieron publicar.** Si hubo varios cambios durante la desconexión, solo se envía el último, que es el estado real; así se evita que el broker retenga un estado desactualizado, en línea con el requerimiento de consistencia del plan.
- **Los reintentos de reconexión se programan con `millis()`** (cada 5 s) en lugar de esperar en un bucle, para que el ESP32 siga midiendo y actualizando los LED aunque no haya red. Cada intento de `connect()` sigue bloqueando hasta que el broker responde o vence el tiempo de espera.

Esta separación permite incorporar más adelante LWT u otras mejoras de la comunicación modificando solo ese módulo.

### Módulo de sensores

Se implementaron `sensores.h` y `sensores.cpp`, conservando la lógica y los parámetros anteriores:

- Cada plaza es un `struct` (número, pines del sensor y del LED, estado, contador y última distancia) dentro de una tabla. Agregar una plaza implica sumar una línea.
- Las funciones internas (`medirDistanciaCm`, `lecturaIndicaOcupada`, `actualizarLed`) y los datos son privados del archivo (`static` / `namespace`): el programa principal solo accede a la interfaz pública.
- Las plazas se miden por turnos, una por llamada, para que nunca disparen dos sensores a la vez. Cada plaza se mide cada `INTERVALO_MS × cantidad de plazas`.

| Función pública | Qué hace |
|---|---|
| `sensoresIniciar()` | Configura los pines de todas las plazas y pone los LED en verde |
| `sensoresActualizar(evento)` | Mide una plaza y devuelve `true` solo cuando se confirma un cambio de estado, cargando en `evento` la plaza, el nuevo estado y la distancia |
| `sensoresCantidadPlazas()` y `sensoresEstadoActual(indice)` | Consultan el estado sin medir; se usan para publicar el estado inicial |

Los datos de cada cambio viajan en el `struct EventoPlaza` (plaza, estado y distancia), que es lo que recibirá el módulo de comunicación para publicar. Se escribió un `parkfinder_esp32.ino` de prueba que muestra el estado inicial y los eventos en el Monitor Serie, con el lugar marcado donde irá la publicación MQTT, y se verificó que el proyecto compila.

### Próximos pasos

- Implementar `comunicacion.h` / `comunicacion.cpp` y conectarlo en el programa principal.
- Plaza 2: revisar el cableado con multímetro (5 V entre VCC y GND en el sensor, y continuidad de Trig y Echo hasta el ESP32); si no aparece la falla, rearmar el circuito copiando la disposición de la plaza 1. Asignarle pines para el LED.

## 07/10/2026

### Mensajería MQTT, elección de la cámara y prueba de punta a punta en la Raspberry Pi

### Revisión del avance frente al plan

Se contrastó lo realizado con las tareas comprometidas en el Plan de Proyecto para el informe de octubre. El reconocimiento de patentes y la persistencia estaban cubiertos; la mensajería entre el ESP32 y la Raspberry Pi y la cámara definitiva seguían pendientes, por lo que se priorizaron esas partes.

### Estructura de tópicos MQTT

Se acordó con el grupo la siguiente estructura de los mensajes:

| Tópico | Contenido | Publica |
|---|---|---|
| `parkfinder/plaza/1` | `ocupada` / `libre` | HC-SR04 de la plaza 1 (izquierda vista desde la cámara) |
| `parkfinder/plaza/2` | `ocupada` / `libre` | HC-SR04 de la plaza 2 (derecha) |

Se publica con QoS 1 (entrega garantizada al menos una vez) y con la marca *retain*, para que el broker conserve el último estado de cada plaza y se lo entregue a quien se conecte después. El ESP32 publica solo cuando el estado cambia, después de filtrar la lectura del sensor.

### Broker y suscriptor en la Raspberry Pi

Se instaló el broker Mosquitto en la Raspberry Pi, habilitando el puerto 1883 para la red local (por defecto solo acepta conexiones del mismo equipo). Para la maqueta quedó sin autenticación; está prevista la incorporación de usuario y contraseña.

Se implementó el programa que recibe los avisos y ejecuta el pipeline de lectura. Se suscribe a `parkfinder/plaza/+` y, según el contenido, registra el ingreso o el egreso del vehículo. Decisiones de diseño:

- **Atención en cola:** los avisos se procesan de a uno, porque hay una sola cámara, y la lectura no bloquea la comunicación con el broker.
- **Avisos repetidos:** un aviso que no cambia el estado conocido de la plaza se ignora, para no duplicar estadías. El estado inicial se toma de la base de datos, de modo que un reinicio de la Pi no altera el registro.
- **Espera antes de capturar:** se espera un segundo entre el aviso de ocupación y la captura, ya que el sensor detecta el vehículo antes de que termine de estacionar.
- **Reconexión y sesión persistente:** el programa se reconecta solo ante una caída del broker o de la red, y el broker conserva los avisos recibidos mientras el programa está detenido.
- **Captura fallida:** si la cámara no entrega imagen, la plaza se registra como ocupada con patente desconocida, en lugar de perder el evento.

Se probó primero con un simulador del ESP32 ejecutado desde la PC y fotos de la webcam de la notebook: se registraron las entradas y salidas, se ignoraron los avisos repetidos y los mensajes con formato inválido, y dos avisos casi simultáneos se atendieron en orden. Con el broker y el suscriptor activos quedan 728 MB de memoria libres: la Raspberry Pi 3 sostiene el procesamiento junto a la mensajería.

### Red para la presentación en la facultad

Las redes institucionales suelen requerir usuario por persona, un portal de acceso o aislar a los equipos entre sí, lo que impediría la comunicación por MQTT. Se decidió usar un punto de acceso propio (un celular compartiendo datos) en 2.4 GHz, ya que el ESP32 no admite 5 GHz. Debe tener internet, porque la Pi sincroniza su hora antes de registrar eventos. El ESP32 debe buscar el broker por nombre (`parkfinder.local`) y no por una IP fija.

### Segunda cámara USB: incompatible con la Raspberry Pi 3

Se recibió una cámara USB con chip Jieli (MJPEG hasta 1920×1080). En la PC funcionó correctamente, pero en la Raspberry Pi todas las imágenes llegaron cortadas: solo la parte superior tenía contenido. Además, con la cámara conectada la Pi no arrancaba.

Se capturaron 40 cuadros por configuración y se descartaron causas de a una: fuente de alimentación, ajustes del driver de video, aceleración del controlador USB, actividad del pendrive y programa de captura. En todos los casos llegaron 0 de 40 cuadros completos. Toda la configuración modificada se restauró a su estado original.

La causa está en cómo la cámara declara su transmisión: ofrece **un único modo**, de alto ancho de banda (tres paquetes de 1023 bytes por microcuadro, el máximo de USB 2.0), que el controlador USB de la Raspberry Pi 3 no sostiene y pierde paquetes sin informarlo. Otras webcams ofrecen varios modos más livianos y el driver elige uno que el controlador puede manejar. La cámara se devolvió.

### Fotografías de un prototipo de maqueta

Antes de devolverla, se utilizó la cámara Jieli desde la PC para fotografiar un prototipo de maqueta: 7 escenas con 3 tomas cada una, que forman una secuencia de entradas y salidas con plazas vacías y, por primera vez, patentes en formato Mercosur. Con una sola configuración de zonas para las 21 fotos se leyeron correctamente 26 de 27 patentes, sin falsos positivos en las 15 plazas vacías y sin errores silenciosos. Un simulacro que recorre las escenas en orden procesó 4 entradas y 5 salidas sin errores, con la base de datos coherente después de cada escena.

<img width="800" alt="e5a_BJ741CY_RE483UK" src="https://github.com/user-attachments/assets/ce2bcfad-38f1-4ec8-a583-4f5f8c7f4c88" />

Se corrigió el recorte para casos con caracteres que aparecen unidos en la imagen (por ejemplo "RE" en RE483UK), que antes quedaban fuera del recuadro.

### Elección de la tercera cámara: Logitech C270

Las especificaciones de los vendedores no garantizan compatibilidad con la Raspberry Pi 3, ya que el modo de transmisión USB no figura en ninguna ficha técnica. Se priorizó un modelo con uso documentado en Raspberry Pi y Linux, de 720p real, sin gran angular y con MJPEG, y se eligió la **Logitech C270**.

La C270 ofrece **siete modos de transmisión**, desde 128 bytes por microcuadro, y el driver elige el más chico que alcanza para la resolución pedida. Se repitió el diagnóstico anterior:

| Formato y resolución | Cuadros completos (C270) | Cuadros completos (Jieli) |
|---|:---:|:---:|
| MJPEG 1280×720 | 40 / 40 | 0 / 40 |
| MJPEG 1280×960 | 40 / 40 | 0 / 40 (a 1920×1080) |
| YUYV 640×480 | 40 / 40 | no inicia |

Al igual que con la cámara anterior, la Pi no arranca desde el pendrive si la cámara está conectada, por lo que se enchufa después del encendido. Una vez conectada, la Pi no registró baja tensión y cada captura tarda unos 200 ms. Su resolución máxima real es 1280×960 y el enfoque es fijo.

### Encuadre y calibración de las zonas

Se probaron distintas distancias entre la cámara y las patentes:

| Distancia | Ancho visto | Ancho de la patente en la imagen | Observación |
|---|:---:|:---:|---|
| 20 cm | ~18 cm | ~430 px | Patente pegada al borde; foco menos nítido |
| **30 cm** | ~28 cm | ~290–310 px | Margen a ambos lados; mayor nitidez |
| 35 cm | ~32 cm | ~250 px | También legible |

Se eligió **30 cm**: las dos plazas entran con margen, cada patente ocupa más del doble del tamaño mínimo con el que el OCR lee correctamente (unos 120 px) y el foco fijo resulta más nítido. La cámara quedó de frente, a la altura de las patentes y centrada entre las plazas. Todavía no tiene los anclajes definitivos, por lo que la calibración deberá revisarse al fijarla.

Se definió la zona de cada plaza sobre una captura real y se verificó que cada una lea su patente y dé "sin patente" con la plaza vacía. Se corrigió un caso en el que el borde oscuro de una caja del fondo estiraba el recuadro de la plaza 2: la fila de caracteres ahora se mide contra su altura mediana.

<img width="800" alt="zonas_y_lectura_1" src="https://github.com/user-attachments/assets/da404efa-31eb-44e5-a546-a34033e1d2ff" />

### Prueba de punta a punta con la cámara real

Se escribió un simulador de sensores que publica desde la PC los mismos mensajes que enviará el ESP32. En la Raspberry Pi corrió el suscriptor con la C270: ante cada aviso de ocupación captura, recorta la plaza, lee la patente, vota entre capturas y registra la estadía.

| Aviso | Resultado | Votos | Tiempo desde el aviso |
|---|---|:---:|:---:|
| plaza 2 ocupada | MPT236 | 2/2 | 3.92 s |
| plaza 1 ocupada | BJ741CY (Mercosur) | 2/2 | 3.09 s |
| plaza 1 libre | salida registrada | — | — |
| plaza 1 ocupada | XSO059 | 2/2 | 2.95 s |
| plaza 2 libre | salida registrada | — | — |
| plaza 2 ocupada | RE483UK (Mercosur) | 2/2 | 3.07 s |
| plaza 2 ocupada (repetido) | ignorado, sin duplicar la estadía | — | — |

Las cuatro entradas se leyeron correctamente y la base terminó coherente. El tiempo desde el aviso se reparte en 1 s de espera intencional, unos 0.3 s de captura (dos tomas), unos 20 ms de recorte y alrededor de 1.7 s de OCR (dos lecturas). Los avisos de plaza libre no capturan imagen: solo cierran la estadía.

Al reiniciar el servicio, el broker entregó el último estado retenido de cada plaza y el sistema leyó y registró la plaza ocupada sin un aviso nuevo: un reinicio de la Raspberry Pi no pierde los vehículos ya estacionados.

### Mejoras incorporadas

- **Lectura de práctica al arrancar:** el servicio hace una lectura de prueba al iniciar, para que el primer vehículo no pague la carga inicial del motor OCR.
- **Texto crudo del OCR:** además de la lectura corregida, se guarda lo que devolvió el motor en cada captura, para analizar qué corrigió el post-proceso. Así se vio que XSO059 se leyó como `XS0G59` y `XS0059` antes de la corrección por posición. La validación con patentes que contengan 0 y 6 queda para noviembre.

### Fuente de alimentación

Se reemplazó el cargador de celular por una fuente nueva, con la que la Raspberry Pi dejó de registrar baja tensión.

### Próximos pasos

- Integrar el ESP32 real y bajar la espera previa a la captura a 0–0.5 s, ya que el ESP32 confirma la ocupación durante 1.5 s antes de avisar; la latencia esperada es de 2 a 2.5 s desde el aviso.
- Anclar la cámara y repetir la calibración de las zonas.
- Medir el consumo de corriente de la Raspberry Pi y del ESP32.
- Implementar la interfaz web del tótem e instalar el servicio de arranque automático.
- Configurar el punto de acceso en 2.4 GHz en la Pi y en el ESP32.
- Entregar el informe de avance de octubre.

## 08/10/2026

### Integración de sensores, LED y MQTT en el ESP32

Se unió en el firmware del ESP32 el módulo de sensores (HC-SR04 con filtrado y LED bicolor) con el nuevo módulo de comunicación, siguiendo la estructura de tópicos acordada: tema `parkfinder/plaza/<n>`, contenido `ocupada` o `libre`, QoS 1 y `retain = true`. El programa principal (`parkfinder_esp32.ino`) es el único archivo que conoce a ambos módulos: cuando `sensoresActualizar()` confirma un cambio, lo muestra en el Monitor Serie y lo pasa a `publicarEstado()`.

### Módulo de comunicación

Se implementaron `comunicacion.h` y `comunicacion.cpp` con la biblioteca MQTT de Joël Gähwiler (`256dpi/arduino-mqtt`). El módulo no depende de los sensores: recibe datos simples (plaza, estado y distancia) y se encarga solo de publicarlos.

- **Último estado por plaza:** el módulo guarda el estado de cada plaza con una marca de "pendiente", que se borra recién cuando el broker confirma la recepción (QoS 1). Si no hay conexión o la publicación falla, el estado queda pendiente y se reenvía al reconectar. Si se acumulan varios cambios, solo se envía el último, que es el estado real.
- **Estado inicial:** al arrancar, el estado de todas las plazas queda pendiente y se publica (retenido) apenas se establece la conexión.
- **Sin bloquear el sensado:** el WiFi se reconecta solo (`setAutoReconnect`) y la conexión al broker se reintenta cada 5 s controlando el tiempo con `millis()`, de modo que el ESP32 sigue midiendo y actualizando el LED aunque no haya red. Se configuró un tiempo de espera de 1 s para las operaciones MQTT, que acota cuánto puede demorar cada intento de conexión o la espera de la confirmación de una publicación.
- **Mantenimiento de la conexión:** `comunicacionAtender()` se llama en cada vuelta de `loop()`; atiende el tráfico MQTT (*keep alive* de 10 s), informa los cambios de estado del WiFi, reconecta y reenvía los pendientes.

### Prueba con un sensor y un LED

Se probó el programa completo con la plaza 1 (un HC-SR04 y un LED bicolor en GPIO 25 y 26), usando como broker Mosquitto en la PC en lugar de la Raspberry Pi y una terminal suscripta a los temas de las plazas. Se comprobó el funcionamiento correcto: el LED reflejó el estado de la plaza y cada cambio confirmado por el filtrado llegó a la terminal como `ocupada` o `libre` en `parkfinder/plaza/1`.

### Próximos pasos del ESP32

- Agregar el segundo sensor y el segundo LED (plaza 2, a la derecha vista desde la cámara).
- Probar la reconexión: cortar el broker y el WiFi, cambiar el estado de la plaza durante el corte y verificar que al volver se publique el estado final.
- Conectar el ESP32 al broker de la Raspberry Pi y probar el sistema completo con el suscriptor y la cámara.
- Buscar el broker por nombre (`parkfinder.local`) en lugar de una IP fija, como se definió para la red de la presentación.

## 09/10/2026

### ESP32 con dos plazas e integración con la Raspberry Pi

Se retomaron los próximos pasos de la entrada anterior: se revisó el firmware, se armó la plaza 2 y se probó por primera vez el ESP32 conectado a la Raspberry Pi, con la cámara y el suscriptor reales.

### Revisión del firmware y correcciones

Se revisó el firmware (`sensores`, `comunicacion` y `parkfinder_esp32.ino`) contra lo acordado en la bitácora y contra el servicio que corre en la Raspberry Pi (`ocr/suscriptor.py`). El tópico (`parkfinder/plaza/<n>`), el contenido (`ocupada` / `libre`), QoS 1 y *retain* coinciden con lo que espera el suscriptor. Se corrigieron cuatro puntos; la lógica de medición, los umbrales y los pines no cambiaron.

| # | Problema | Corrección |
|---|---|---|
| 1 | Al encender, el estado inicial de las plazas se publicaba como `libre` sin haber medido. Con un auto estacionado, la Raspberry Pi recibía un `libre` (cerraba la estadía) y segundos después un `ocupada` (abría una nueva): una salida y una entrada que no ocurrieron. | Cada plaza arranca con estado **desconocido** y el LED apagado. El estado inicial se confirma midiendo, con el mismo criterio que un cambio, antes de publicarlo. |
| 2 | La confirmación del cambio se hacía con 15 lecturas consecutivas. Como las plazas se miden por turnos, con dos plazas esas 15 lecturas tardaban 3 s en lugar de 1,5 s. | La confirmación pasa a medirse por **tiempo**: 1,5 s con un mínimo de 5 lecturas, sin depender de la cantidad de plazas. |
| 3 | El broker se configuraba por una IP fija, que cambia según la red (la de la casa, el hotspot del celular). | El ESP32 busca la Raspberry Pi por nombre (`parkfinder.local`, mDNS) en cada intento de conexión. |
| 4 | La contraseña del WiFi estaba en el código. | Los datos de la red pasan a `secretos.h`, que no se sube al repositorio. Se sube una plantilla, `secretos_ejemplo.h`. |

El firmware compila sin errores ni advertencias para ESP32 con la biblioteca `MQTT` 2.5.3 de Joël Gähwiler.

### Plaza 2 y alimentación

Se armó la plaza 2 y funcionó tras rehacer su cableado (el 06/10 daba siempre "sin eco"). Quedó así:

| Señal | Plaza 1 (izquierda vista desde la cámara) | Plaza 2 (derecha) |
|---|---|---|
| HC-SR04 VCC / GND | VIN / GND | VIN / GND |
| Trig | GPIO 13 | GPIO 27 |
| Echo (divisor de 1 kΩ en serie y 2 kΩ a GND) | GPIO 12 | GPIO 34 (solo entrada, sin función en el arranque) |
| LED bicolor (resistencia de 220 Ω) | GPIO 25 (rojo) / 26 (verde) | GPIO 32 (rojo) / 33 (verde) |

El LED de la plaza 2 quedó en los GPIO 32 y 33 porque son salidas libres del mismo lado de la placa. Todas las masas son comunes.

**Alimentación:** el ESP32 se alimenta por micro-USB, con un cargador de celular de 5 V (o con la PC al programarlo). Los HC-SR04 toman la tensión del pin VIN, que con alimentación USB entrega los 5 V del puerto menos la caída de un diodo de la placa. Se midió con el tester: **VIN entre 4,7 y 4,9 V** y 3V3 en 3,29 V. El HC-SR04 funciona desde 4,5 V, así que alcanza. Los LED se alimentan desde los GPIO (3,3 V) y no desde la fuente. La fuente MB102 no se usó por falta de un cable de entrada.

### Pruebas del ESP32 solo (Monitor Serie)

- **Estado inicial:** al encender, cada plaza confirmó su estado en 1,5 a 3 s. Encendido con objetos delante de los sensores, el primer mensaje fue `ocupada`, sin un `libre` previo (corrección 1 verificada).
- **Las dos plazas y los dos LED** cambiaron correctamente al poner y sacar un objeto.
- **Hotspot:** el ESP32 se conectó al hotspot del celular y encontró la Raspberry Pi por nombre (`parkfinder.local`).
- **Publicación:** cada cambio confirmado se publicó y el broker lo confirmó en 0,1 a 0,4 s. Los cambios ocurridos sin conexión se enviaron al reconectar, solo el último estado de cada plaza.

### Integración ESP32 → Raspberry Pi

Se probó el sistema completo con el ESP32 y la Raspberry Pi conectados al hotspot, la cámara C270 y el suscriptor corriendo. La caja con la patente, frente al sensor, simuló el auto.

| Entrada | Patente | Votos | Desde el aviso hasta el registro |
|---|---|:---:|:---:|
| Plaza 1 | RE483UK (Mercosur) | 2/2 | 2,98 s |
| Plaza 2 | MPT236 | 2/2 | 2,90 s |
| Plaza 2 | BJ741CY (Mercosur) | 2/2 | 2,95 s |
| Plaza 1 | XSO059 | 2/2 | 2,95 s |
| Plaza 2 | MPT236 | 2/2 | 2,89 s |

**5 de 5 entradas** leídas correctamente y todas las salidas registradas. Es la primera prueba completa con el ESP32 real: sensor, LED, MQTT por el hotspot, cámara, OCR y base de datos. En esa corrida la Raspberry Pi todavía esperaba 1 s antes de capturar.

### Problema: sesión persistente del suscriptor

El suscriptor usaba sesión persistente (`clean_session=False`), elegida el 05/10 para no perder avisos durante un reinicio del servicio. Al arrancar, el broker le entregó los **10 avisos que el ESP32 había publicado en los 13 minutos anteriores**, mientras se acomodaba la maqueta. Cada `ocupada` viejo disparó una captura de la escena actual y abrió estadías falsas.

Se cambió a **sesión limpia**. Al conectarse, el estado llega solo por los **mensajes retenidos**, que dan el último estado real de cada plaza. Se verificó apagando el servicio, publicando 6 avisos y arrancándolo: llegaron solo los 2 estados finales. También se verificó en la prueba siguiente con el ESP32.

### Espera antes de capturar

La espera de la Raspberry antes de capturar se bajó de 1 s a 0 s por defecto, porque el ESP32 ya confirma 1,5 s con el auto quieto antes de avisar. La latencia de la Raspberry desde el aviso quedó en unos 2,0 s (antes unos 2,9 s). Desde que el auto llega hasta el registro: 1,5 s de confirmación, 0,3 s de publicación y unos 2,0 s de la Raspberry Pi, en total unos 3,8 s.

### Cámara y maqueta

- **Arranque con la cámara:** con la C270 conectada, la Raspberry Pi tampoco arranca desde el pendrive (igual que con la cámara Jieli). Se enciende sin la cámara y se la enchufa una vez iniciado el sistema; después funciona sin problemas.
- **Maqueta reordenada:** las cajas con las patentes se acercaron para quedar a menos de 10 cm de los sensores, y las zonas de las plazas dejaron de coincidir con la imagen. Se reubicó la cámara a **30 cm** de las patentes en su posición de estacionado, y el nuevo script `verificar_zonas.py` confirmó que las zonas coinciden sin recalibrar.

### Lecturas fallidas observadas

En una segunda corrida sin espera previa, con las cajas movidas a mano, XSO059 y BJ741CY se leyeron a veces con una "U" en lugar del 0 o de la C: el carácter perdió su parte superior. Pasó en 5 de 13 entradas: 3 quedaron sin leer y 2 se registraron mal. Hipótesis: la mano sobre la caja al momento de capturar, o un reflejo. No se resolvió.

### Próximos pasos

- Fijar la cámara de forma definitiva y repetir la verificación de las zonas.
- Mejorar la robustez de la lectura: casos con caracteres redondos, y exigir al menos 2 votos iguales para registrar una patente.
- Volver a evaluar la espera previa a la captura (entre 0,5 y 1 s).
- Subir el firmware del ESP32 al repositorio.
- Mensaje de última voluntad (*Last Will Testament*) para detectar la desconexión del ESP32.
- Servicio web y tótem de consulta (avance de noviembre).

## 23/10/2026

### Devolución del Informe de Avance 1 y soluciones planteadas

Se recibió la devolución del Informe de Avance 1. Se revisó cada observación contra la bitácora y el código, y se registran a continuación las soluciones que se evalúan desde el desarrollo del sistema. Las correcciones de redacción y formato del informe se aplican en el Informe de Avance 2 y no se detallan acá. Por el momento no se modificó el sistema: lo que sigue son propuestas y pruebas planificadas.

### Aclaración: lecturas fallidas del 09/10

El 09/10 se hicieron dos corridas de integración con el ESP32 real, pero el informe presentó solo la primera:

| Corrida | Espera antes de capturar | Distancia cámara-patentes | Resultado | Latencia desde que llega el vehículo |
|---|:---:|:---:|---|:---:|
| 1.ª | 1 s | 30 cm | 5 de 5 entradas correctas | ≈ 4,7 s (1,5 s de confirmación + 0,3 s de publicación + ≈ 2,9 s en la Raspberry Pi) |
| 2.ª | 0 s | ≈ 15-20 cm, sin advertirlo | 5 de 13 entradas con error: 3 sin leer y 2 registradas con una patente incorrecta | ≈ 3,8 s (1,5 + 0,3 + ≈ 2,0 s) |

El informe combinó el resultado de la primera corrida (5 de 5) con la latencia de la segunda (≈ 3,8 s), que corresponden a configuraciones distintas, y omitió las fallas de la segunda. Además, el valor de 3,8 s es una suma de las etapas y no una medición de punta a punta.

**Causa principal de las fallas de la segunda corrida.** Antes de esa corrida se reordenó la maqueta para que las cajas con las patentes quedaran a menos de 10 cm de los sensores, y sin advertirlo la cámara quedó a unos 15-20 cm de las patentes en lugar de los 30 cm con los que se habían calibrado las zonas de cada plaza. Con la calibración desajustada, las zonas dejaron de coincidir con la imagen y se obtuvieron varias lecturas erróneas. Al detectarlo, se reubicó la cámara a 30 cm, se verificó con `verificar_zonas.py` que las zonas volvieran a coincidir sin recalibrar, y las lecturas mejoraron.

En las fallas, XSO059 y BJ741CY se leyeron con una "U" en lugar del 0 o de la C, como si el carácter hubiera perdido su parte superior. **No está confirmado** si esto se debe a la cámara mal ubicada (la patente más cerca, más grande y fuera de la zona calibrada) o a una confusión del motor de OCR que aparece por primera vez. Hay que repetir la prueba con la cámara fija a 30 cm para distinguir ambos casos. Otras hipótesis menores registradas el 09/10 son la mano sobre la caja al momento de la captura y un reflejo.

La revisión del código (`ocr/pipeline.py`) permite separar los dos tipos de error observados:

- **Sin leer:** si la "U" cae en una posición que debe ser número, la lectura no cumple el formato, no suma votos y la plaza queda con patente desconocida. Es el comportamiento esperado.
- **Registrada con error:** si la "U" cae en una posición que debe ser letra (por ejemplo, `BJ741UY`), la lectura cumple el formato Mercosur. La votación actual registra la lectura válida más repetida aunque tenga un solo voto, por lo que una única lectura incorrecta pero válida se registra sin aviso. Es un error silencioso, que existe con independencia de la causa de la "U".

### Soluciones planteadas

#### 1. Robustez del reconocimiento

- **Anclaje de la cámara.** Fijar la cámara a 30 cm de las patentes, de modo que no se mueva al reordenar la maqueta, y repetir la calibración de las zonas de cada plaza. Es el primer paso, porque la segunda corrida mostró que un cambio de distancia invalida la calibración.
- **Diagnóstico de la "U".** Repetir la corrida de 13 entradas con la cámara fija a 30 cm y sin espera previa:
  - Si la "U" desaparece, la causa era la distancia y se resuelve con el anclaje.
  - Si persiste, es una confusión del motor: se repite con y sin la mano en la escena, con distinta iluminación y con esperas de 0, 0,5 y 1 s antes de capturar, guardando la imagen, el recorte y el texto crudo de cada lectura para ver en qué etapa se pierde la parte superior del carácter.
- **Mínimo de dos lecturas coincidentes.** Hoy se hacen hasta tres capturas y se corta cuando una patente obtiene dos votos, pero si solo hay una lectura válida se registra igual. Se propone exigir dos lecturas iguales; sin consenso, la plaza se registra como ocupada con patente desconocida, para no registrar una patente incorrecta.
- **Relectura de plazas con patente desconocida.** Volver a capturar periódicamente las plazas ocupadas sin patente, para completar el registro cuando la lectura inicial falla.
- **Reemplazo de G por 0.** Fotografiar patentes que contengan 6 para confirmar que el reemplazo no convierte un 6 en 0.

#### 2. Latencia (RNF01)

Se fijará un valor objetivo a partir de lo ya medido (se propone 5 s desde que el vehículo queda detenido hasta su registro, a confirmar) y se medirá de punta a punta, con la configuración definitiva de espera y votación. Como el ESP32 no tiene un reloj sincronizado con la Raspberry Pi, se evalúa que el ESP32 informe cuánto tiempo transcurrió desde la primera lectura de ocupación hasta la publicación, y que la Raspberry Pi mida desde la recepción hasta el registro. Se reportarán la mediana y el peor caso.

#### 3. Alimentación y consumo

Configuración actual: la Raspberry Pi se alimenta con un cargador de celular de 5 V / 3 A; el ESP32, por USB; los HC-SR04, desde el pin VIN del ESP32; y los LED, desde los GPIO. Esto difiere del Plan, que preveía una fuente independiente de 5 V / 5 A.

- **Una sola toma para la demostración:** una zapatilla con los dos cargadores, o un cargador USB de varios puertos.
- **Fuente MB102:** queda fuera por el momento, porque no se cuenta con un cable de entrada adecuado.
- **Se descarta** alimentar el ESP32 desde un puerto USB de la Raspberry Pi, ya que contradice el criterio del Plan de no tomar energía desde las placas de desarrollo.

**Medición del consumo del circuito del ESP32.** Se mide con un tester convencional sobre la protoboard: la corriente en serie con la alimentación y la tensión en paralelo.

| Componente | Cómo se mide | Estados a medir |
|---|---|---|
| HC-SR04 (cada uno) | Corriente en serie con el cable de VCC que va desde VIN, con la punta en el borne de mA | Midiendo |
| LED bicolor | Tensión sobre la resistencia de 220 Ω y cálculo de la corriente (I = V / 220 Ω), sin abrir el circuito | Rojo y verde |
| Tensión de alimentación de los sensores | Tensión entre VIN y GND del ESP32 (ya medida el 09/10: 4,7 a 4,9 V) | Con los dos sensores midiendo y los LED encendidos |

Con los resultados se arma la tabla de consumo de la parte de sensado y señalización, que se compara con la estimación del Plan. Además se está buscando la manera de realizar la medición de consumo y alimentación de la Raspberry Pi 3.

#### 4. Arranque con la cámara conectada

Con la cámara conectada, la Raspberry Pi no arranca desde el *pendrive* (ocurrió con la cámara Jieli y con la C270). Una vez arrancada, la cámara se conecta y funciona sin problemas.

**¿Se puede elegir el USB de arranque o un puerto por defecto?** No. Los cuatro puertos dependen de un único concentrador interno, y el cargador de arranque no permite elegir el dispositivo de arranque según el puerto. La documentación del *bootloader* (citada en el hilo de OctoPrint de la tabla siguiente) lo dice explícitamente: «*there is no method for specifying the boot device according to the USB topology*» (no hay forma de especificar el dispositivo de arranque según la topología USB).

**Casos iguales al nuestro.** El problema está documentado con la misma placa y la misma cámara:

| Fuente | Qué describe |
|---|---|
| [OctoPrint: *Can't boot from SSD with USB camera connected*](https://community.octoprint.org/t/cant-boot-from-ssd-with-usb-camera-connected/29301) | Raspberry Pi 3 B+ que arranca desde un SSD por USB y no arranca con una Logitech C270 conectada: «*If I plug the camera in after the boot has started [...] it boots fine*» (si conecta la cámara después de iniciado el arranque, arranca bien). Aclara que la fuente es de 6 A, por lo que descarta la alimentación. Lo resolvió con una tarjeta SD que solo contiene el archivo de arranque: «*insert a SD to boot from, containing just the bootcode.bin file*» (insertar una SD que contenga solo el archivo bootcode.bin); la Raspberry Pi arranca desde la SD y carga el sistema desde el SSD. |
| [OctoPrint: *Octopi wont boot with SD adapter and c270 connected*](https://community.octoprint.org/t/octopi-wont-boot-with-sd-adapter-and-c270-connected/16067) | Otra Raspberry Pi 3 B+ que no arranca con la C270 conectada; otro usuario confirma: «*when the Logitech c270 is connected, it will not boot*» (con la C270 conectada no arranca). El hilo no tiene solución. |
| [Documentación oficial de Raspberry Pi: modos de arranque](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html) | Describe el arranque USB: por cada puerto se espera un máximo de 2 s (5 s con `program_usb_boot_timeout=1`); los dispositivos que no son de almacenamiento también se enumeran. Presenta el modo *bootcode.bin-only*: una SD en FAT32 con el `bootcode.bin` más reciente, después del cual «*the Raspberry Pi continues booting using USB host mode*» (la Raspberry Pi continúa el arranque por USB). Lo recomienda cuando una Raspberry Pi 3 no arranca desde USB, y permite agregar un archivo `timeout` para extender la espera a 6 s. |
| [Raspberry Pi: *Pi 3 booting part I: USB mass storage boot*](https://www.raspberrypi.com/news/pi-3-booting-part-i-usb-mass-storage-boot/) | Explica que la espera por defecto es de unos 2 s y que algunos dispositivos no responden a tiempo. |

**Hipótesis** (actualizadas con las fuentes):

1. **Tiempo de enumeración (la más probable):** el arranque USB recorre los puertos y enumera también los dispositivos que no son de almacenamiento, como la cámara. Con la cámara presente, el *pendrive* podría no quedar listo dentro de la espera de unos 2 s. Coincide con los casos de OctoPrint, donde la alimentación estaba descartada.
2. **Alimentación:** la cámara consume al enumerarse, en el momento de mayor exigencia. Es poco probable, porque en el caso de OctoPrint la falla se repetía con una fuente de 6 A, y porque con la cámara conectada después del arranque la Raspberry Pi funciona sin problemas.

**Soluciones, de menor a mayor costo:**

1. **MicroSD solo con `bootcode.bin` (preferida).** Una tarjeta microSD de cualquier capacidad, formateada en FAT32, con el `bootcode.bin` más reciente (y, si hace falta, un archivo vacío `timeout`). La Raspberry Pi arranca desde la tarjeta, y el sistema operativo y los datos siguen en el *pendrive*, sin reinstalar nada. Es el modo documentado oficialmente y la solución que funcionó en el caso de OctoPrint con la misma placa y cámara.
2. **Reemplazar el *pendrive* por una microSD de 32 GB**, con el sistema reinstalado según la configuración del 01/10. Así el arranque no depende del USB. Requiere reinstalar; el *pendrive* se conservaría como respaldo.
3. **`program_usb_boot_timeout=1`** para extender la espera a 5 s. Se descarta por ahora, el cambio se graba en una memoria OTP y es **irreversible**, y no garantiza que la cámara deje de interferir.

Cualquiera de las dos primeras implica una microSD, que debe agregarse a la lista de materiales y declararse como cambio respecto del informe anterior.

#### 5. Hora del sistema sin internet

El *pipeline* espera la sincronización por NTP antes de registrar, porque la Raspberry Pi no tiene reloj con batería. Sin internet, el sistema no registra ningún evento. Tras un corte de energía, el sistema recupera la última hora guardada, por lo que queda atrasado tanto tiempo como estuvo apagado (el 01/10 fueron 2,6 horas).

- **Solución preferida: reloj de tiempo real (RTC) con batería**, por ejemplo un DS3231 conectado por I2C. Se configura la hora una vez y se mantiene sin red. Requiere habilitarlo en `config.txt` y reemplazar en el *pipeline* la espera de NTP por una verificación de que la hora sea válida. Depende de que se compre el módulo.
- **Solución mínima, sin *hardware* adicional:** dejar de bloquear el registro. Si el reloj no está sincronizado, el evento se registra igual con una marca de "hora no confiable" y con el tiempo transcurrido desde el arranque del sistema (que no depende del reloj). Si más adelante el reloj se sincroniza, las horas marcadas se pueden corregir a partir de ese tiempo transcurrido. Mientras tanto, el orden de los eventos y la asociación patente-plaza siguen siendo correctos, que es lo que necesita la consulta del tótem.
- **Para la demostración:** sin RTC ni internet, ajustar la hora de la Raspberry Pi desde la PC por SSH al encenderla.

#### 6. Red de la maqueta y acceso al tótem

Hoy el ESP32 y la Raspberry Pi se comunican a través del punto de acceso de un celular, que además le da internet a la Raspberry Pi para sincronizar la hora. Con el RTC o con la solución mínima del punto 5, esa dependencia desaparece y se evalúa que la Raspberry Pi levante su propia red WiFi en 2,4 GHz, a la que se conecte el ESP32. De este modo el celular deja de formar parte del sistema. Como contrapartida, la Raspberry Pi queda sin internet mientras funciona como punto de acceso, por lo que el mantenimiento requiere un cable Ethernet o conectar la PC a esa red. Si no se implementa, el celular debe declararse como solución provisoria.

**Consulta al docente: acceso al tótem.** Si la Raspberry Pi levanta su propia red y queda sin internet, el servidor web que corre en ella solo es accesible desde los equipos conectados a esa red local. Esto implica una restricción del sistema: la consulta se puede hacer únicamente dentro del alcance de la red WiFi de la Raspberry Pi, y no desde cualquier celular en cualquier lugar. Antes de definirlo, se consulta al docente cómo prefiere que se resuelva.

1. **Tótem fijo en la red local:** una pantalla del estacionamiento (por ejemplo, una tablet o un celular) conectada a la red de la Raspberry Pi muestra la página de consulta. Mostrarla en la propia Raspberry Pi por HDMI no es conveniente: el sistema instalado no tiene entorno gráfico y un navegador ocuparía buena parte de la memoria que necesita el OCR.
2. **Celular del conductor conectado a la red de la Raspberry Pi:** el conductor se conecta a la red WiFi del sistema (por ejemplo, "ParkFinder") y abre la página, ayudado por un código QR impreso con la dirección de la Raspberry Pi o por un portal cautivo que la abre automáticamente. No requiere internet, pero obliga al conductor a cambiar de red, y algunos celulares avisan que la red no tiene internet.
3. **Consulta desde cualquier lugar:** requiere que la Raspberry Pi tenga salida a internet (por Ethernet o a través de un *router* de la red del lugar) y publicar el servicio.

Preguntas para el docente:

¿Es aceptable que la consulta esté restringida a la red local del sistema, ya sea con un tótem fijo (alternativa 1) o con el celular del conductor conectado a esa red (alternativa 2)? ¿O se espera que la consulta pueda hacerse desde cualquier celular con internet (alternativa 3)?

#### 7. Consistencia entre el LED y el registro (RNF03)

Como el LED lo maneja el ESP32 según su sensor, la señalización y el registro pueden diferir: una plaza en rojo sin estadía registrada si falla la lectura, o un vehículo que entra y sale mientras el ESP32 está desconectado y nunca se registra. Se mantiene la decisión del LED local, porque responde sin depender de la red, y se plantea:

- Incorporar el mensaje de última voluntad (*Last Will Testament*) para detectar la desconexión del ESP32.
- Usar la relectura de plazas con patente desconocida (punto 1).
- Definir y documentar qué garantiza el sistema y qué no.

#### 8. Escalabilidad

Con la cámara a 30 cm se cubren unos 28 cm de ancho, es decir, dos plazas. Escalar requiere más cámaras u otra óptica, y la arquitectura actual asume una sola cámara con una única cola de eventos. No se va a resolver y quedará registrada como limitación conocida del sistema.

### Próximos pasos

Ordenados por dependencia:

1. Conseguir una microSD para probar el arranque con `bootcode.bin` y, si se decide, el módulo RTC.
2. Prueba de arranque con la cámara conectada usando la microSD, y medición con el tester del consumo de los sensores y los LED en la protoboard.
3. Solución mínima de la hora (registro con hora no confiable) o instalación del RTC, prueba de la red propia de la Raspberry Pi con el ESP32.
4. Robustez del reconocimiento: anclar la cámara a 30 cm, repetir la corrida de 13 entradas para diagnosticar la "U", mínimo de dos lecturas coincidentes y espera definitiva.
5. En paralelo, servicio web y tótem de consulta, que no dependen del *hardware*.
6. Medición de la latencia de punta a punta y prueba de consistencia. *Last Will Testament* y firmware del ESP32 en el repositorio.

## 28/10/2026

### RTC DS3231, microSD de arranque y red propia

Se trabajo sobre los puntos 4, 5 y 6 de la entrada del 23/10: el arranque con la cámara conectada, la hora del sistema sin internet y la red de la maqueta. Se implementó y probó el RTC, se prepararon los archivos de la microSD de arranque y se recibió la respuesta del docente sobre la red propia.

### Hora sin internet: RTC DS3231

Se adquirió un módulo RTC DS3231 con memoria EEPROM 24C32 y se conectó al conector de GPIO de la Raspberry Pi por I2C, alimentado con 3,3 V:

| Módulo | Raspberry Pi |
|---|---|
| VCC | Pin 1 (3,3 V) |
| GND | Pin 6 (GND) |
| SDA | Pin 3 (GPIO 2) |
| SCL | Pin 5 (GPIO 3) |

No se alimenta con 5 V por dos motivos: el módulo trae un circuito que carga la pila desde VCC, que con 5 V puede dañar una pila CR2032 no recargable, y las líneas I2C quedarían a 5 V, mientras que los GPIO de la Raspberry Pi admiten 3,3 V. La EEPROM no se utiliza.

**Cambios en el código:**

- **`ocr/pipeline.py`:** antes, el *pipeline* solo registraba si el reloj estaba sincronizado por NTP. Ahora también acepta la hora si el reloj del sistema coincide con el del RTC, con una fecha posterior a 2026 y una diferencia de hasta 60 s. Si ninguna de las dos condiciones se cumple, sigue sin registrar, para no guardar estadías con una hora falsa.
- **`despliegue/hora_rtc.sh`:** se ejecuta antes de cada inicio del servicio. Si NTP ya sincronizó, guarda esa hora en el RTC, que así se corrige cada vez que la Raspberry Pi tiene internet. Si no, carga en el sistema la hora del RTC.
- **`despliegue/parkfinder.service`:** ejecuta `hora_rtc.sh` antes de iniciar el suscriptor.

**Configuración en la Raspberry Pi**, con conexión a internet:

1. Se instaló `i2c-tools` (`hwclock`, del paquete `util-linux-extra`).
2. Se habilitó I2C y se agregó el *driver* del RTC al final de `/boot/firmware/config.txt`, en la sección `[all]`: `dtoverlay=i2c-rtc,ds3231`.
3. Después de reiniciar, `i2cdetect` mostró el RTC en la dirección 0x68 (tomada por el *driver*) y la EEPROM en 0x57, y el sistema lo registró como `/dev/rtc0`. La primera lectura dio error, como se esperaba en un RTC que nunca se había puesto en hora.

**Puesta en hora.** El primer intento de guardar la hora en el RTC se hizo apenas reiniciada la Raspberry Pi, cuando NTP todavía no había sincronizado: la hora del sistema venía de `fake-hwclock` (la última guardada) y NTP la corrigió después en 39 s. Se volvió a guardar una vez sincronizado, y el RTC quedó coincidiendo al segundo con el sistema. Por eso `hora_rtc.sh` solo escribe el RTC cuando NTP ya sincronizó.

Se copió a la Raspberry Pi el código nuevo y se instaló el servicio, que queda **deshabilitado** hasta resolver el arranque con la cámara conectada.

**Pruebas:**

| Prueba | Resultado |
|---|---|
| Lógica nueva en la PC, simulando la lectura del RTC | Con el RTC en hora se acepta; con 2 horas de diferencia, con un RTC sin pila (que vuelve al año 2000) o sin RTC, se rechaza. |
| NTP desactivado y hora del sistema atrasada 2 horas a propósito | El *pipeline* rechaza la hora (ni NTP ni RTC). Al ejecutar `hora_rtc.sh`, la hora se carga desde el RTC, coincide con la de la PC y el *pipeline* la acepta. |
| Reinicio con NTP desactivado | El propio kernel de Linux carga la hora del RTC a los 11 s del arranque y la hora coincide con la de la PC. No hace falta internet ni el servicio. |
| Apagado durante unos 10 minutos sin alimentación, y encendido | `fake-hwclock` cargó la hora del apagado (10 minutos atrasada) y a los 10,8 s el RTC la corrigió. Cuando NTP sincronizó, solo tuvo que ajustar 0,12 s. |

Las pruebas mostraron que el kernel carga la hora desde el RTC en cada arranque. `hora_rtc.sh` queda para actualizar el RTC cuando hay internet y como respaldo antes de cada inicio del servicio.

**Funcionamiento sin internet.** Con la red propia, NTP no va a sincronizar y el RTC no se va a corregir solo. El DS3231 tiene compensación de temperatura y, según su hoja de datos, se desvía unos ±2 ppm, es decir, alrededor de un minuto por año, lo que no afecta el registro de estadías. Para corregirlo basta con conectar la Raspberry Pi a internet cada tanto y ejecutar `sudo hwclock -w`.

### Arranque con la cámara conectada: microSD con `bootcode.bin`

Se dejaron listos en la PC los dos archivos que irán en la microSD (4 u 8 GB, SanDisk, a confirmar), formateada en FAT32:

- `bootcode.bin`, copiado de la partición de arranque del *pendrive* (`/boot/firmware`) sin descargarlo, y verificado como idéntico al original. Corresponde al *firmware* de septiembre de 2026.
- `timeout`, un archivo vacío que extiende a 6 s la espera del *pendrive* durante el arranque.

El sistema operativo, el código y la base de datos siguen en el *pendrive*, por lo que no hay que migrar ni reinstalar nada. La prueba consistirá en 5 arranques en frío con la cámara conectada. Si falla, la alternativa es copiar a la tarjeta la partición de arranque completa, de modo que el arranque no dependa del USB hasta que Linux esté en funcionamiento.

### Red propia: respuesta del docente

El docente respondió la consulta de la entrada del 23/10 sobre el acceso al tótem:

- Que la consulta funcione **solo dentro de la red de la Raspberry Pi** es adecuado: coincide con lo planteado en el Plan, un tótem en el estacionamiento y todo local. La consulta desde cualquier lugar no hace falta; se puede mencionar como trabajo a futuro.
- Se adopta la **alternativa 1**: una *tablet* o un celular conectado a la red de la Raspberry Pi, que muestra la página de consulta y funciona como tótem. Si sobra tiempo, se puede agregar un código QR impreso para que el conductor acceda desde su celular. Se descarta el portal cautivo.
- Aunque la Raspberry Pi genere su propia red WiFi, el puerto Ethernet queda libre: si hace falta internet para instalar o actualizar algo, se conecta un cable.
- Se debe dejar escrito como **restricción del sistema** y, en el próximo informe, como **cambio** respecto de lo anterior: se elimina el punto de acceso del celular.

**Restricción del sistema:** el tótem y la consulta por patente solo funcionan dentro de la red WiFi que genera la Raspberry Pi. La Raspberry Pi no tiene acceso a internet durante el funcionamiento; la hora la mantiene el RTC.

La red propia se aplicará **al final**, una vez implementado el resto (microSD de arranque, servicio web y tótem), para que la Raspberry Pi conserve el acceso a internet mientras haya que instalar paquetes o modificar el código.

### Próximos pasos

1. Preparar la microSD y hacer las 5 pruebas de arranque con la cámara conectada. Si funciona, habilitar el servicio para que arranque al encender.
2. Servicio web y página del tótem.
3. Al final, aplicar la red propia de la Raspberry Pi, actualizar el ESP32 para que se conecte a ella y repetir la prueba de integración. Usar el puerto Ethernet cuando haga falta internet.

## 04/11/2026

### Avance sobre los próximos pasos de la entrada anterior

Se completaron los dos primeros puntos pendientes: el arranque de la Raspberry Pi con la cámara conectada y el servicio web con la página del tótem. El tercero, la red propia de la Raspberry Pi, queda para más adelante.

### 1. Arranque con la cámara conectada

Se preparó la microSD, formateada en FAT32, con dos archivos: `bootcode.bin`, copiado de la partición de arranque del *pendrive*, y `timeout`, un archivo vacío que extiende la espera del *pendrive* durante el arranque. El sistema operativo, el código y la base de datos siguen en el *pendrive*.

Se hicieron 3 arranques en frío con la cámara C270 conectada y los 3 fueron correctos. Los arranques del 03/11 y del 04/11, con cámara, *pendrive*, microSD, RTC y ESP32 conectados, también fueron correctos: en total, **5 de 5**. Por eso se habilitó el servicio `parkfinder`, que ahora arranca solo al encender la Raspberry Pi. En cada arranque se comprobó además que el RTC carga la hora y que no hay bajas de tensión (`throttled=0x0`).

### 2. Servicio web y página del tótem

Se desarrolló el servicio web que consulta el conductor desde el tótem para saber en qué plaza dejó su vehículo (RF06).

**Servidor.** Se utilizó Flask para la aplicación y *waitress* como servidor, que es el que recomienda Flask para uso real, en lugar de su servidor de desarrollo. Atiende en el puerto 80, así el usuario escribe la dirección sin número de puerto. Corre como un servicio de *systemd* aparte del OCR (`parkfinder-web`), con el usuario `g2` y permiso solo para usar el puerto 80, sin ejecutarse como *root*. Si la cámara o el OCR fallan, el tótem sigue respondiendo con lo que ya está registrado. Lee la base SQLite que escribe el suscriptor en modo de solo lectura, por lo que no interfiere con el registro de estadías.

| Ruta | Qué devuelve |
|---|---|
| `GET /` | Página del tótem |
| `GET /api/patente/<patente>` | Plaza, lado y hora de ingreso de la estadía abierta de esa patente. Si no se encuentra, indica las plazas ocupadas cuya patente no se pudo leer, porque el vehículo puede estar en alguna de ellas. Si el formato no es válido, responde con error. |
| `GET /api/estado` | Si cada plaza está libre u ocupada. No incluye patentes: el tótem es de uso público y no debe mostrar qué vehículo está en cada plaza. |

La patente se acepta con espacios, guiones o minúsculas y se valida con las mismas reglas que el OCR (formato viejo `ABC 123` y Mercosur `AB 123 CD`).

**Página.** La página no usa bibliotecas externas ni servicios de internet: las fuentes (Overpass, con licencia libre SIL OFL) se sirven desde la propia Raspberry Pi, porque con la red propia no va a haber internet. Se adapta a celular, tablet y notebook. Tiene dos pantallas:

- **Búsqueda:** un campo con forma de patente Mercosur, que ordena los caracteres mientras se escribe (`ab123cd` se ve como `AB 123 CD`), y un plano de la maqueta con las plazas. Cada plaza muestra si está libre u ocupada con un punto verde o rojo, igual que el LED físico de la plaza, y un resumen como "1 de 2 plazas libres". El plano se actualiza cada 5 s.
- **Resultado:** el número de plaza en grande, el lado respecto de la entrada, la patente y la hora de ingreso. En el plano, la plaza del usuario se resalta en azul y se dibuja un recorrido punteado desde la entrada. La pantalla vuelve sola a la búsqueda a los 30 s, con una barra que muestra el tiempo restante.

<div align="center">
<table>
  <tr>
    <th>Búsqueda</th>
    <th>Resultado</th>
    <th>Patente no encontrada</th>
  </tr>
  <tr>
    <td><img width="200" alt="Pantalla de búsqueda" src="https://github.com/user-attachments/assets/8780a4f5-a84b-4143-8eb1-3dd766c2cca9" /></td>
    <td><img width="200" alt="Pantalla de resultado" src="https://github.com/user-attachments/assets/7be5eb55-c3d0-40b8-a6ed-d07cff16b4d6" /></td>
    <td><img width="200" alt="Patente no encontrada" src="https://github.com/user-attachments/assets/77229e9a-f9e3-42a8-8f5e-41192cb70d6e" /></td>
  </tr>
</table>
</div>

Los mensajes de error (patente no encontrada, formato inválido o sistema sin respuesta) se borran solos a los 12 s, o antes si cambia el estado de alguna plaza, porque el mensaje puede haber quedado desactualizado. Si alguien escribe una patente y se va sin buscar, el campo se borra a los 45 s, para que el siguiente usuario no la vea.

**Pruebas.** Se escribieron 9 pruebas automáticas de la API con una base temporal: patente encontrada, escrita con espacios y minúsculas, estadía cerrada, formato inválido, plaza sin leer, estado sin patentes, base inexistente y página. Pasan todas en la PC y en la Raspberry Pi. Se probó la página en tamaño de escritorio, tablet y celular.

**Prueba con la maqueta.** Con la base vacía y las dos plazas libres, se ubicaron dos patentes en la maqueta. El sistema leyó BJ741CY en la plaza 1 y XSO059 en la plaza 2, con 2 de 2 lecturas coincidentes en cada una, y las dos se encontraron desde el tótem en un celular conectado a la misma red, en `http://parkfinder.local`. Entre el aviso del ESP32 y el registro de la patente pasaron unos 3 s.

### 3. Red propia de la Raspberry Pi

Este punto queda pendiente. Al pasar la Raspberry Pi a su propia red WiFi, deja de tener internet por WiFi, y según lo acordado con el docente el acceso a internet se haría por el puerto Ethernet. Por ahora no se cuenta con un cable Ethernet, y mientras el prototipo se siga ajustando es necesario tener internet para resolver lo que pueda surgir: instalar o actualizar paquetes, sincronizar la hora por NTP para corregir el RTC o copiar correcciones del código. Por eso, por el momento, la Raspberry Pi y el ESP32 siguen conectados a la red WiFi de la casa o al *hotspot* del celular, y la red propia se aplicará al final, cuando el prototipo esté cerrado y se consiga el cable. Para facilitar ese cambio, el ESP32 ya acepta dos redes WiFi y se conecta a la que esté disponible, de modo que se podrá agregar la red de la Raspberry Pi sin quitar las actuales.

### Próximos pasos

1. Hacer más pruebas con distintas patentes en cada plaza, para medir la tasa de lectura y el tiempo entre el aviso y el registro.
2. Colocar una pared en la maqueta detrás de las plazas, para que la cámara no vea la protoboard ni los cables.
3. Conseguir un cable Ethernet y aplicar la red propia de la Raspberry Pi, con la prueba de integración completa.

## 07/11/2026

### Robustez, latencia, consistencia y consumo

Esta entrada reúne el trabajo del 05/11 al 07/11:

- tres mejoras de robustez y consistencia planteadas en la entrada del 23/10: mínimo de dos lecturas coincidentes, relectura de plazas sin patente y aviso de desconexión del ESP32;
- ajustes de la captura;
- la medición de la latencia de punta a punta, con la que se fijó el objetivo de RNF01;
- dos mejoras sobre la reconexión del ESP32;
- la medición del consumo del circuito del ESP32.

### 1. Mínimo de dos lecturas coincidentes

**Antes:** el *pipeline* hacía hasta tres capturas por evento y registraba la lectura válida más repetida, aunque tuviera un solo voto. Una lectura incorrecta pero con formato válido se registraba sin aviso: un error silencioso. Es lo que pasó en la segunda corrida del 09/10, con `BJ741UY` en lugar de `BJ741CY`.

**Ahora:** la patente se registra solo si **al menos dos capturas leen lo mismo**. Si no hay consenso, la plaza queda ocupada con la patente sin leer, y el tótem avisa que el vehículo buscado puede estar en esa plaza. Además, se deja de capturar en cuanto ninguna lectura puede llegar a dos votos con las capturas que faltan, por ejemplo si las dos primeras no encuentran patente. Eso ahorra una lectura de OCR. El mínimo se puede configurar (`--votos-minimos`).

**Prueba en la maqueta:** con una patente alterada a propósito, las dos capturas leyeron `3741`. Como no cumple ningún formato, no sumó votos: la plaza quedó ocupada con la patente sin leer y no se registró una patente falsa.

**Requerimientos:** RF03 y RNF02. Es preferible una plaza "sin leer" a una asociación patente-plaza equivocada.

### 2. Relectura de plazas con patente sin leer

**Antes:** si la lectura fallaba, la plaza quedaba sin patente hasta que el vehículo se iba. Puede fallar por una mano que tapa la patente, un reflejo o lecturas sin consenso.

**Ahora:** el servicio vuelve a leer esa plaza **cada 10 s, hasta 6 veces** (un minuto), siempre que no haya avisos del ESP32 esperando, que tienen prioridad.

- Si la lee, completa la estadía abierta **conservando la hora de ingreso original**.
- Si la plaza se libera, deja de releer.
- Al reiniciar el servicio, también se releen las plazas que habían quedado sin patente.
- Las lecturas que completan una estadía quedan marcadas en la base.

**Prueba en la maqueta:** MPT236 se leyó primero como `MPT23`, sin formato válido, y quedó sin leer. A los 12 s, la relectura la registró con 2 de 2 lecturas.

**Requerimientos:** RNF02 y RNF03.

### 3. Aviso de desconexión del ESP32 (*Last Will Testament*)

**Antes:** si el ESP32 perdía la conexión, la Raspberry Pi no se enteraba, y el tótem seguía mostrando el último estado conocido como si estuviera al día.

**Ahora:**

- **ESP32:** al conectarse al *broker* publica `conectado` en el tópico `parkfinder/esp32/estado`. Además, registra `desconectado` como mensaje de última voluntad: el *broker* lo publica si el ESP32 deja de responder. Los dos son retenidos y con QoS 1.
- **Raspberry Pi:** el suscriptor escucha ese tópico y guarda cada cambio en la tabla `conexion_sensado` de la base.
- **Tótem:** `/api/estado` informa si los sensores están conectados, y la página muestra un aviso rojo: "Los sensores de las plazas están desconectados: el estado que se muestra puede no estar actualizado".

**Prueba en la maqueta:** al desenchufar el ESP32, el *broker* detectó la desconexión a los 15 s (el *keepalive* es de 10 s) y el tótem mostró el aviso. Al volver a enchufarlo, se reconectó, el aviso desapareció y se actualizó la plaza que se había liberado mientras estaba desconectado.

**Requerimiento:** RNF03. El sistema ahora sabe cuándo el estado de las plazas puede no estar al día. **Lo que no garantiza:** si un vehículo entra y sale mientras el ESP32 está desconectado, ese ingreso no queda registrado, porque al reconectarse solo se envía el estado actual de cada plaza.

### 4. Ajustes de la captura

Durante las pruebas con la maqueta del 03/11 y el 04/11 se hicieron tres ajustes:

- **Resolución de la cámara.** Las zonas de las plazas se calibraron con imágenes de 1280 × 960, pero el suscriptor abría la cámara a 1280 × 720. A esa resolución, la C270 recorta la imagen en lugar de escalarla, por lo que las zonas quedaban corridas respecto de la patente. Ahora la cámara se abre a la resolución de calibración, que se lee de `config/plazas.json`.
- **Espera antes de capturar.** El 09/10 se había bajado a 0 s, porque el ESP32 ya confirma 1,5 s con el vehículo quieto. En la maqueta, la mano que acomoda la caja puede seguir tapando la patente en la primera captura, así que se volvió a 1 s.
- **Zona de la plaza 2.** La cámara veía la *protoboard* y los cables entre las cajas, y la lectura de la plaza 2 quedaba al borde de su zona. Mientras se coloca una pared detrás de las plazas, se achicó provisoriamente esa zona en la Raspberry Pi.

**Requerimientos:** RF01 y RF03.

### 5. Actualización de la página del tótem

Durante una prueba, el celular siguió mostrando la versión anterior de la página, que no tenía el aviso, porque el navegador la había guardado. Ahora el servidor indica que la página y sus archivos se revisen en cada carga: si no cambiaron, responde "sin cambios" y no los reenvía.

### 6. Medición de la latencia de punta a punta (RNF01)

Hasta ahora la latencia se estimaba sumando etapas. Se agregó el código para medirla en cada entrada. El ESP32 y la Raspberry Pi no tienen relojes sincronizados, así que cada uno mide su tramo:

- **ESP32:** el aviso de cada plaza lleva, después del estado, los milisegundos transcurridos desde la primera lectura del sensor que indicó el cambio hasta la publicación, por ejemplo `ocupada 1608`. El tramo incluye la confirmación de 1,5 s, y el LED cambia al final.
- **Raspberry Pi:** mide desde que recibe el aviso hasta que registra la patente, con la espera de 1 s, las capturas y el OCR.
- **Base de datos:** las dos cifras se guardan con cada lectura, en las columnas `t_deteccion_ms` y `t_aviso_ms` de la tabla `lecturas`. Además, cada estadía apunta a la lectura de su ingreso y, si la patente se completó después, a la relectura (`relectura_id`).
- **`banco_pruebas/resumen_corrida.py`:** a partir de la base, arma la tabla de cada entrada y calcula la mediana, el mínimo y el peor caso de cada tramo.

La Raspberry Pi sigue aceptando el aviso sin el número.

El tránsito del aviso por la red no se puede medir con este método. Se estimó con 20 mensajes de eco (*ping*) desde la Raspberry Pi al ESP32: 86 ms de ida y vuelta en promedio y 151 ms como máximo, es decir, menos de 0,1 s en un sentido.

### 7. Corrida sobre la maqueta

Se hicieron 36 entradas, rotando las cuatro patentes de prueba (BJ741CY, XSO059, RE483UK y MPT236) en las dos plazas. En la primera parte se ocupó una plaza por vez. En la segunda, muchas veces se ocupó una plaza mientras la otra todavía se estaba leyendo.

**Lecturas:**

| Resultado de la entrada | Plaza 1 | Plaza 2 | Total |
|---|:---:|:---:|:---:|
| Correcta en la primera lectura | 14 | 17 | 31 (86,1 %) |
| Correcta tras la relectura | 1 | 0 | 1 (2,8 %) |
| Sin leer al final de las relecturas | 2 | 0 | 2 (5,6 %) |
| Patente incorrecta registrada | 2 | 0 | 2 (5,6 %) |
| **Total** | **19** | **17** | **36** |

Las 4 fallas fueron de la plaza 1:

| Patente | Lecturas | Resultado |
|---|---|---|
| BJ741CY | `BI741CV`, `BI741CV` | Registrada con una patente incorrecta |
| RE483UK | `LRE483UK`, `LRE483UK` | Sin leer |
| BJ741CY | `BI741CY`, `BO741CV`, `BO741CV` | Registrada con una patente incorrecta |
| RE483UK | `URE483UK`, `URE483UK` | Sin leer |

**Causa.** Se revisó la plaza 1 con `verificar_zonas.py` y con capturas de diagnóstico:

- Con la caja bien ubicada, RE483UK se leyó bien en 10 de 10 capturas.
- Después se hicieron 4 entradas más corriendo la caja a propósito, y aparecieron caracteres de más a los dos lados: `LRE483UK` a la izquierda y `RE483UK35` a la derecha.

La zona de la plaza 1 es mucho más ancha que la patente. A la derecha incluye la *protoboard*, los cables y los LED, y a la izquierda el fondo oscuro. Cuando la caja queda corrida, esos elementos quedan alineados con la patente y el recorte los toma como caracteres. Es el mismo problema que tuvo la plaza 2 con los cables, que por eso tiene la zona achicada. Se resuelve con la pared detrás de las plazas y ajustando la zona de la plaza 1.


### 8. Latencia y objetivo de RNF01

Para la latencia se tomaron las 32 entradas leídas correctamente: las 4 fallidas se deben al entorno de la maqueta y su tiempo no aporta a la medición.

**Una plaza por vez (21 entradas):**

| Tramo | Mediana | Mínimo | Peor caso |
|---|:---:|:---:|:---:|
| Detección hasta la publicación (ESP32) | 1,61 s | 1,60 s | 1,64 s |
| Recepción hasta el registro (Raspberry Pi) | 2,97 s | 2,92 s | 4,04 s |
| Dentro de ella: capturas, recorte y OCR | 1,97 s | 1,92 s | 3,04 s |
| **Total** (sin el tránsito por la red) | **4,58 s** | **4,52 s** | **5,67 s** |

Con dos capturas coincidentes, el total no superó 4,69 s en 19 de las 21 entradas. Las otras dos necesitaron una tercera captura y llegaron a 5,56 s y 5,67 s.

**Con la otra plaza leyéndose (11 entradas):** el aviso espera a que termine la lectura en curso, porque hay una sola cámara. El total fue de 7,52 s de mediana y 7,55 s como máximo.

**Objetivo:** a partir de estos valores se fija **6 s** desde que el sensor detecta el vehículo hasta que se registra la patente, y **2 s** para el LED. Los 6 s cubren el peor caso medido, 5,67 s, con margen para el tránsito por la red, y se cumplen en todas las entradas de una plaza por vez. Con dos vehículos simultáneos, el segundo se registra en menos de 8 s. Se declara como consecuencia de tener una sola cámara, la misma limitación de escalabilidad registrada el 23/10.

### 9. Hora real de ingreso

Como el aviso informa cuánto tiempo pasó desde la detección, la Raspberry Pi calcula con él la hora de llegada del vehículo: la hora del registro menos ese tiempo y lo que tardó la propia Raspberry Pi. Antes, el ingreso quedaba con la hora del registro.

La diferencia importa sobre todo cuando el ESP32 estuvo desconectado. Al reconectarse, envía el último estado de cada plaza que cambió, con el tiempo transcurrido desde la detección, y el ingreso queda con la hora real en lugar de la de la reconexión.

En los mensajes retenidos que el suscriptor recibe al conectarse, el tiempo se descarta: se calculó cuando el ESP32 los publicó, quizás mucho antes, y no sirve para fechar la detección. En ese caso, el ingreso queda con la hora del procesamiento. Pasa, por ejemplo, después de reiniciar el suscriptor.

### 10. Cambio de vehículo durante una desconexión

Revisando qué pasa al reconectarse el ESP32 apareció un caso que el sistema no detectaba. Si la plaza estaba ocupada por un vehículo A y, con el ESP32 desconectado, A salió y entró B, al reconectarse el ESP32 envía solo `ocupada`. Como la Raspberry Pi ya tenía la plaza ocupada, lo ignoraba como aviso repetido: la estadía de A seguía abierta y B nunca se registraba.

Ahora, si llega un `ocupada` para una plaza que ya figura ocupada pero la detección es posterior al ingreso registrado, el suscriptor lee la patente:

- **Otra patente:** cierra la estadía anterior y abre la nueva.
- **La misma patente**, por ejemplo porque el ESP32 se reinició y volvió a confirmar la plaza: no cambia nada.
- **No se puede leer:** conserva la estadía anterior, porque no hay forma de saber si es otro vehículo.

**Prueba en la maqueta:**

| Prueba | Pasos | Resultado |
|---|---|---|
| Otro vehículo | XSO059 en la plaza 1; se desenchufó el ESP32, se reemplazó la caja por BJ741CY y se volvió a enchufar | Al reconectarse, el suscriptor leyó BJ741CY, cerró la estadía de XSO059 y abrió la de BJ741CY. El tótem encontró BJ741CY en la plaza 1 y ya no encontró XSO059. |
| Mismo vehículo | Con BJ741CY en la plaza 1, se desenchufó y se volvió a enchufar el ESP32 sin tocar la caja | Leyó la misma patente y no cambió nada. |

En estas pruebas el ESP32 se quedó sin alimentación, así que el ingreso de BJ741CY quedó con la hora en que el ESP32 volvió a medir y no con la del cambio de caja.

**Reinicio de la Raspberry Pi.** Al volver a encender la Raspberry Pi, el estado retenido en el *broker* es el último que ya se había registrado en la base, por lo que el suscriptor lo ignora como repetido y no genera eventos falsos. Los cambios ocurridos mientras la Raspberry Pi estaba apagada los guarda el ESP32 y los envía al reconectarse.

### 11. Consumo del circuito del ESP32

Se midió con un tester el consumo de los sensores y los LED, para actualizar la estimación del Plan:

- **HC-SR04:** corriente en serie con su alimentación desde el pin VIN, reemplazando por el tester el cable entre el riel y el VCC del sensor.
- **LED bicolor:** tensión sobre la resistencia de 220 Ω, y corriente calculada como I = V / 220 Ω, sin abrir el circuito.

| Componente | Plaza 1 | Plaza 2 | Estimado en el Plan |
|---|:---:|:---:|:---:|
| HC-SR04, plaza libre | 3,24 mA | 3,26 mA | 15 mA |
| HC-SR04, plaza ocupada | 3,2 mA | 3,2 mA | 15 mA |
| LED en rojo (ocupada) | 1,169 V → 5,3 mA | 1,174 V → 5,3 mA | 20 mA |
| LED en verde (libre) | 1,051 V → 4,8 mA | 1,046 V → 4,8 mA | 20 mA |

Con las dos plazas ocupadas y los LED en rojo, el pin VIN entregó **5,15 V**. Los dos sensores y los dos LED suman unos 17 mA en el peor caso, frente a los 70 mA estimados en el Plan.

Lo que no se midió se toma de las especificaciones:

| Componente | Valor | Por qué no se midió |
|---|---|---|
| RTC | 0,2 mA como máximo, según su hoja de datos | Consume menos de lo que el tester permite medir con precisión. |
| Raspberry Pi 3 B+ | 500 mA típicos sin periféricos; el fabricante recomienda una fuente de 2,5 A | Se alimenta por USB y no hay instrumento para medir sobre ese cable. |
| ESP32 | 240 mA en los picos de transmisión WiFi, según su hoja de datos | Ídem. |
| Cámara | Sin dato del fabricante; se toma el límite de un puerto USB 2.0, 500 mA | Ídem. |

**Conclusión:** el circuito del ESP32 queda alrededor de 260 mA, por debajo de los 500 mA de un puerto USB, y la Raspberry Pi queda dentro de los 2,5 A recomendados con su cargador de 3 A. La alimentación por separado, con un cargador para cada placa, alcanza para la maqueta y deja margen para sumar plazas: cada plaza agrega unos 8,5 mA al circuito del ESP32 (3,26 mA del sensor y 5,3 mA del LED en rojo).

### Próximos pasos

1. Armado de la maqueta final: plazas, pared detrás de ellas y fijación de la cámara, con la nueva calibración de las zonas.
2. Corrida de precisión con la maqueta final.
3. Red propia de la Raspberry Pi y prueba de integración completa sin internet.

## 27/11/2026

### Maqueta final, banco de capturas, verificación por forma y corridas de precisión y latencia

Esta entrada reúne el trabajo del 25/11 al 27/11, orientado a cumplir lo que pidió la devolución del informe de avance de noviembre para la entrega final:

- repetir las corridas de precisión y de latencia en la maqueta final, con las zonas recalibradas y versionadas, separando los errores silenciosos;
- diagnosticar el error de BJ741CY y probar patentes con un 6;
- medir el caso de dos plazas a la vez como valor, no como cota;
- red propia, broker protegido y prueba sin internet.

### 1. Plan de pruebas y herramientas

Se armó un plan de pruebas para cerrar el proyecto y las herramientas para ejecutarlo:

- **Patentes nuevas.** Se imprimieron 8 patentes más, del mismo tamaño que las 4 anteriores (recuadro de 64 × 21 mm, tipografía FE-Schrift): AJ606JC, JU160OC, CY696VJ, OD806UY, JUC606, OVY360, ICJ068 y GUO660. Todas tienen un 6, para comprobar que la corrección de G por 0 no lo afecta, y letras que el OCR confundió antes: J, U, O, C, V e Y. La hoja se genera con `banco_pruebas/generar_patentes.py`.
- **Banco de capturas** (`capturar_banco.py`): toma 10 capturas de una escena fija y guarda la imagen, el recorte de cada plaza, la lectura y medidas de brillo y contraste. `correr_escenas.py` recorre la planilla de escenas y pide acomodar las cajas antes de cada una.
- **Planillas** (`banco_pruebas/planillas/`): 27 escenas del banco, con las cajas centradas, corridas 1 cm a cada lado y plazas vacías, y la secuencia de las corridas A1, A2, B y C.
- **Resumen por corrida:** `resumen_corrida.py --corrida` compara cada entrada con la patente esperada en su plaza, así sirve también cuando entran dos autos a la vez.

### 2. Maqueta final y calibración

- **Cámara:** centrada entre las dos plazas, a la altura de las patentes. Se acercó un poco respecto del prototipo: la patente mide unos 320 px de ancho, unos 5 px por milímetro.
- **Zonas** (`config/plazas.json`): las dos plazas miden lo mismo, 520 × 220 px. La patente queda con unos 100 px de margen a cada lado, unos 2 cm en la maqueta, para que el auto pueda quedar corrido. La imagen de verificación quedó guardada junto a la configuración.
- **Soporte definitivo de la cámara:** después de las corridas A1, A2 y la primera B se colocó el soporte definitivo, con la cámara centrada entre las paredes de la maqueta. Se recalibraron las zonas: las dos plazas miden 490 × 220 px, sin superponerse, y la patente queda con unos 90 px de margen a cada lado. La corrida B repetida se hizo con esta calibración.
- **RTC:** se comprobó que conserva la hora con la Raspberry Pi apagada. Al arrancar sin red, la hora del sistema salió del RTC y coincidió al segundo con la de la PC.

### 3. Banco de capturas en la maqueta final

28 escenas, 10 capturas cada una. Resultan 520 recortes con patente y 40 plazas vacías. Una escena se repitió porque las cajas se habían colocado invertidas; sus lecturas se contaron con la patente que realmente estaba en cada plaza.

| | Resultado |
|---|---|
| Plazas vacías | 40 de 40 sin lectura, sin falsos positivos |
| Patentes de octubre y noviembre (BJ741CY, RE483UK, MPT236, XSO059) | 179 de 180 lecturas correctas |
| Patentes nuevas | 272 de 340 lecturas correctas |

**Todos los errores fueron silenciosos**, es decir, otra patente válida. Eran de dos tipos:

- **0 leído como 6.** El 0 de FE-Schrift tiene un corte arriba a la derecha que Tesseract toma como la abertura de un 6. Pasa cuando el 0 va justo después de un 6: JU160OC → JU166OC (33 de 40 recortes), OVY360 → OVY366, GUO660 → GUO666 e ICJ068 → ICJ668.
- **J leída como I.** CY696VJ → CY696VI, sobre todo con la caja corrida. Además hubo un caso de BJ741CY → BS741CY.

**Diagnóstico de BJ741CY:** en la maqueta final, con la cámara más cerca, BJ741CY falló en 1 de 50 lecturas. En la corrida del 07/11 fallaba casi siempre (J → I, O o U). La hipótesis de la J pegada al borde del recorte se probó agrandando el recorte a 200 px de alto y agregando 20 px de borde blanco: el resultado general empeoró del 84 % al 68 % de lecturas correctas, así que se descartó.

### 4. Mitigación: verificación por la forma del carácter

**Antes:** las confusiones 0/6 y J/I-O-U daban otra patente válida, que la validación de formato no detecta y el voto entre capturas no corrige, porque las capturas de una escena fija fallan igual.

**Ahora:** después del OCR, `ocr/verificar_forma.py` separa los caracteres del recorte, con las mismas manchas que ya usa el recorte para ubicar la patente, y revisa por forma los casos ambiguos:

- **0 o 6:** el 6 tiene una barra horizontal a media altura (la parte de arriba de su lazo) y el 0 está hueco en el medio. Se cuentan las columnas centrales con un trazo que empieza a media altura. En el banco, los 550 seis la tienen en al menos la mitad de las columnas y ninguno de los 340 ceros la tiene en ninguna.
- **I o J:** en FE-Schrift la I es angosta y la J se ensancha por el gancho. La relación ancho/alto va de 0,46 a 0,50 en la I y de 0,59 a 0,64 en la J.
- **J leída como O o U:** la J no tiene trazo arriba a la izquierda. En esa zona tiene 0 % de tinta en las 290 J del banco; la O tiene al menos 55 % y la U, al menos 67 %.

Si la cantidad de caracteres separados no coincide con la lectura, por ejemplo por dos caracteres pegados, la lectura queda como estaba. Se activa en el servicio con `--verificar-forma`.

**Resultados:**

| | Correctas | Errores silenciosos |
|---|---|---|
| Banco del 27/11, sin verificación | 451 de 520 | 67 |
| Banco del 27/11, con verificación | 517 de 520 | 1 |
| Diagnóstico de BJ741CY del 07/11, sin verificación | 4 de 12 | 8 |
| Diagnóstico de BJ741CY del 07/11, con verificación | 12 de 12 | 0 |

Los umbrales se fijaron con el banco del 27/11. Las capturas del 07/11 no se usaron para ajustarlos, y las corridas A y B son datos nuevos.

### 5. Corridas en la maqueta final

Se hicieron con el servicio corriendo con la verificación activada, el ESP32 en la red de la casa y la base de datos vacía. Las lecturas anteriores quedaron respaldadas en la Raspberry Pi. Se guardó el recorte de cada captura (`--guardar-capturas`) para poder revisarlas.

**A1 y A2: un vehículo por vez (RNF01 y RNF02).** Cada patente entra una vez en cada plaza. En A2, dos cajas se retiraron mientras la relectura seguía en curso y se repitieron.

| | A1 | A2 |
|---|---|---|
| Entradas | 24 | 26 |
| Correcta en la primera lectura | 23 | 24 |
| Correcta tras la relectura | 1 | 0 |
| Sin leer (relectura interrumpida) | 0 | 2 |
| Incorrecta (error silencioso) | 0 | 0 |
| Latencia total: mediana / peor caso | 4,70 / 5,68 s | 4,72 / 5,69 s |

La verificación por forma corrigió lecturas que se habrían registrado mal en 6 entradas: OVY366, CY696VI, JU166OC, ICJ668 y dos veces GUO666.

La latencia se reparte así: detección en el ESP32, 1,6 s, que incluye la confirmación de 1,5 s; Raspberry Pi, 3,1 s, de los cuales el OCR ocupa 2,1 s.

**B: dos plazas a la vez.** Son 11 pares (uno repetido), 22 entradas. **22 de 22 se leyeron bien en la primera lectura, sin errores silenciosos.**

- La primera plaza de cada par tarda lo mismo que en A, unos 3,1 s en la Raspberry Pi.
- La segunda espera a que termine la primera, porque hay una sola cámara: **5,9 s de mediana en la Raspberry Pi**, con un peor caso de 6,8 s.

### 6. Desconexiones del ESP32 en la corrida B

Durante la corrida B, el ESP32 se desconectó del broker 4 veces, siempre al publicar dos avisos seguidos. No se perdió ningún evento: el ESP32 guardó los avisos y los publicó al reconectarse. Pero esas dos entradas registraron 9,3 s y 6,9 s de detección.

**Causa:**

- El broker registró cada caída como un cierre de la conexión por parte del ESP32. El puerto de origen siguió la numeración en cada reconexión, así que no hubo reinicio por alimentación.
- El ESP32 usa el ahorro de energía del WiFi por defecto, y el ping desde la Raspberry Pi va de 27 a 119 ms.
- La biblioteca MQTT esperaba como máximo 1 s el acuse del broker.
- Con dos publicaciones seguidas, ese tiempo a veces no alcanzó.

**Cambio en el firmware:** se desactivó el ahorro de energía del WiFi (`WiFi.setSleep(false)`) y la espera del acuse pasó a 3 s. Se cargó con el IDE de Arduino 2.3.10, núcleo esp32 3.3.12 y placa *ESP32 Dev Module*.

**Arranque en frío:** con el firmware nuevo, el sistema se apagó y se volvió a encender completo: la Raspberry Pi tomó la hora del RTC, sin bajas de tensión (`throttled=0x0`), y el ESP32 se conectó solo.

### 7. Corrida B repetida

Con el firmware nuevo, el soporte definitivo, las zonas recalibradas y la base vacía, se repitió la corrida B: 10 pares, 20 entradas.

| | Resultado |
|---|---|
| Correcta en la primera lectura | 19 |
| Correcta tras la relectura | 1 (AJ606JC: las dos primeras capturas leyeron AJ606JIC, sin formato válido) |
| Incorrecta (error silencioso) | 0 |
| Desconexiones del ESP32 | 0 (4 en la primera B) |

Latencia en los 9 pares en que la segunda plaza esperó a la primera:

| | Mediana | Peor caso |
|---|---|---|
| Primera plaza, Raspberry Pi | 3,09 s | 3,11 s |
| Segunda plaza, Raspberry Pi | 5,74 s | 6,00 s |
| Segunda plaza, total desde la detección | 7,54 s | 7,81 s |

La detección en el ESP32 tuvo una mediana de 1,60 s. En una entrada llegó a 2,23 s, por encima de los 2 s del objetivo del LED: si una lectura del sensor contradice el cambio, por ejemplo porque la caja se mueve al apoyarla, la confirmación de 1,5 s vuelve a empezar.


### 8. Prueba de desconexión del ESP32

Sobre la maqueta final, con el firmware nuevo:

1. Se registraron BJ741CY en la plaza 1 y RE483UK en la plaza 2.
2. Se desenchufó el ESP32: el broker publicó la última voluntad, el servicio registró la desconexión y el tótem mostró el aviso de sensores desconectados.
3. Con el ESP32 apagado se retiró la caja de la plaza 1 y se reemplazó RE483UK por MPT236 en la plaza 2.
4. Al enchufarlo, el ESP32 midió las plazas antes de encender los LED, se reconectó y publicó el estado de cada una.

| | Resultado |
|---|---|
| Tótem | Aviso de desconexión mientras el ESP32 estuvo apagado; desapareció al reconectarse |
| Plaza 1 | Se cerró la estadía de BJ741CY |
| Plaza 2 | Se leyó la patente, se detectó el cambio de vehículo, se cerró RE483UK y se abrió MPT236 |
| Hora de ingreso de MPT236 | La de la nueva medición del ESP32, no la de llegada (limitación conocida con el ESP32 sin alimentación) |


### 9. Broker con usuario y permisos (preparado, sin aplicar)

Se preparó la configuración de Mosquitto en `despliegue/mosquitto/`:

- sin acceso anónimo;
- con usuario y contraseña;
- con permisos por tópico: el ESP32 solo publica en `parkfinder/plaza/+` y `parkfinder/esp32/estado`, y el servicio de la Raspberry Pi solo lee `parkfinder/#`.

El servicio toma las credenciales de `config/mqtt.env`, y el ESP32, de `credenciales.h`; ninguno de los dos archivos se versiona. Se aplica junto con la red propia de la Raspberry Pi, al final de las pruebas.

### 10. Pendientes

- Red propia de la Raspberry Pi como punto de acceso, broker con usuario y permisos, y corrida C sin internet.
- Antes de pasar a la red propia: revisar por qué, al encenderse, el ESP32 a veces se vuelve a conectar al broker unos 20 s después de la primera conexión (pasó en un arranque en frío y en la prueba de desconexión). Se propone publicar el motivo del último reinicio para diagnosticarlo.
- Video del flujo completo (3 minutos como máximo), fotos de la maqueta y capturas del tótem.

## 28/11/2026

### Arranque del ESP32, broker protegido, red propia y prueba de integración sin internet

### 1. Reinicios del ESP32 al encenderse

En las pruebas del 27/11, al encenderse, el ESP32 a veces se volvía a conectar al broker unos 20 s después de la primera conexión, y en algunos arranques quedaba trabado: los LED se apagaban y no respondía hasta desenchufarlo. Para diagnosticarlo se agregó al firmware un mensaje de arranque en el tópico `parkfinder/esp32/arranque`. En cada conexión publica:

- el motivo del último reinicio (`esp_reset_reason()`: encendido, *brownout*, *software*, *watchdog*, etc.);
- los milisegundos que lleva encendido;
- el último error de la biblioteca MQTT al perder la conexión anterior.

**Primer hallazgo: reinicio al transmitir.** El mensaje mostró un reinicio por software a los 8,7 s de encender, justo después de la primera conexión. El reinicio coincide con el pico de corriente de la radio WiFi al transmitir, y se mitigó transmitiendo con potencia reducida (8,5 dBm en lugar de 19,5 dBm), suficiente para la distancia de la maqueta. Primero se aplicó al conectarse. Como el arranque en frío seguía fallando, se aplicó desde el inicio del WiFi, porque al encender todo junto el ESP32 busca la red más de un minuto, hasta que la Raspberry Pi la levanta.

**Causa de fondo: el ECHO de la plaza 1 en el GPIO 12.** Con el monitor serie conectado durante un arranque en frío, el ESP32 se reinició por *watchdog* mientras buscaba la red, y después no volvió a arrancar: 155 intentos seguidos con errores de lectura de la memoria flash (`csum err`) y el modo de arranque `boot:0x33` en lugar del normal `0x13`. El GPIO 12 es un pin de arranque del ESP32: al reiniciarse, su nivel elige la tensión de la memoria flash, y en alto la fija en 1,8 V, con la que no puede leer su programa. El ECHO del HC-SR04 de la plaza 1 estaba en ese pin. Si el ESP32 se reinicia con el ECHO en alto, queda reintentando el arranque hasta que se corta la alimentación. Por eso los cuelgues parecían aleatorios.

**Cambio:** el ECHO de la plaza 1 pasó al GPIO 35, un pin solo de entrada que no interviene en el arranque, igual que el GPIO 34 de la plaza 2. El divisor de tensión quedó igual. Con este cambio, cualquier reinicio vuelve a arrancar solo.

**Verificación:** tres arranques en frío seguidos de todo el sistema, encendiendo la Raspberry Pi y el ESP32 a la vez. En los tres:

- el ESP32 confirmó las plazas y encendió los LED en menos de 2 s;
- buscó la red entre 43 y 49 s, hasta que la Raspberry Pi la levantó, y se conectó solo;
- no hubo reinicios ni arranques fallidos;
- una caja colocada después se registró y se encontró en el tótem.

**Requerimientos:** RF02, RF05 y RNF03.

### 2. Broker con usuario y permisos

Se aplicó la configuración de Mosquitto preparada el 27/11 con `despliegue/red_propia.sh broker`:

- sin acceso anónimo: un cliente sin usuario recibe `not authorised`;
- usuario `esp32`, que solo publica en `parkfinder/plaza/+`, `parkfinder/esp32/estado` y `parkfinder/esp32/arranque`;
- usuario `parkfinder-pi`, que solo lee `parkfinder/#`.

El servicio de la Raspberry Pi toma su clave de `config/mqtt.env`, y el ESP32 de `credenciales.h`. Las claves se ingresan en la Raspberry Pi y no se versionan.

### 3. Red propia de la Raspberry Pi

Con `despliegue/red_propia.sh ap`, la Raspberry Pi pasó a generar la red WiFi `ParkFinder`:

- banda de 2,4 GHz, canal 6, WPA2;
- la Raspberry Pi queda en 10.42.0.1 y reparte direcciones;
- el tótem se abre en `http://10.42.0.1`;
- la red se levanta sola al encender.

El ESP32 quedó configurado solo con la red `ParkFinder`. Con una segunda red definida, podría quedar conectado a la red de la casa, donde ya no está la Raspberry Pi.

**Tránsito por la red propia:** con el ESP32 conectado por USB a la PC, se tomó del monitor serie el tiempo en que el broker confirma cada aviso (ida y vuelta). En 21 avisos dio una mediana de 60 ms y un máximo de 89 ms, menos de 0,05 s en un sentido.

**Requerimientos:** RF06, RNF01 y RNF03.

### 4. Corrida C: integración completa sin internet

Con la red propia, el broker protegido y sin internet, se ingresaron las 12 patentes de a una, alternando las plazas. Después de cada registro se buscó la patente en el tótem, un celular conectado a la red `ParkFinder`.

| | Resultado |
|---|---|
| Patentes registradas correctamente | 12 de 12 |
| Encontradas en el tótem, en la plaza correcta | 12 de 12 |
| Errores silenciosos | 0 |
| Latencia total (sin el tránsito por la red) | 4,62 s de mediana, 5,70 s como máximo |

Cuatro cajas se colocaron a propósito corridas hacia los bordes de su plaza o hacia el centro de la maqueta (BJ741CY, ICJ068, RE483UK y OD806UY), y se leyeron sin problemas. Una patente escrita con un error en el tótem (XSP059) dio el mensaje de patente no encontrada, como corresponde.

**Requerimientos:** RF01 a RF06.

### 5. Desconexión del ESP32 con la red propia

Con la plaza 1 ocupada, se desenchufó el ESP32:

- el tótem mostró el aviso de sensores desconectados;
- se retiró la caja con el ESP32 apagado;
- al enchufarlo, el aviso desapareció y la plaza 1 pasó a libre.

**Requerimiento:** RNF03.

### 6. Pendientes

- Video del flujo completo (3 minutos como máximo), fotos de la maqueta final y capturas del tótem.
- Medición del consumo de la Raspberry Pi con el OCR en marcha.
