---
title: "Qwen4-35B-A3B e Inkling 2 Mini: dos caminos opuestos más allá de 3B parámetros activos"
description: "Alibaba y Thinking Machines publicaron cada uno una mezcla de expertos bajo Apache 2.0 que corre unos 3 mil millones de parámetros por token. Qwen4 agrega 20 mil millones de parámetros que solo consulta. Inkling corre sus capas intermedias tres veces. Qué compra cada intercambio, cuánto cuesta en una sola tarjeta y dónde falla cada modelo."
date: 2026-12-04T12:00:00
tags: ["IA", "Open Source", "Hardware"]
---

Alibaba publicó hoy [Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) bajo Apache 2.0, dos semanas después de que Thinking Machines Lab publicara [Inkling 2 Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini) bajo la misma licencia. Los dos son mezclas de expertos que corren unos 3 mil millones de parámetros por token, los dos leen imágenes, los dos aceptan un millón de tokens de contexto y los dos caben en una sola tarjeta de 24 a 32 GB con una versión de 4 bits. Le sacan más a esos 3 mil millones de parámetros activos con intercambios opuestos. Qwen4 agrega 20 mil millones de parámetros que casi no cuestan aritmética. Inkling agrega aritmética que no cuesta parámetros, porque corre doce de sus capas tres veces.

En el Intelligence Index v5 de Artificial Analysis, Qwen4 obtiene 25. Inkling 2 Mini obtiene 20, empatado con el [Qwen3.8-27B](/es/blog/qwen38-27b-local) denso del que escribimos en agosto. La versión 5 usa un conjunto de evaluaciones distinto del que citamos entonces, y Qwen3.8-27B, que sacaba 52 en la versión anterior, saca 20 en esta, así que ninguno de estos números se compara con aquel artículo.

## Qwen4 agrega 20 mil millones de parámetros que solo consulta

En la segunda capa, cada token consulta 16 filas de una tabla de 10 millones de entradas: ocho filas indexadas por los últimos dos tokens y ocho por los últimos tres. La capa combina los 16 embeddings, regula con una compuerta cuánto del resultado entra al flujo residual y lo pasa adelante. La ficha de Alibaba cuenta el modelo como "35B con 3B activados, más 20B de embedding de n-gramas y 2B de MTP", lo que pone el checkpoint en unos 57 mil millones de parámetros y 114 GB en BF16.

Una consulta es un índice a memoria, sin una multiplicación de matrices detrás, así que esos 20 mil millones de parámetros casi no agregan cómputo por token. Tampoco necesitan estar en memoria rápida. Con la carga diferida que llama.cpp usa por defecto, la tabla se queda en disco y el runtime lee las 16 filas que necesita para cada token. La primera conversión de ggml-org documentó el efecto: un archivo Q4_K_M de 36.0 GB con 21.9 GB residentes en RAM, porque la tabla de 14.1 GB se quedó en disco. La guía de Unsloth indica entre 21 y 25 GB de RAM y VRAM combinadas para sus versiones de 4 bits y recomienda UD-IQ4_XS en dispositivos de 24 GB. La ficha de Alibaba dice que los embeddings de n-gramas mejoran la calidad "sin cómputo extra ni sobrecarga de memoria del acelerador", y en una máquina local la segunda mitad de esa frase pesa más que la primera.

El resto de la red está hecho para que el contexto largo salga barato. Sus 40 capas vienen en diez grupos de cuatro: tres capas Gated DeltaNet, que llevan un estado de tamaño fijo a lo largo de la secuencia, y una capa de Qwen Sparse Attention. El indexador de la capa dispersa promedia las claves en grupos de cuatro y selecciona como máximo 512 grupos, o 2048 tokens, para que cada consulta les preste atención. Solo esas diez capas dispersas guardan una caché que crece con el contexto, y cada una almacena 2 cabezas de clave y valor de 256 dimensiones. A partir de la configuración publicada, eso da unos 20 KiB por token en 16 bits, frente a unos 64 KB de Qwen3.8-27B. Las treinta capas DeltaNet mantienen unos 60 MB de estado a cualquier longitud.

