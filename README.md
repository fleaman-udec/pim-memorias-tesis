# pim-memorias-tesis
Temas disponibles para Proyectos de Ingeniería Mecánica, Memorias de Título y Tesis de Magíster. Otros temas a convenir. 
Contacto al correo fleaman@udec.cl



## (No disponible) Metodología para el análisis de órdenes sin tacómetro en el monitoreo de condición de engranajes
#### Descripción
El análisis de órdenes permite comparar las vibraciones de una transmisión por engranajes a distintas velocidades de giro. Para aplicarlo se necesita una referencia de giro, que habitualmente se obtiene con un tacómetro. Cuando el eje es de difícil acceso, instalar ese sensor puede ser complicado. También este sensor puede fallar por distintos motivos. Este trabajo busca obtener la referencia de giro a partir de las vibraciones que ya se registran para el monitoreo de condición.
#### Objetivo general
Desarrollar y validar experimentalmente un método de análisis de órdenes sin tacómetro a partir de vibraciones de una transmisión por engranajes rectos en condiciones de operación sin fallas.
#### Objetivos específicos
* Simular señales de vibración mediante un modelo fenomenológico de una transmisión por engranajes rectos para estudiar la evolución de las componentes de giro y de engrane bajo distintos perfiles de velocidad.
* Desarrollar un método que estime la velocidad angular de un eje de referencia a partir de las vibraciones y utilice esa estimación para obtener el espectro de órdenes.
* Adquirir señales sincronizadas de vibración y velocidad angular en un banco de ensayos con engranajes sanos, bajo regímenes de velocidad constante y variable, a distintos niveles de carga y considerando influencia del montaje.
* Evaluar el método propuesto frente a métodos existentes sin tacómetro y al análisis de órdenes basado en la medición tacométrica, cuantificando el error de estimación de velocidad y las diferencias en la posición y amplitud de las órdenes de interés.


## (No disponible) Medición de vibraciones mediante cámara de alta velocidad aplicada al diagnóstico de rodamientos
#### Descripción
En equipos donde es difícil montar un acelerómetro en el punto de interés, una cámara permite observar el movimiento de la carcasa sin contacto. Para el diagnóstico de rodamientos, la pregunta es si ese movimiento contiene información suficiente para distinguir un rodamiento sano de uno con falla. El trabajo busca determinar bajo qué condiciones de velocidad y carga esa diferencia puede identificarse a partir del video.
#### Objetivo general
Evaluar la capacidad de una cámara de alta velocidad para reproducir las vibraciones medidas con un acelerómetro y distinguir entre rodamientos sanos y con falla bajo distintas condiciones de operación.
#### Objetivos específicos
* Adquirir videos de alta velocidad y señales de aceleración sincronizados en un banco de ensayos, con rodamientos sanos y con falla a distintas velocidades y cargas.
* Obtener el desplazamiento vibratorio de la carcasa a partir del video y estimar la aceleración en la dirección de medición del acelerómetro.
* Cuantificar el error entre la aceleración estimada a partir del video y la medida con el acelerómetro, comparando las formas de onda y los espectros en la banda de frecuencias común.
* Evaluar qué indicadores de vibración extraídos del video permiten distinguir entre rodamientos sanos y con falla, y comparar su desempeño con el de los indicadores obtenidos del acelerómetro para cada condición de velocidad y carga.





## Estimación de la granulometría de partículas al interior de tambor rotatorio usando ultrasonido aerotransportado y aprendizaje supervisado
#### Descripción
Conocer la granulometría mientras molinos de minería están en operación permitiría seguir los cambios en la distribución de tamaños sin extraer una muestra para cada estimación. El trabajo parte de la hipótesis de que las señales ultrasónicas registradas durante el movimiento de las partículas contienen información sobre su tamaño. La pregunta es si esa información permite estimar la granulometría con suficiente precisión cuando varían la velocidad de giro y el ruido de fondo.

#### Objetivo general
Desarrollar y validar un método basado en ultrasonido aerotransportado y aprendizaje supervisado para estimar la granulometría de partículas en un tambor rotatorio bajo distintas condiciones de operación.

