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