Dos piezas más pequeñas importan en la práctica. Cada token lleva cuatro flujos residuales en lugar de uno, mezclados por compuertas aprendidas antes de cada bloque de atención y de expertos. Y una cabeza de predicción multitoken de una sola capa viene como archivo opcional para decodificación especulativa. Hugging Face midió con ella una ganancia de 22 por ciento en decodificación sobre un Apple M5, y Unsloth midió de 175 a 224 tokens por segundo en una RTX 5090 con profundidad de borrador uno.

## Inkling 2 Mini corre doce de sus capas tres veces

Inkling 2 Mini almacena 24 capas en cuatro bloques de seis. El primer y el último bloque corren una vez. Las doce capas del medio corren tres veces con los mismos pesos, así que cada token atraviesa 48 aplicaciones de capa construidas con 24 capas de parámetros. El modelo tiene 26.4 mil millones de parámetros y activa 3.4 mil millones por token, y Thinking Machines agrega que cada pasada extra equivale a cerca de 1.0 mil millones de parámetros activos efectivos, para un total de 5.4 mil millones.

Las pasadas dos y tres arrancan ambas desde la salida del primer bloque, más un mensaje de la pasada anterior que compuertas de rango 64 mezclan en las entradas de consulta, clave, valor y expertos de cada capa. La compuerta empieza totalmente cerrada, así que al principio del entrenamiento el modelo con bucle se comporta como un modelo común de 24 capas, y aprende a dejar pasar el mensaje. Thinking Machines probó dónde conviene poner el bucle. Repetir las doce capas del medio le ganó a repetir las doce últimas en 27 de 28 evaluaciones, con una ganancia equivalente en cómputo de 1.51 a 1.91 veces frente a 1.24 a 1.36. Según la propia escalera de escalamiento del laboratorio, un modelo sin bucle necesita más de 1.5 veces el cómputo de entrenamiento para llegar a la misma pérdida de validación.

Las pasadas extra ayudan al razonamiento y dejan quietos los hechos memorizados. En preguntas de GPQA Diamond que una variante de investigación respondió bien con cualquier número de pasadas, gastó 3703 tokens de razonamiento con una pasada, 1731 con tres y 1661 con cinco. Las ganancias se concentran en contexto largo, matemática y razonamiento abstracto, y tareas agénticas largas. Los benchmarks de hechos sin consulta externa casi no se mueven con el número de pasadas, y el anuncio lo dice sin rodeos: el bucle no permite que los pesos almacenen más hechos. La tasa de no alucinación de Inkling en AA-Omniscience es 63.4 por ciento frente a 71.4 por ciento de Qwen3.8-27B.

El modelo además se distribuye en la precisión con la que se entrenó. Sus capas de expertos corrieron en NVFP4 desde el pre-entrenamiento hasta el aprendizaje por refuerzo, con los expertos de las últimas cuatro capas en MXFP8, y el checkpoint publicado conserva ese formato en unos 20 GB. El GGUF NVFP4 de ggml-org preserva los expertos originales y mide una divergencia KL de 0.0029 frente a BF16, con el mismo token más probable el 97.6 por ciento de las veces. Su primer Q4_K_M de Qwen4, un modelo entrenado en BF16 y cuantizado después, mide 0.1252 y 87.9 por ciento. Las dos mediciones se hicieron sobre textos distintos, así que la brecha indica una dirección y no una cifra exacta, pero un modelo entrenado en 4 bits ya no tiene nada que perder cuando lo corres en 4 bits.

Los 26.4 mil millones de parámetros son a su vez el resultado de una cirugía. El entrenamiento empezó con 384 expertos por capa. A mitad de camino, Thinking Machines conservó los 128 más usados y podó el resto, y después recuperó el modelo con un billón de tokens destilados de un modelo Inkling interno más grande. Siguieron el ajuste supervisado, 2.2 billones de tokens de aprendizaje por refuerzo en 2000 pasos y una pasada de destilación on-policy para alineación.