#### Objetivos específicos
* Implementar banco de ensayos de tambor rotatorio horizontal simulando molino SAG de minería de tamaño reducido.
* Registrar señales ultrasónicas para distintas granulometrías de referencia y velocidades de giro, con repeticiones por condición de ensayo.
* Desarrollar y comparar modelos de aprendizaje supervisado que estimen, a partir de las señales ultrasónicas, la proporción de material en cada intervalo de tamaño de partícula.
* Cuantificar el error de estimación en ensayos independientes de los utilizados para entrenar los modelos y evaluar cómo varía con la velocidad de giro y el nivel de ruido de fondo.







## Influencia de la temperatura en la medición de espesores por ultrasonido de tuberías de material polietileno
#### Descripción
Un medidor ultrasónico calcula el espesor a partir del tiempo de propagación y de la velocidad acústica configurada. Si la temperatura modifica esa velocidad y el ajuste del instrumento se mantiene fijo, una misma pared puede parecer más gruesa o más delgada. El trabajo busca determinar cuánto influye este efecto en tuberías de polietileno utilizadas en el transporte de relaves en minería y qué precisión puede recuperarse al corregir la medición por temperatura.

#### Objetivo general
Cuantificar el efecto de la temperatura sobre la medición ultrasónica del espesor de pared en muestras de tuberías de HDPE y UHMWPE entre aproximadamente 20 y 70 °C, y evaluar una corrección basada en la velocidad acústica de cada material.

#### Objetivos específicos
* Realizar mediciones ultrasónicas por pulso-eco a distintas temperaturas estabilizadas y establecer un espesor de referencia independiente del ultrasonido para cada condición, considerando la dilatación térmica de las muestras.
* Determinar la relación entre la temperatura y la velocidad de propagación de las ondas longitudinales en cada material.
* Cuantificar el error de espesor que se produce al mantener fija la velocidad acústica calibrada a 20 °C durante las mediciones a otras temperaturas.
* Validar la corrección por temperatura en muestras distintas de las utilizadas para ajustarla y cuantificar cuánto reduce el error de medición.







## Identificación del aflojamiento en arreglo de uniones apernadas sometidas a carga cíclica mediante aprendizaje profundo supervisado
#### Descripción
En arreglos de uniones apernadas interesa identificar qué perno empieza a aflojarse y cuánto ha perdido de apriete antes de que quede suelto. La dificultad es que la vibración de la placa también varía con la excitación del motor. El trabajo busca determinar si las vibraciones medidas en varios puntos permiten distinguir ambos efectos y orientar la inspección hacia los pernos que requieren revisión.

#### Objetivo general
Desarrollar y validar un método basado en vibraciones y aprendizaje profundo para estimar el nivel de apriete de cada perno y localizar el aflojamiento en una placa sometida a cargas cíclicas.

#### Objetivos específicos
* Implementar un banco de ensayos con un motor con masa excéntrica montado sobre una placa apernada e instrumentarlo con acelerómetros MEMS sincronizados, inicialmente uno cerca de cada perno.
* Registrar vibraciones para distintos niveles de excitación por desbalance y configuraciones de apriete controladas que abarquen desde el torque nominal hasta la soltura, variando la ubicación de los pernos afectados.
* Desarrollar modelos de aprendizaje profundo supervisado que utilicen las señales de los acelerómetros para estimar el torque de apriete de referencia de cada perno e identificar los pernos con apriete reducido o sueltos.
* Evaluar los modelos en ensayos independientes, cuantificando el error de estimación por perno y la capacidad de localizar el aflojamiento bajo distintos niveles de excitación.





## Monitoreo de salud estructural utilizando redes neuronales físicamente informadas entrenadas bajo condiciones sanas
#### Descripción
Una pérdida de rigidez puede ser una señal temprana de daño estructural. En operación, un aumento de la vibración también puede deberse a una fuerza de excitación mayor, por lo que la amplitud por sí sola es difícil de interpretar. Este trabajo busca determinar si, con fuerzas conocidas y una referencia obtenida en condición sana, es posible distinguir una pérdida de rigidez a partir de las amplitudes medidas con un acelerómetro.

