# Actividad Práctica – Prompt Testing para un Chatbot Educativo
Inteligencia Artificial I
Integrantes
Santiago Morantes Salcedo
Juan Jose Acevedo

Docente: Kevin Jimenez

# Objetivo

El objetivo de esta actividad fue diseñar, implementar y evaluar un chatbot educativo utilizando el modelo Google Gemini 2.5 Flash, aplicando conceptos de Prompt Engineering, Prompt Testing, Quality Assurance (QA) y automatización de pruebas mediante la herramienta Promptfoo.

Se buscó validar la calidad, claridad y consistencia de las respuestas generadas por la inteligencia artificial utilizando distintos prompts y assertions automáticas.

Herramientas utilizadas

Durante el desarrollo del proyecto se utilizaron las siguientes herramientas:

Node.js
npm
Promptfoo
Google AI Studio
API de Gemini 2.5 Flash
Visual Studio Code
YAML
PowerShell / CMD
Configuración del entorno

Para iniciar el proyecto se instaló Node.js y npm, necesarios para ejecutar Promptfoo.

Posteriormente se instaló Promptfoo y se configuró una API Key gratuita obtenida desde Google AI Studio para permitir la comunicación con el modelo Gemini.

Durante esta etapa se presentaron algunos inconvenientes técnicos relacionados con la ejecución de scripts en PowerShell y con la configuración de la variable de entorno GOOGLE_API_KEY. Ambos problemas fueron solucionados utilizando promptfoo.cmd y un archivo .env, permitiendo ejecutar correctamente las pruebas automatizadas.

# Evidencia 1. Configuración del entorno

![alt text](IMG/image.png)

![alt text](IMG/image-1.png)

# Diseño de los Prompts

Con el fin de comparar el comportamiento del modelo, se diseñaron dos prompts con objetivos diferentes.

### Prompt 1 – Explicación educativa
Actúa como un profesor de secundaria.

Explica el siguiente tema utilizando un lenguaje sencillo.

Máximo 80 palabras.

Tema:
{{tema}}
Objetivo

Evaluar la capacidad del modelo para explicar conceptos de forma clara, sencilla y apropiada para estudiantes.

### Prompt 2 – Resumen
Resume el siguiente tema en exactamente dos puntos.

Tema:
{{tema}}
Objetivo

Evaluar la capacidad del modelo para sintetizar información manteniendo claridad y precisión.

Archivo promptfooconfig.yaml

El archivo YAML fue diseñado para automatizar las pruebas del chatbot.

Incluye:

Provider: Google Gemini 2.5 Flash
Dos prompts diferentes
Tres casos de prueba
Assertions automáticas

Los temas utilizados fueron:

Fotosíntesis
Revolución Francesa
Gravedad

Inicialmente se plantearon cinco casos de prueba; sin embargo, debido a las limitaciones de la API gratuita de Gemini y a los tiempos de respuesta observados durante las pruebas, se redujo el conjunto a tres casos para garantizar una ejecución completa y estable.

## Evidencia 2. Archivo YAML

![alt text](IMG/image-2.png)

![alt text](IMG/image-3.png)

Assertions utilizadas

Para validar las respuestas generadas por Gemini se utilizaron dos tipos de assertions.

icontains

Verifica que la respuesta contenga palabras clave relacionadas con el tema evaluado.

Ejemplos:

luz
Francia
fuerza
javascript

Permite evaluar condiciones lógicas sobre la respuesta generada.

En este proyecto se utilizó para controlar la longitud de las respuestas y evitar textos excesivamente largos.

Ejecución de las pruebas

Promptfoo ejecutó automáticamente los dos prompts sobre tres temas académicos diferentes.

En total se evaluaron seis casos de prueba (2 prompts × 3 temas).

Durante la evaluación se comprobó que las respuestas eran coherentes, educativas y consistentes para la mayoría de los casos.

### Evidencia 3. Resultados de Promptfoo

![alt text](IMG/image-5.png)


### Evidencia 4. Resumen de ejecución

![alt text](IMG/image-4.png)

Resultados obtenidos

Durante la ejecución de las pruebas se obtuvieron los siguientes resultados:

Pruebas ejecutadas: 6
PASS: 5
FAIL: 1
Errores de ejecución: 0

El único FAIL ocurrió durante la prueba correspondiente al tema Fotosíntesis.

La assertion esperaba encontrar la palabra "luz", mientras que Gemini respondió utilizando la expresión "energía luminosa".

Aunque la respuesta era correcta desde el punto de vista académico, la assertion basada en palabras clave no reconoció el sinónimo empleado por el modelo.

# Análisis

Los resultados muestran que Gemini produce respuestas consistentes y adecuadas para un chatbot educativo.

Asimismo, se observó que las assertions de tipo icontains son rápidas y fáciles de implementar, pero pueden generar falsos negativos cuando el modelo utiliza sinónimos o expresiones equivalentes.

Por otro lado, el uso de dos prompts permitió comparar diferentes estilos de respuesta.

El primer prompt generó explicaciones más completas y con mayor contexto.

El segundo prompt produjo respuestas más breves y estructuradas, facilitando la lectura y comparación entre resultados.

Experimentación realizada

Como parte de la actividad se realizó una comparación entre dos estrategias de Prompt Engineering.

La primera estrategia utilizó un prompt orientado a la explicación de conceptos desde el rol de un profesor.

La segunda estrategia solicitó resúmenes organizados en dos puntos.

Además, inicialmente se diseñaron cinco casos de prueba. Debido a las limitaciones observadas en la API gratuita de Gemini, se optimizó la evaluación reduciendo el número de pruebas a tres casos, manteniendo la validez del análisis y permitiendo completar la ejecución sin afectar los objetivos de la actividad.

Dificultades encontradas

Durante el desarrollo se presentaron varios inconvenientes técnicos:

Instalación inicial de Promptfoo.
Restricciones de ejecución de scripts en PowerShell.
Configuración de la variable de entorno GOOGLE_API_KEY.
Tiempos elevados de respuesta utilizando la API gratuita de Gemini.
Ajuste del número de casos de prueba para obtener una ejecución estable.

Todos estos problemas fueron solucionados mediante pruebas, ajustes en la configuración del entorno y optimización del archivo YAML.

# Aprendizajes

Esta actividad permitió comprender la importancia del Prompt Testing como parte del aseguramiento de calidad en sistemas basados en Inteligencia Artificial.

También permitió aprender el funcionamiento de Promptfoo para automatizar evaluaciones y validar respuestas utilizando diferentes tipos de assertions.

Finalmente, se comprobó que pequeños cambios en la redacción de un prompt pueden modificar significativamente la estructura, claridad y calidad de las respuestas generadas por un modelo de lenguaje.

# Conclusiones

El uso de Promptfoo facilita la automatización del proceso de evaluación de modelos de lenguaje, permitiendo medir la calidad de las respuestas de forma objetiva y repetible.

La comparación entre distintos prompts permitió identificar diferencias en la forma en que Gemini organiza la información, demostrando la importancia del Prompt Engineering dentro del desarrollo de chatbots educativos.

Finalmente, la actividad evidenció que las assertions automáticas son una herramienta útil para detectar errores y validar el comportamiento esperado del modelo, aunque también es importante considerar evaluaciones semánticas cuando se trabaja con respuestas generadas por inteligencia artificial.