## Los dos diseños lado a lado

| | Qwen4-35B-A3B | Inkling 2 Mini |
| --- | --- | --- |
| Publicado | 4 de diciembre de 2026 | 20 de noviembre de 2026 |
| Parámetros almacenados | 35B + tabla de n-gramas de 20B + 2B de MTP | 26.4B |
| Activos por token | 3B | 3.4B, o 5.4B contando las pasadas del bucle |
| Capas almacenadas / aplicadas | 40 / 40 | 24 / 48 |
| Expertos | 256, 8 enrutados + 1 compartido | 128, 8 enrutados |
| Atención | 30 Gated DeltaNet + 10 dispersas | 20 de ventana deslizante (1024) + 4 globales |
| Caché KV por token, 16 bits | ~20 KiB | ~32 KiB |
| Precisión publicada | BF16, variante FP8 | NVFP4 + MXFP8, como se entrenó |
| Intelligence Index v5 | 25 | 20 |
| Licencia | Apache 2.0 | Apache 2.0, más una política de uso aparte |

Una fila va contra la intuición. El modelo más chico guarda la caché más grande, porque cada pasada del bucle guarda sus propias claves y valores. Inkling tiene cuatro capas de atención global, dos de ellas dentro del bucle, así que llenan ocho espacios de caché de 4 KiB por token cada uno. Sus 40 espacios de ventana deslizante suman unos 160 MB fijos. El bucle ahorra parámetros y gasta caché.

## Qué dicen los benchmarks, y quién los corrió

El gráfico de Alibaba compara Qwen4 con Qwen3.8-Flash-Next, Qwen3.8-27B e Inkling 2 Mini en doce benchmarks que eligió. Donde aparece Inkling, Alibaba usó los números que publicó Thinking Machines, así que las tablas de los dos laboratorios coinciden entre sí.

| Benchmark | Qwen4-35B-A3B | Qwen3.8-Flash-Next | Qwen3.8-27B | Inkling 2 Mini |
| --- | --- | --- | --- | --- |
| DeepSWE v1.1 | 61.8 | 58.7 | 42.2 | 48.2 |
| Terminal Bench 4.1 | 21.2 | 24.2 | 5.6 | 5.6 |
| FrontierCode-AA 2.0 | 16.1 | 27.1 | 14.9 | 15.1 |
| NL2Repo | 51.7 | 48.1 | 42.3 | 41.8 |
| AutomationBench-AA | 57.9 | 55.9 | 48.2 | 41.8 |
| APEX Agents v1.1 | 59.0 | 61.0 | 47.5 | 50.9 |
| GPQA | 86.9 | 91.7 | 89.2 | 86.9 |

Qwen4 supera a Inkling en todas las filas de programación agéntica y empata en GPQA. Terminal Bench 4.1 muestra la brecha más amplia, 21.2 contra 5.6, y ese lo corrió Artificial Analysis. Qwen3.8-Flash-Next es la comparación que Alibaba quiere que notes: almacena 125 mil millones de parámetros más una tabla de n-gramas de 51 mil millones y activa 6 mil millones, y Qwen4 le gana en seis de los doce benchmarks del gráfico completo de Alibaba. En el índice independiente sigue por detrás de Flash-Next, 25 a 28.

La tabla propia de Thinking Machines compara Inkling con Qwen3.8-27B, Gemma 4 31B, Muse Glimmer y Nemotron 3.5 Super VL, e Inkling lidera la mayor parte: 79.2 en SWE-bench Verified contra 77.8, 79.0 en BrowseComp contra 61.6 y 69.7 en GraphWalks BFS a 256K contra 50.4. Qwen3.8-27B recupera Terminal Bench 2.1 y la mayoría de las evaluaciones de trabajo de oficina: AutomationBench, AA-Briefcase, GDPVal y EnterpriseOps. Todos los números de ambas tablas vienen de los laboratorios, salvo el Intelligence Index y los benchmarks de Artificial Analysis que los laboratorios citan.