#### Objetivo general
Desarrollar y validar un método para detectar pérdidas de rigidez en una barra en voladizo mediante una red neuronal físicamente informada, utilizando amplitudes de vibración medidas bajo excitación de frecuencia fija.

#### Objetivos específicos
* Implementar un banco de ensayos con una barra en voladizo excitada por un motor de velocidad fija y registrar la amplitud de aceleración para distintos niveles conocidos de fuerza centrífuga, obtenidos al variar la excentricidad.
* Desarrollar y calibrar en condición sana una red neuronal que identifique la rigidez equivalente del primer modo de flexión como parámetro ajustable, con masa equivalente conocida y amortiguamiento asumido.
* Reestimar la rigidez en ensayos independientes de la barra sana y con entallas de distinta profundidad en una posición fija, y evaluar si la pérdida estimada aumenta con la severidad del daño simulado y es consistente entre niveles de fuerza.
* Comparar los resultados del modelo con mediciones directas de rigidez de la barra y con métodos convencionales basados en análisis de vibraciones






## Transferencia de aprendizaje para el diagnóstico de fallas en máquinas rotatorias mediante vibraciones
#### Descripción
Poner en marcha un sistema de diagnóstico en una máquina nueva puede requerir varios ensayos para obtener ejemplos de cada falla. El trabajo busca aprovechar los datos que ya se tienen de otra máquina y determinar cuánto de ese aprendizaje se conserva al cambiar de equipo. Así se podrá estimar cuántos ensayos requiere la adaptación.

#### Objetivo general
Evaluar si un modelo entrenado con vibraciones de una máquina puede diagnosticar fallas en otra reduciendo la necesidad de datos etiquetados.

#### Objetivos específicos
* Implementar un banco de ensayos de máquinas rotatorias simplificado, con capacidad de inducir desbalanceamiento, desalineamiento y soltura.
* Registrar vibraciones en cuatro condiciones de salud a distintas velocidades de giro, con repeticiones independientes, y entrenar un clasificador con los datos generados.
* Evaluar el clasificador en la máquina de destino mediante transferencia directa, sin datos etiquetados de ese conjunto, y mediante el ajuste de parte del modelo con cantidades crecientes de datos etiquetados por condición.
* Comparar el modelo adaptado con uno entrenado desde cero usando la misma cantidad de datos del conjunto de destino. 





<!-- 

## Medición de ultrasonido aerotransportado usando transductores de bajo costo para evaluación de fricción.
#### Descripción
Los sistemas comerciales de medición de ultrasonido aerotransportado para diagnóstico de lubricación suelen tener un costo elevado, lo que limita su adopción en aplicaciones industriales de menor escala. Existen transductores de bajo costo capaces de captar señal en rango ultrasónico, pero su desempeño depende fuertemente de la etapa de preamplificación, que normalmente no está optimizada para esta aplicación. Este trabajo busca caracterizar y mejorar electrónicamente la preamplificación disponible, para luego validar su capacidad de detectar pérdida de lubricación en un banco de fricción, como paso hacia una alternativa de bajo costo a los sistemas comerciales.
#### Objetivo general
Desarrollar un sistema de medición de ultrasonido aerotransportado de bajo costo, optimizado en su etapa de preamplificación, para la detección de pérdida de lubricación en un banco de fricción plato-plato.
#### Objetivos específicos
* Determinar las curvas de ganancia de preamplificadores de audio disponibles usando generador de señales y osciloscopio
* Proponer modificaciones al sistema de preamplificación electrónico para mejorar medición de audio en rango ultrasónico.
* Implementar mejoras sobre banco de ensayos para fricción del tipo plato giratorio sobre plato fijo.
* Medir ultrasonido aerotransportado para detección de pérdida de lubricación en banco de ensayos.



