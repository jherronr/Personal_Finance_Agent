# MVP de Agente Analista de Datos para Finanzas Personales

Este repositorio contiene los entregables del proyecto final para el curso de la Maestría en .

El proyecto consiste en un MVP (Producto Mínimo Viable) de un agente de IA conversacional que ayuda a los usuarios a registrar y categorizar sus transacciones financieras a través de una interfaz de mensajería (Telegram), utilizando N8N como orquestador de flujos y Gemini como el cerebro de procesamiento de lenguaje natural.

---

## 📝 Planteamiento del Problema

La gestión de las finanzas personales es un desafío universal. A pesar de la digitalización de la banca, los usuarios enfrentan una barrera significativa para entender su propia salud financiera debido a varios problemas clave:

* **Datos Crípticos y Desestructurados:** Los extractos bancarios y las descripciones de las transacciones suelen ser ininteligibles (ej. `PAGO PSE - SPOTIFY AB N48E`), lo que hace imposible saber a simple vista en qué se está gastando el dinero.
* **Fricción en el Registro Manual:** Las aplicaciones tradicionales de finanzas personales requieren que el usuario ingrese manualmente cada gasto, un proceso tedioso, propenso a errores y que a menudo se abandona.
* **Falta de Claridad y Conciencia Financiera:** La incapacidad para visualizar y categorizar fácilmente los gastos conduce a una falta de conciencia sobre patrones de consumo, gastos hormiga, suscripciones "vampiro" olvidadas y oportunidades de ahorro perdidas.

Este proyecto resuelve el problema de la **falta de claridad financiera** al proporcionar un sistema automatizado que transforma el caos de los datos transaccionales en una imagen financiera clara, precisa y accionable a través de una simple conversación.

---

## 🚀 Justificación de la Tecnología: N8N vs. Código Puro

Para la construcción de este MVP, se eligió la plataforma de automatización de flujos de trabajo **N8N** en lugar de una solución desarrollada puramente con código (ej. un backend en Python/Node.js con una base de datos SQL). La elección se fundamenta en las siguientes ventajas estratégicas para un prototipado rápido y validación de concepto:

### 1. **Velocidad de Desarrollo y Prototipado**
Una solución con código puro requeriría configurar un entorno de desarrollo, escribir un servidor web (con frameworks como Flask o Express), gestionar SDKs para las APIs de Telegram y Google, y manejar la lógica de la base de datos. Este proceso podría tomar semanas. Con N8N, el mismo flujo funcional se construyó y probó en cuestión de horas. Su interfaz visual permite conectar nodos pre-construidos, eliminando la necesidad de escribir código repetitivo y boilerplate.

### 2. **Enfoque en la Lógica de la IA (El Prompt)**
N8N abstrae la complejidad de la infraestructura (autenticación, manejo de peticiones HTTP, etc.), permitiendo que el esfuerzo se concentre en el verdadero núcleo del proyecto: **el diseño y refinamiento del prompt para el modelo de lenguaje (Gemini)**. El valor de este agente no reside en su capacidad para conectarse a una API, sino en su habilidad para interpretar el lenguaje natural, y N8N facilitó la iteración rápida sobre esta lógica central.

### 3. **Flexibilidad y Bajo Costo**
N8N ofrece un modelo "self-hosted" gratuito o un plan cloud asequible, eliminando los costos de servidor asociados con una aplicación tradicional. Más importante aún, su naturaleza visual y modular hace que sea extremadamente fácil modificar el flujo. Añadir un nuevo paso, cambiar la lógica de un filtro o incluso reemplazar un servicio (ej. cambiar Google Sheets por Airtable) es un proceso de arrastrar y soltar, no de refactorizar código.

### 4. **Visibilidad y Depuración**
La interfaz de N8N proporciona una visión clara de cómo fluyen los datos a través de cada paso del workflow. Depurar es tan simple como inspeccionar la entrada y salida de cada nodo, una tarea considerablemente más rápida que leer logs o usar depuradores de código en un entorno de desarrollo tradicional.

En conclusión, para un MVP académico cuyo objetivo es **validar la lógica de un agente de IA** y demostrar una solución funcional a un problema, N8N es la herramienta óptima por su velocidad, bajo costo y enfoque en la lógica de negocio en lugar de la complejidad de la infraestructura.

---

## ⚙️ Guía de Uso y Configuración

Este proyecto consta de dos flujos de trabajo en N8N que trabajan en conjunto. Para configurarlo, sigue estos pasos:

### Prerrequisitos
1.  Una instancia de **N8N** (Cloud o self-hosted).
2.  Una cuenta de **Telegram** y un bot creado a través de **BotFather**.
3.  Una cuenta de **Google** para Google Sheets y una clave de API para **Google AI (Gemini)**.

### Pasos de Configuración
1.  **Crea la Base de Datos en Google Sheets:** Crea una nueva hoja de cálculo con las siguientes columnas en la primera fila: `ID_Transaccion`, `ID_Usuario`, `Timestamp`, `Input_Original`, `Tipo`, `Monto`, `Comerciante_Limpio`, `Categoria_Final`, `Es_Recurrente`, `Notas_IA`, `Status`.
2.  **Importa los Workflows:** Descarga los archivos `workflow-principal.json` y `workflow-correccion.json` de este repositorio. En N8N, ve a `File > Import from File` e importa ambos flujos.
3.  **Configura las Credenciales:** Dentro de cada workflow, necesitarás configurar las credenciales para los siguientes nodos:
    * **Telegram Trigger:** Conecta tu bot de Telegram usando el token de API que te dio BotFather.
    * **Gemini ("Message a model"):** Añade tu clave de API de Google AI.
    * **Google Sheets:** Conecta tu cuenta de Google y, en cada nodo, selecciona la hoja de cálculo y la hoja correctas.
4.  **Activa los Workflows:** Activa ambos workflows usando el interruptor en la esquina superior derecha de N8N.

### Funcionamiento
1.  **Registrar una Transacción:** Envía un mensaje a tu bot de Telegram con un gasto o ingreso en lenguaje natural.
    * Ejemplo: `mercado en el éxito 185.000`
    * Ejemplo: `recibí el pago de la quincena 1.600.000`
2.  **Recibir Confirmación:** El bot responderá con un resumen de la transacción registrada y su categoría asignada, junto con un ID de transacción (ej. `TXN_1725667389456`).
3.  **Corregir una Categoría:** Si la categoría asignada por la IA es incorrecta, responde con el comando `corregir` seguido del ID y la nueva categoría.
    * Ejemplo: `corregir TXN_1725667389456 Hogar`
4.  **Verificar en Google Sheets:** La hoja de cálculo se actualizará en tiempo real con cada transacción registrada y corregida.
