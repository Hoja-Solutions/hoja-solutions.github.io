---
title: "Muse Glimmer 1.5: el 30B denso que reemplazó a Qwen4 en nuestra tarjeta"
description: "Meta mantuvo la red de Glimmer 1.0, la volvió a entrenar, y su puntaje en Artificial Analysis pasó de 6 a 31, el más alto de cualquier modelo abierto por debajo de 40B. Una versión de 4 bits entrenada para ese formato y un drafter que propone 15 tokens a la vez hacen que un modelo denso sea rápido en una sola GPU. Qué medimos, y dónde todavía falla."
date: 2026-12-24T12:00:00
tags: ["IA", "Open Source", "Hardware"]
---

Meta publicó [Muse Glimmer 1.5](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B) el 18 de diciembre bajo Apache 2.0. Es un modelo denso de 30B con la misma red de 52 capas que Glimmer 1.0, que Meta lanzó en agosto, y en el Intelligence Index de Artificial Analysis pasó de 6 a 31. Ningún modelo abierto por debajo de 40 mil millones de parámetros obtiene más. Hace tres semanas escribimos que [Qwen4-35B-A3B](/es/blog/qwen4-35b-inkling-2-mini) era la mejor opción para programación agéntica en una sola tarjeta. Desde entonces, Glimmer 1.5 lo reemplazó en nuestra estación de trabajo.

## La misma red que 1.0, con pesos nuevos

La documentación para desarrolladores de Meta dice que 1.5 "mantiene la arquitectura del decodificador de texto de Muse Glimmer 1.0, con pesos nuevos, un codificador de visión nuevo y una plantilla de chat nueva", y que se destiló de Muse Wonder, el modelo agéntico que Meta ofrece por API, mientras que 1.0 se destiló de Muse Spark.

| | |
| --- | --- |
| Parámetros | 29.6B, incluido un codificador de visión de 1.8B |
| Capas | 52, en un patrón que repite tres locales y una global |
| Atención local | ventana deslizante de 2048 tokens, con RoPE |
| Atención global | 13 capas, sin codificación de posición |
| Cabezas de atención | 32 de consulta, 2 de clave y valor, dimensión 128 |
| Red feed-forward | SwiGLU densa, ancho 19 968 |
| Contexto | 1 048 576 tokens (1.0 usaba 128K por defecto) |
| Entrada | texto, imágenes, video |
| Corte de conocimiento | 28 de febrero de 2026 |

El número de versión se queda corto frente al cambio. En las corridas de la propia Meta, DeepSWE pasó de 4.4 a 74.1 y Terminal-Bench 4.1 de 0.5 a 34.9. Vimos el mismo patrón en agosto, cuando [Qwen3.8-27B](/es/blog/qwen38-27b-local) ganó catorce puntos del índice sobre una red sin cambios. El salto de Glimmer es de 25 puntos en una versión más nueva del índice, y el decodificador de texto del que partió no cambió en nada.

## Un modelo denso con una caché más chica que la de los modelos dispersos

Un 30B denso lee todos sus pesos en cada token, y eso antes lo convertía en la opción lenta frente a una mezcla de expertos con 3 mil millones de parámetros activos. Glimmer 1.5 lo compensa en memoria. Solo las 13 capas globales guardan claves y valores de todo el contexto, y cada una almacena dos cabezas de 128 dimensiones. Eso da 13 KiB por token en 16 bits, frente a unos 20 KiB de Qwen4 y 32 KiB de Inkling 2 Mini. Un millón de tokens de contexto cuesta 13 GiB en 16 bits. El formato de caché de 4 bits que Meta usa en las capas globales lo baja a unos 3.7 KB por token, o 3.6 GiB para la ventana completa, y las 39 capas de ventana deslizante suman entre 40 y 80 MB fijos por conversación. Meta dice que una GPU de 24 GB sostiene 512K tokens, o el millón completo si el codificador de visión pasa a la CPU.