## Desarrollo de módulos de medición inalámbrica de variables físicas basados en ESP32.
#### Descripción
La instrumentación de mediciones mecánicas suele requerir sistemas de adquisición cableados, costosos y poco flexibles para montajes distribuidos o en equipos rotativos. Los microcontroladores ESP32 permiten diseñar módulos de medición inalámbrica compactos y de bajo costo, pero se requiere desarrollo específico de hardware (PCB, carcasa) y software para cada tipo de variable física de interés. Este trabajo busca diseñar, construir y calibrar módulos para aceleración, deformación y temperatura, y evaluarlos en aplicaciones típicas de ingeniería mecánica, como alternativa flexible a los sistemas de adquisición tradicionales.
#### Objetivo general
Desarrollar y validar módulos de medición inalámbrica basados en ESP32 para aceleración, deformación y temperatura, aplicables a problemas típicos de ingeniería mecánica.
#### Objetivos específicos
* Diseñar módulos de medición para aceleración, deformación y temperatura basados en ESP32, incluyendo layout en PCB, carcasas y conexiones.
* Implementar prototipos de los tres módulos de medición integrando además el software respectivo para cada uno.
* Calibrar los prototipos con respecto a otros instrumentos de referencia.
* Probar los prototipos en aplicaciones típicas de ingeniería mecánica.


## (No disponible) Integración multimodal de imágenes RGB y emisiones acústicas para la evaluación automatizada de defectos estructurales en metales mediante redes neuronales profundas.
#### Descripción
El monitoreo de la propagación de grietas por fatiga se realiza habitualmente con técnicas ópticas o con emisión acústica de forma independiente, cada una con limitaciones: la primera requiere línea de vista directa y no captura fenómenos internos, mientras que la segunda es sensible a ruido y de difícil interpretación aislada. La combinación de ambas modalidades mediante deep learning podría aportar información complementaria y mejorar la estimación de severidad del daño respecto a usar cada técnica por separado. Este trabajo busca implementar un sistema de adquisición sincronizada y desarrollar un modelo que integre ambas señales, evaluando si efectivamente supera el desempeño de los enfoques individuales.
#### Objetivo general
Desarrollar un sistema de medición multimodal sincronizado y un modelo de deep learning que integre imágenes RGB y emisión acústica para la evaluación automatizada de severidad de defectos estructurales en metales.
#### Objetivos específicos
* Implementar sistema de medición sincronizado de imágenes y emisiones acústicas en software LabVIEW.
* Fabricar probetas del tipo CT para ensayos de fatiga, verificando solución para montaje de transductor de emisión acústica.
* Realizar ensayos de fatiga con medición en tiempo continuo de imágenes y emisión acústica para al menos 10 probetas.
* Diseñar modelo de procesamiento de datos y red convolucional 2D para relacionar datos de imagen y emisión acústica con etiquetas de severidad de grieta.
* Verificar si modelo integrado logra un mejor desempeño que modelos similares equivalentes para las técnicas por separado.


## Evaluación de aflojamiento en arreglo de uniones apernadas sometidas a carga cíclica mediante emisiones acústicas y termografía.
#### Descripción
El aflojamiento de pernos bajo carga cíclica es una causa frecuente de falla en estructuras y máquinas, y su detección temprana es difícil porque no siempre es visible ni genera cambios evidentes de vibración global. La emisión acústica y la termografía ofrecen la posibilidad de detectar micro-fricción y calentamiento local asociados al perno flojo, pero se requiere evidencia experimental sobre su sensibilidad ante distintas condiciones de apriete, posición del perno y nivel de excitación. Este trabajo busca generar esa evidencia y, a partir de ella, proponer un método capaz de localizar el perno flojo dentro de un arreglo.
#### Objetivo general
Evaluar el aflojamiento de uniones apernadas bajo carga cíclica mediante emisión acústica y termografía, y proponer un algoritmo de localización del perno flojo.
#### Objetivos específicos
* Implementar banco de ensayos para uniones apernadas utilizando motor de vibración y placa perforada.
* Realizar mediciones de emisión acústica y termografía para distintas condiciones, incluyendo: posición del perno flojo, nivel de apriete y fuerza del motor.
* Analizar estadísticamente los datos medidos para las distintas condiciones.
* Proponer algoritmo de localización de perno flojo en base al análisis y evaluar su desempeño.