El índice tiene una cifra más que vale conocer. Qwen4 usó 175 millones de tokens de salida para completarlo, frente a una mediana de 95.9 millones para los modelos abiertos de su tamaño, y Artificial Analysis lo califica de muy verboso. A precios de API eso igual sale a 0.55 dólares por tarea, y The Decoder ubica a Qwen3.8-27B en 3.53 dólares con la misma medida. En tu propio hardware la verbosidad cuesta tiempo, y la ficha de Alibaba advierte que bajar el esfuerzo de razonamiento no siempre termina antes las tareas agénticas, porque los turnos superficiales fallan y se reintentan.

## Cuánto cuesta cada uno en una sola tarjeta

Las cifras de caché de abajo son nuestra aritmética a partir de las configuraciones publicadas, en 16 bits, y coinciden con lo que midieron otros. VRAMCalculator midió 1.19 GiB de caché de Inkling a 32K y 4.28 GiB a 128K.

| Contexto | Caché de Qwen4 | Caché de Inkling |
| --- | --- | --- |
| 32K | ~0.7 GiB | ~1.2 GiB |
| 128K | ~2.6 GiB | ~4.2 GiB |
| 262K | ~5.1 GiB | ~8.2 GiB |
| 1M | ~20 GiB | ~32 GiB |

Suma los pesos y el panorama cambia respecto de lo que sugieren los conteos de parámetros. El GGUF de 4 bits de Inkling pesa 17.6 GB y todo queda residente, así que 128K de contexto llegan a un pico cercano a 22 GiB, lo que VRAMCalculator midió en una NVIDIA L4 de 22.5 GiB. Thinking Machines igual recomienda 32 GB de memoria. Qwen4 necesita unos 21 GB residentes en 4 bits con la tabla de n-gramas en disco, así que una tarjeta de 24 GB lo sostiene con un contexto modesto, y una de 32 GB lo sostiene con 128K y con espacio de sobra. Qwen3.8-27B necesitaba 16 GB de caché para su ventana de 262K. Qwen4 guarda cuatro veces ese contexto en 20 GiB.

La velocidad de decodificación sigue a los bytes leídos por token. Qwen4 lee unos 3 mil millones de parámetros por token. Inkling lee 3.4 mil millones y vuelve a leer las capas del bucle en cada pasada, lo que Thinking Machines cuenta como 5.4 mil millones. Los números de la comunidad muestran el resultado. En una RTX 5090 con llama.cpp y una versión de 4 bits, Unsloth midió Qwen4 a 175 tokens por segundo sin decodificación especulativa, y un usuario midió Inkling a 109 con 8K de contexto, o a 165 en vLLM con los pesos NVFP4 nativos. En una M5 Max, Unsloth midió Qwen4 a 91 tokens por segundo en llama.cpp, y la línea base de Atomic Chat para Inkling en llama.cpp fue de unos 40. Vienen de personas y versiones distintas, así que conviene leerlos como una proporción. En llama.cpp, Inkling decodifica a entre la mitad y dos tercios de la velocidad de Qwen4 en hardware de la misma clase, y el bucle explica por qué.

## Dónde falla cada uno