Los motores todavía no alcanzan esa aritmética. En nuestra RTX 5090, vLLM deja 8.84 GiB para la caché y le caben 220 007 tokens, muy por debajo de lo que permitirían 3.7 KB por token, y su planificador advierte que agregó ocho capas de relleno que "pueden desperdiciar como máximo 160.00% de la memoria de caché KV". Servimos una ventana de 131 072 tokens, que alcanza de sobra para nuestros agentes. Dentro de ella, el modelo encontró tres de tres claves escondidas en 120 000 tokens. El prefill muestra el costo de ser denso: un prompt de 120 000 tokens sin caché tarda 19 segundos, mientras que Qwen4 hacía el prefill de 117 000 tokens en 7.5 segundos en la misma tarjeta.

## Entrenado para 4 bits, con borradores de 15 tokens

Meta entrenó las dos versiones de 4 bits con destilación consciente de la cuantización a partir del modelo BF16: la red cuantizada aprende a reproducir las salidas de su maestro de precisión completa mientras corre en el formato de destino. La versión NVFP4 es para GPU Blackwell y la INT4 para todo lo demás, y Meta reporta pérdidas promedio de exactitud de 1.3 y 2.0 por ciento en 16 benchmarks. Los pesos NVFP4 ocupan 17.4 GB. Meta advierte que volver a cuantizar desde pesos descuantizados con un tamaño de grupo menor saca a los pesos de la grilla con la que se entrenaron y cuesta cerca de 3 por ciento de perplejidad. Unsloth lo discute: según sus propias mediciones, su GGUF de 4 bits recuantizado sigue a los pesos entrenados más de cerca que el GGUF de Meta. Todavía nadie concilió las dos afirmaciones.

Leer unos 15 GB de pesos por token pone un techo de unos 120 tokens por segundo con los 1.8 TB/s de ancho de banda de memoria de la 5090. Meta incluye un drafter para pasar ese techo: DFlash-2, un modelo de 2.8B y cinco capas que propone un bloque de 15 tokens en una sola pasada, que el modelo completo luego verifica en una sola pasada propia. Verificar 16 posiciones cuesta casi el mismo tráfico de memoria que generar una, así que cada token aceptado del borrador sale casi gratis. Meta reporta 258.6 tokens por segundo con contexto corto y 162.1 a 128K en una RTX 5090 con la versión NVFP4.

En nuestra tarjeta, el drafter promedió 4.1 tokens por paso de verificación en las 228 solicitudes de las corridas de agentes que describimos más abajo. En cada paso propuso 15 tokens, el modelo completo conservó 3.1 en promedio y agregó uno propio. Solo uno de cada cinco tokens del borrador sobrevive, y aun así conviene, porque una propuesta rechazada casi no cuesta nada. vLLM contó 151 758 tokens generados en 671 segundos de decodificación, unos 226 tokens por segundo por solicitud, con contextos de entre 10 000 y 25 000 tokens. Nuestra configuración de Qwen4, con su cabeza de predicción de tres tokens, decodificaba a unos 176 en la misma tarjeta.

El drafter ayuda solo cuando el modelo está limitado por la memoria y cabe completo en la GPU. En una MacBook Pro M5 de 32 GB, un usuario midió 8.2 tokens por segundo sin borradores y entre 26 y 27 con seis tokens de borrador en código, pero solo 14 en prosa, donde el drafter adivina peor. En una RTX 4080 Super de 16 GB, cargar el drafter obligó a sacar capas de la GPU, y la decodificación bajó de 40.8 a 19.2 tokens por segundo.

## Qué dicen los benchmarks, y quién los corrió

La tabla de Meta compara Glimmer 1.5 con los modelos que cubrimos en nuestros dos artículos anteriores. Todos los modelos corrieron con su esfuerzo de razonamiento máximo, salvo Glimmer 1.0, que corrió un nivel más abajo.