## Análisis experimental de vibraciones y emisión acústica en rodamientos para distintos tipos de fallas.
#### Descripción
Los rodamientos son uno de los componentes con mayor tasa de falla en maquinaria rotativa, y la picadura (spalling) es uno de los modos de deterioro más comunes y estudiados. Sin embargo, la posición de la picadura (pista interna, externa, elementos rodantes) influye en la forma en que se manifiesta en las señales medidas, y esta relación no siempre está bien documentada de forma experimental y controlada. Este trabajo busca ampliar un banco de ensayos existente para generar rodamientos con picaduras en distintas posiciones, y así obtener datos de vibración y emisión acústica que permitan entender mejor cómo la ubicación del defecto afecta su firma diagnóstica.
#### Objetivo general
Caracterizar experimentalmente las señales de vibración y emisión acústica asociadas a fallas de picadura en distintas posiciones de rodamientos, bajo diversas condiciones de operación.
#### Objetivos específicos
* Implementar mejoras sobre banco de ensayos para rodamientos previamente construido, incluyendo soporte para tacómetro.
* Generar al menos cuatro rodamientos de prueba con defectos de tipo picadura en distintas posiciones.
* Realizar mediciones de vibración y emisión acústica para distintas condiciones de falla y condiciones de operación.
* Analizar las formas de onda y espectros de las señales medidas para las distintas condiciones.



6. Medición del movimiento vertical en vehículos mediante UAV instrumentado con proximitores ultrasónicos.
#### Descripción
#### Objetivo general
#### Objetivos específicos
* 

<!--  
## 1. Un método para selección de wavelet madre en el análisis de emisiones acústicas mediante la transformada wavelet
#### Descripción
En el análisis de emisiones acústicas (AE) en materiales, las herramientas basadas en la transformada wavelet tienen la capacidad de generar mejores resultados que herramientas basadas en la transformada Fourier. Sin embargo, un paso importante dentro de este análisis es la selección de la wavelet madre a utilizar. Esto es clave para obtener resultados satisfactorios, ya que una incorrecta selección de la wavelet madre puede llevar a conclusiones incorrectas. En el trabajo se evaluará un método de selección de wavelet madre basado en fuentes de AE del tipo Hsu-Nielsen.
#### Objetivo principal
Evaluar una propuesta de método para selección de wavelet madre en el análisis de AE en materiales.
#### Temario
* Investigación bibliográfica sobre AE
* Investigación bibliográfica sobre la transformada wavelet
* Programación del método de selección de wavelet
* Realización de experimentos para algunos casos simples
* Evaluación del método con datos experimentales de AE


## 2. Concepto de una descomposición modal empírica rápida para el análisis de señales
#### Descripción
La descomposición modal empírica (EMD) se usa para analizar señales complejas mediante su descomposición en diferentes funciones modales intrínsecas. El algoritmo para llevar a cabo esta descomposición es intensivo computacionalmente, por lo que la aplicación de la EMD en señales adquiridas con una alta tasa de muestreo puede llegar a ser sumamente lenta. Un ejemplo de esto son las señales de emisiones acústicas (AE).
#### Objetivo principal
Proponer un concepto de software para llevar a cabo una descomposición empírica rápida y comparar sus resultados con el algoritmo clásico.
#### Temario
* Investigación  bibliográfica sobre análisis de señales
* Análisis detallado del algoritmo clásico de EMD
* Desarrollo de propuestas para un algoritmo rápido
* Evaluación comparativa con señales simuladas de AE
* Evaluación comparativa con señales experimentales de AE


## 3. Modelación de sistemas dinámicos mediante redes neuronales artificiales
#### Descripción
Las redes neuronales artificiales (ANN) son en la actualidad el método más versátil dentro del aprendizaje automático (machine learning) para generar modelos de clasificación y regresión a partir de datos. Es decir, ellas tienen la capacidad de aprender las relaciones funcionales entre datos de entrada y datos de salida sin la necesidad de definir las ecuaciones analíticas que gobiernan el fenómeno en cuestión. En los últimos años han surgido tipos de ANN que son capaces de predecir el comportamiento de sistemas dinámicos sin la necesidad de establecer las ecuaciones diferenciales del movimiento, lo cuál tiene un gran potencial dentro de la ingeniería mecánica. Existen modelos que utilizan ANN clásicas como el perceptrón multicapa, o bien modelos más avanzados que utilizan las formulaciones de la mecánica de Lagrange y de Hamilton.
#### Objetivo principal
Establecer modelos de ANN que permitan modelar el movimiento de sistemas dinámicos del tipo masa-resorte-amortiguador.
#### Temario
* Investigación bibliográfica sobre ANN
* Simulación numérica de sistemas dinámicos
* Diseño y programación de modelos ANN en Python
* Comparación de resultados de modelos ANN con resultados analíticos
* Aplicación a caso experimental en laboratorio