La ficha de Inkling enumera sus propios modos de falla, y la comunidad ya midió varios. La ficha dice que "a veces se quedaba atascado en bucles largos de razonamiento", que el esfuerzo de razonamiento mínimo no desactiva el razonamiento por completo y que en uso agéntico "puede tomar acciones destructivas, como borrar o sobrescribir archivos, sin confirmación". Un usuario [registró 1673 turnos de revisión de código](https://huggingface.co/thinkingmachines/Inkling-2-Mini/discussions/82) en vLLM con un presupuesto de 32 768 tokens. La mediana de razonamiento fue de unos 2500 tokens frente a unos 400 de Qwen3.8-27B en el mismo arnés, y 3.9 por ciento de los turnos gastó todo el presupuesto sin producir respuesta. Los borradores extra dentro del razonamiento no ayudaron: un borrador corrigió una verificación de diseño fallida el 56 por ciento de las veces, y dos o más la corrigieron el 38 por ciento.

Las llamadas a herramientas dependen del motor y de la plantilla de chat. En [una prueba de 50 prompts](https://huggingface.co/thinkingmachines/Inkling-2-Mini/discussions/64), la imagen estándar de vLLM produjo 35 llamadas válidas a temperatura 0 y 47 al forzarlas con `tool_choice=required`, mientras que el motor Basalt produjo 50. El soporte inicial en llama.cpp tuvo dos errores serios, los dos ya corregidos. Los primeros GGUF de Unsloth producían texto sin sentido en la rama principal de llama.cpp porque el cargador copiaba las capas del bucle antes de adjuntarles sus escalas NVFP4, así que las pasadas dos y tres corrían sin ellas. Y las versiones anteriores a b12801 reservaban una tabla de sesgo de posición relativa de unos 12 GiB a 128K, lo que impedía cargar la mayoría de las configuraciones de contexto largo en tarjetas de 24 GB.

Qwen4 tiene un día de vida y su lista es más corta sobre todo por eso. El tokenizador de referencia necesita `trust_remote_code=True` y `tiktoken`. Alibaba incluye una plantilla Jinja por compatibilidad y advierte que produce el mismo texto con IDs de token distintos, porque la implementación de referencia separa los tokens de control del texto común a nivel de ID. Un usuario que escribe `<think>` recibe texto literal con el tokenizador de referencia, mientras que un runtime que tokeniza la salida de la plantilla Jinja puede convertir esos mismos caracteres en el token de control. Una discusión en la página del modelo ya reporta palabras en inglés y chino mezcladas en respuestas en japonés y chino, en distintas GPU, motores y precisiones. Unsloth advierte que sus cuantizaciones más chicas a veces entran en bucle y publica parámetros de muestreo más estrictos para ellas. No encontramos velocidades de decodificación locales publicadas más allá de unos pocos miles de tokens de contexto, que es justo donde la atención dispersa y la tabla en disco se van a poner a prueba.

Inkling además trae una política de uso aceptable aparte, que aplica a cualquiera que descargue los pesos y que Thinking Machines puede actualizar en cualquier momento. La licencia Apache 2.0 es real, y la política igual debe entrar en la revisión de cumplimiento de cualquier cliente.

## Cuál correríamos nosotros

Para programación agéntica en una sola tarjeta, el trabajo que más hacemos, Qwen4 es la mejor opción con todos los números disponibles hoy: más alto en el índice independiente, adelante en los benchmarks de programación que publicaron ambos laboratorios, más rápido al decodificar y más liviano en caché con contexto largo. Lo vamos a probar con nuestras propias tareas antes de confiar en él, porque un modelo de un día todavía no se cruzó con los errores que Inkling pasó dos semanas corrigiendo. Inkling es la ingeniería más interesante. Los transformers con bucle llevan años como idea de investigación, y este es uno capaz que puedes descargar. Sus pesos llegan en el formato con el que se entrenaron, y una variante de investigación expone el número de pasadas como un parámetro para quien quiera estudiarlo.

Los dos modelos dicen lo mismo sobre el número de la etiqueta. "3B activos" ahora describe a un modelo que almacena 57 mil millones de parámetros y a otro que calcula como si tuviera 5.4 mil millones. Si un modelo cabe en tu máquina y qué tan rápido corre depende de otros tres números: cuánto debe quedar residente, cuántos bytes lee por token y cuánta caché guarda por token de contexto. Las fichas de modelo rara vez imprimen los tres, y vale la pena calcularlos antes de comprar hardware para un modelo.