| Benchmark | Glimmer 1.5 | Qwen4-35B-A3B | Inkling 2 Mini | Qwen3.8-27B |
| --- | --- | --- | --- | --- |
| Intelligence Index v5.0.2 | 34 | 25 | 20 | 20 |
| Tokens de salida por tarea del índice | 66.2K | 205.1K | 151.8K | 110.0K |
| DeepSWE v1.1 | 74.1 | 63.0 | 48.2 | 49.1 |
| Terminal-Bench 4.1 | 34.9 | 21.2 | 5.6 | 5.6 |
| FrontierCode-AA 2.0 | 26.2 | 16.1 | 15.1 | 14.9 |
| AutomationBench-AA | 65.0 | 57.9 | 41.8 | 48.2 |
| OSWorld v2.1 | 32.1 | 17.2 | 10.0 | 22.4 |
| ScreenSpot Pro | 72.6 | 70.0 | 76.5 | 60.2 |
| AA-Omniscience v1.1 | -5.9 | 2.0 | -9.0 | -6.0 |

El [documento de metodología](https://research.meta.ai/static/muse-glimmer-1-5-evaluation-methodology) de Meta indica de dónde salió cada fila. El índice, los conteos de tokens de salida, Terminal-Bench, FrontierCode, AutomationBench y AA-Omniscience son números publicados por Artificial Analysis. DeepSWE, OSWorld y ScreenSpot son corridas internas de Meta, y Meta aclara que sus herramientas de agente y sus prompts no se ajustaron para los otros modelos. En DeepSWE sus corridas no perjudicaron a los demás: Meta midió a Qwen4 en 63.0 donde Alibaba reportó 61.8, y a Qwen3.8-27B en 49.1 donde Alibaba reportó 42.2.

Desde entonces Artificial Analysis pasó a la versión 5.1 del índice, que cambia un benchmark de física y actualiza otros dos, y ahí Glimmer 1.5 obtiene 31. Qwen4 obtiene 24 en la misma versión, a la par de Mistral Large 4, un modelo de más de un billón de parámetros, y Ergo de Amazon, con 1.1 billones de parámetros, supera a Glimmer por cuatro puntos. En la versión que cita Meta, Glimmer gastó 66 200 tokens de salida por tarea del índice, dos veces y media los 26 100 de Glimmer 1.0 y cerca de un tercio de los 205 100 de Qwen4.

Dos filas van en contra. Inkling 2 Mini lee pantallas mejor, y Qwen4 tiene el mejor puntaje de conocimiento. Artificial Analysis señala el conocimiento como la principal debilidad de Glimmer: responde bien el 21 por ciento de las preguntas de AA-Omniscience y se abstiene en el 51 por ciento. Su tasa de alucinación bajó de 84 por ciento en Glimmer 1.0 a 34 por ciento, así que ahora el modelo dice que no sabe muchas más veces de las que inventa una respuesta.

## Qué medimos en nuestra tarjeta

Corremos un conjunto chico de tareas de programación con tres arneses de agentes, pi, omp y opencode, contra el servidor local. Dos de las tareas son difíciles. Una le pide al agente implementar la función de próxima ejecución de un planificador cron a partir de una especificación escrita, y la otra corregir los errores de un intérprete de un lenguaje de expresiones pequeño. Después de cada corrida, el script restaura los tests originales y agrega tests ocultos, así que un agente que edita los tests o que solo satisface los casos visibles falla. Los tres modelos corrieron en vLLM sobre la misma RTX 5090, cada uno en su versión de 4 bits y con su propio decodificador especulativo. Los tiempos de abajo van del primer mensaje de la sesión al último, así que no incluyen el arranque del arnés.

| Arnés | Modelo | Cron aprobadas | Mediana cron | Intérprete aprobadas | Mediana intérprete |
| --- | --- | --- | --- | --- | --- |
| pi | Glimmer 1.5 | 6/6 | 39 s | 6/6 | 15 s |
| pi | Inkling 2 Mini | 6/6 | 58 s | 6/6 | 25 s |
| pi | Qwen4-35B-A3B | 5/6 | 63 s | 5/6 | 24 s |
| omp | Glimmer 1.5 | 6/6 | 38 s | 6/6 | 13 s |
| omp | Qwen4-35B-A3B | 6/6 | 118 s | 6/6 | 32 s |
| opencode | Glimmer 1.5 | 6/6 | 41 s | 6/6 | 16 s |
| opencode | Qwen4-35B-A3B | 6/6 | 141 s | 6/6 | 51 s |

Glimmer aprobó las 36 corridas de tareas difíciles, y la más lenta tardó 67 segundos. También aprobó dos veces cada una de las tres tareas fáciles, con medianas de 8 a 11 segundos. Inkling también aprobó todo, pero una corrida de cron tardó 640 segundos, la mayor parte esperando scripts de verificación por fuerza bruta que el propio modelo escribió. Qwen4 falló una vez en cada tarea difícil con pi, y con omp y opencode sus tiempos subieron entre un tercio y más del doble, mientras que los de Glimmer quedaron a pocos segundos entre sí en los tres arneses.

Glimmer no fue más conciso en nuestras tareas. En la tarea de cron con pi produjo unos 8300 tokens de salida por corrida, frente a 7600 de Qwen4. Terminó antes porque usó menos turnos, 8.3 contra 11.7, y decodificó más rápido. Seis corridas por tarea y arnés son una muestra chica, y estos números describen nuestras tareas y nuestros arneses. Coinciden en dirección con los benchmarks públicos, y eso nos basta para cambiar.

## Dónde falla

La plantilla de chat tiene errores que afectan a los agentes. Un usuario encontró que su búsqueda de nombres de herramientas revisaba mensajes posteriores, así que reutilizar un `tool_call_id` reescribía encabezados de herramientas anteriores e invalidaba la caché de prefijos, y que las llamadas sin argumentos fallaban cuando el campo de argumentos era nulo, faltaba o era un objeto vacío. Otro encontró que la plantilla directamente no se puede interpretar en LM Studio ni en la librería `@huggingface/jinja`. Meta no había respondido ninguno de los dos hilos cuando revisamos. La plantilla además solo acepta `low`, `medium`, `high` y `xhigh` como esfuerzo de razonamiento, con `xhigh` por defecto, así que no hay forma de apagar el razonamiento.

Un usuario que probó el modelo en una NVIDIA GX10 reportó bucles de razonamiento al principio y los resolvió con el muestreo que recomienda Meta, una penalización de frecuencia de 0.25 y esfuerzo bajo. El mismo usuario aprobó solo 2 de 6 pruebas sintéticas de seguridad, con cadenas canario reveladas dentro del razonamiento cuatro veces. Meta reporta una tasa de ataques exitosos de 1.3 por ciento en AgentDojo. Un arnés que registra o reenvía el texto del razonamiento debería tratarlo como una salida que puede filtrar información.

El soporte de los motores todavía está llegando. vLLM integró el soporte el 21 de diciembre, y su última versión, v0.35.0, es anterior, así que servir el modelo exige una imagen nightly. llama.cpp integró el soporte de visión el día del lanzamiento, pero el cambio que permite que las capas globales guarden su caché en 4 bits mientras las de ventana deslizante quedan en 16 bits sigue siendo un pull request abierto. El soporte de SGLang está en una rama aparte. El video está soportado, pero un solo video reserva un presupuesto de tokens de seis cifras y varios gigabytes que la tarjeta no tiene, así que lo desactivamos.

Meta también publica una política de uso junto a la licencia Apache 2.0, y su ficha del modelo dice que el uso debe cumplir con ambas. La política prohíbe, entre otras cosas, presentar la salida del modelo como escrita por una persona y el ejercicio sin licencia de profesiones como el derecho o la medicina. Como con Inkling, la licencia es real, y la política debe entrar en la revisión de cumplimiento de cualquier cliente.

Es la tercera vez que cambia el modelo principal de nuestra tarjeta desde que construimos este sitio con [Qwen3.6-27B](/es/blog/open-source-llm-website) en julio. Este cambio además contradice en parte nuestro artículo anterior, donde escribimos que la velocidad de decodificación sigue a los bytes leídos por token y elegimos el modelo disperso en parte por eso. Un modelo denso con una caché de 13 capas, pesos entrenados para 4 bits y un drafter que adivina bien ahora termina nuestras tareas antes que los modelos dispersos. En hardware local, el número de parámetros activos importa menos que cuánta memoria cuesta el contexto y cuántos tokens adivina bien el drafter.