## 4. Diagnóstico de fallas en máquinas mediante clasificación automática de imágenes tiempo-frecuencia
#### Descripción
Una poderosa herramienta de análisis para el diagnóstico de fallas en máquinas son las transformadas tiempo-frecuencia. Algunas de ellas son la transformada corta de Fourier, las transformadas wavelet o la transformada Hilbert-Huang, entre otras. Estas transformadas se usan para generar una representación gráfica (imagen) de la distribución de energía de una señal vibratoria en los dominios tiempo y frecuencia. Debido a la compleja interpretación de sus resultados, se hace necesario contar con metodologías que permitan un análisis con mayor grado de automatización. En este sentido, las técnicas del aprendizaje automático para clasificación de imágenes tienen un gran potencial para avanzar en esta dirección.
#### Objetivo principal
Desarrollar una metodología de clasificación automática de fallas mediante imágenes tiempo-frecuencia utilizando aprendizaje automático.
#### Temario
* Investigación bibliográfica sobre transformadas tiempo-frecuencia
* Investigación bibliográfica sobre técnicas de clasificación de imágenes
* Definir casos de estudio de fallas a considerar
* Diseño y programación una metodología de análisis en Python
* Evaluación de la metodología con señales simuladas y/o medidas


## 5. Generación de datos sintéticos mediante redes generativas antagónicas para el diagnóstico de condición de máquinas
#### Descripción
En el diagnóstico de condición de máquinas mediante aprendizaje automático es común no contar con suficientes datos como uno quisiera para poder entrenar un modelo de predicción. Una forma de enfrentar esto es mediante la generación de datos sintéticos que sean diferentes a los reales, pero que a la vez sean plausibles de ocurrir. Para este efecto, las redes generativas antagónicas son algoritmos consistentes en un generador y un evaluador. El generador produce datos sintéticos en base a datos reales y el evaluador intenta descubrir si los datos que le llegan son sintéticos o reales. La idea es intentar "engañar" al evaluador hasta el punto en que no pueda distinguir entre datos reales y sintéticos.
#### Objetivo principal
Implementar red generativa antagónica para mejorar el desempeño de modelos clasificadores de fallas en máquinas
#### Temario
* Investigación bibliográfica sobre redes generativas antagónicas
* Definición del caso de estudio de diagnóstico de falla en máquina
* Implementación y programación del modelo generativo en Python
* Entrenamiento de modelos de clasificación solo con datos reales y con datos sintéticos y reales
* Evaluación del desempeño de la estrategia


## 6. Análisis experimental de emisiones acústicas generadas por contacto entre dientes de engranajes (*)
#### Descripción
En las transmisiones por engranajes los dientes están sometidos a diferentes instancias de contacto deslizante y rodante entre ellos. Con el afán de analizar los efectos de estas interacciones en las emisiones acústicas (AE) generadas, previamente se diseñó un banco de ensayos que replica el contacto deslizante-rodante que ocurre entre los dientes. El banco de ensayos deberá ahora ser fabricado, montado, evaluado y puesto en marcha para realizar mediciones de AE en distintas condiciones de carga y velocidad de manera sistemática.
#### Objetivo principal
Implementar y operar un banco de ensayos de dientes de engranaje para análisis de emisiones acústicas
#### Temario
* Fabricación y puesta en marcha del banco de ensayos
* Análisis del contacto entre dientes de engranaje
* Investigación bibliográfica sobre AE y su medición
* Realizar mediciones de AE para distintas condiciones
* Análisis de datos experimentales


## 7. Simulación de las ondas de emisiones acústicas generadas por fricción en ANSYS LS-DYNA (*)
#### Descripción
Las emisiones acústicas (AE) son ondas de esfuerzo elástico de muy alta frecuencia producidas por liberaciones de energía de deformación en sólidos. Una de las principales fuentes de AE en máquinas es la fricción. Debido a que las características de las ondas de AE pueden aportar información respecto del proceso o condición de la máquina, es importante contar con herramientas que permitan conocer mejor su mecanismo de generación. En particular, se desea estudiar el caso del contacto entre un cilindro y una superficie plana mediante simulaciones numéricas en ANSYS LS-DYNA.
#### Objetivo principal
Obtener las formas de onda esperadas de AE para diferentes casos de contacto entre un cilindro y superficie plana mediante simulación numérica.
#### Temario
* Investigación bibliográfica sobre fricción
* Investigación bibliográfica sobre emisiones acústicas
* Aprender a usar el módulo LS-DYNA de ANSYS
* Definir casos de estudio y realizar simulaciones
* Evaluación de resultados obtenidos


## 8. Detección experimental de defectos en estructuras mediante emisiones acústicas
#### Descripción
Las emisiones acústicas (AE) son ondas de esfuerzo elástico de muy alta frecuencia producidas por liberaciones de energía de deformación en sólidos. Al pasar sobre un defecto (grieta, picadura, etc.) durante su propagación, sus características se ven alteradas. El análisis de estas ondas y la determinación de estas alteraciones sirven para la detección de dichos defectos en distintos tipos de estructuras. Además, la combinación de varios sensores puede permitir la localización espacial de dichos defectos.
#### Objetivo principal
Detectar fallas en estructuras simples mediante el análisis experimental de emisiones acústicas.
#### Temario
* Investigación bibliográfica sobre emisiones acústicas
* Investigación bibliográfica sobre técnicas de análisis
* Definir procedimiento experimental y casos de estudio
* Realizar mediciones bajo distinas condiciones
* Analizar las señales medidas según técnicas de la literatura


## 9. Influencia de los recubrimientos de pintura en la medición de emisiones acústicas
#### Descripción
Las emisiones acústicas (AE) son ondas de esfuerzo elástico de muy alta frecuencia producidas por liberaciones de energía de deformación en sólidos. Su correcta medición requiere una preparación de la superficie en donde se ubicará el sensor con el fin de asegurar un buen acople. Esta preparación involucra pulir la superficie del sólido para remover capas de pintura que pudieran afectar la medición. Sin embargo, hay situaciones en donde no es posible remover la capa de pintura por diversas razones. En estos casos, es importante saber cómo afecta la capa de pintura a las señales medidas para no emitir juicios incorrectos respecto de su análisis.
#### Objetivo principal
Determinar la influencia de los parámetros del recubribmiento de pintura en las características de las emisiones acústicas medidas.
#### Temario
* Investigación bibliográfica sobre emisiones acústicas
* Investigación bibliográfica sobre recubrimientos de pintura
* Estudiar relación teórica entre parámetros del recubrimiento y transmisión acústica
* Realizar experimentos bajo distintas condiciones
* Analizar las señales medidas y comparación con la teoría

## 10. Implementación de sistema de medición de ultrasonido de bajo costo
#### Descripción
La inspección no destructiva por ultrasonido consiste en emitir ondas de sonido de alta frecuencia sobre un sólido y medir las reflexiones que se producen por discontonuidades en él. De esta forma, se pueden localizar posibles defectos internos, o bien, realizar otras tareas como medición de espesor o de proximidad a objetos. Hay gran variedad de instrumentos ultrasónicos, por lo que conocer las capacidades y limitaciones de cada uno de ellos es clave a la hora de poder usar la técnica con éxito. Dentro del trabajo, se propone explorar las capacidades de un instrumento de bajo costo que emite y recibe ondas ultrasónicas.
#### Objetivo principal
Caracterizar las capacidades y limitaciones de un transceptor ultrasónico de bajo costo
#### Temario
* Investigación bibliográfica sobre ultrasonido
* Analizar especificaciones de la instrumentación disponible
* Realizar configuración de los instrumentos y conexiones entre ellos
* Desarrollo de scripts para medición y análisis de datos
* Realizar pruebas experimentales bajo condiciones controladas

## 11. Integración de algoritmos y sensores para generación de imágenes acústicas
#### Descripción 

#### Objetivo general 

#### Temario


## 12.Mejoramiento de medición de vibración por video mediante integración con audio
#### Descripción 
Gracias al avance tecnológico de los sensores ópticos y el procesamiento de imágenes, es posible medir las vibraciones de un cuerpo mediante el seguimiento de puntos fijos de él. Sin embargo, este procedimiento tiene algunas desventajas como sensibilidad ante factores externos y baja tasa de muestreo. La idea del trabajo es mejorar esta medición usando integración con el sensor de presión sonora.
#### Objetivo general 
Desarrollar procedimiento para integrar video y audio en la medición de vibraciones.
#### Temario
* Investigación bibliográfica 
* Propuesta de procedimientos de integración 
* Medición de vibraciones con sensores de teléfono móvil y sensor de referencia 
* Procesamiento de datos y análisis
* Evaluación del desempeño de las técnicas

## 13. Granulometría en muestras de rocas mediante imágenes y aprendizaje profundo
#### Descripción 
#### Objetivo general 
#### Temario

## 14. Análisis de emisiones acústicas en componentes impresos en plástico PLA
#### Descripción 
#### Objetivo general 
#### Temario

## 15. Detección de elementos ocultos en muestras de rocas usando magnetometría
#### Descripción 
#### Objetivo general 
#### Temario

## 16. Estudio de lubricación en banco de ensayos de contacto de engranajes (*)
#### Descripción 
#### Objetivo general 
#### Temario

## 17. Emisiones acústicas generadas por distintos materiales bajo carga estática
#### Descripción 
#### Objetivo general 
#### Temario


## 18. Influencia de la lubricación en las emisiones acústicas generadas por contacto entre dientes de engranaje
#### Descripción
El objetivo es determinar experimentalmente cómo cambian las emisiones acústicas generadas por el contacto seco entre engranajes al incluir la lubricación. Usando un banco de ensayos ya construido, se plantea realizar mediciones bajo diferentes condiciones de lubricación y carga. Los resultados deberán compararse con la teoría y con otras investigaciones de la literatura. Incentivo económico disponible.
#### Objetivo general 
#### Temario
- Revisión bibliográfica
- Preparación de componentes para experimentos
- Análisis estadístico de resultados
- Análisis de forma de onda y espectros

## 18. Influencia de fallas en las emisiones acústicas generadas por contacto entre dientes de engranaje
#### Descripción
El objetivo es determinar experimentalmente cómo cambian las emisiones acústicas generadas por el contacto seco entre engranajes ante la presencia de una falla. Usando un banco de ensayos ya construido, se plantea realizar mediciones bajo diferentes cargas y tamaños de falla. Los resultados deberán compararse con la teoría y con otras investigaciones de la literatura. Incentivo económico disponible.
#### Objetivo general 
#### Temario
- Revisión bibliográfica
- Preparación de componentes para experimentos
- Análisis estadístico de resultados
- Análisis de forma de onda y espectros

## 17. Estudio experimental de las emisiones acústicas generadas por fricción deslizante
#### Descripción 
El objetivo es validar experimentalmente un modelo teórico de las emisiones acústicas generadas por fricción deslizante seca. El trabajo considera la fabricación de un banco de ensayos sencillo para realizar experimentos. Los resultados experimentales se compararán con la predicción de un modelo analítico predefinido de la literatura. Incentivo económico disponible.
#### Objetivo general 
#### Temario
- Revisión bibliográfica
- Diseño y fabricación de banco de ensayo sencillo
- Realización de experimentos
- Comparación de resultados con modelo de la literatura

## 17. Estudio experimental de las emisiones acústicas generadas por fricción rodante
#### Descripción 
El objetivo es validar experimentalmente un modelo teórico de las emisiones acústicas generadas por fricción rodante seca. El trabajo considera la fabricación de un banco de ensayos sencillo para realizar experimentos. Los resultados experimentales se compararán con la predicción de un modelo analítico predefinido de la literatura. Incentivo económico disponible.
#### Objetivo general 
#### Temario
- Revisión bibliográfica
- Diseño y fabricación de banco de ensayo sencillo

-->
- Realización de experimentos
- Comparación de resultados con modelo de la literatura

(*): Temas a desarrollar en el marco de proyecto FONDECYT
