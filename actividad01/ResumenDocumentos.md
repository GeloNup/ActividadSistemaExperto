# Resumen: Ingeniería del Conocimiento y Sistemas Basados en Reglas

---

# Parte 1. Ingeniería del Conocimiento

## Conceptos base

- **Conocimiento**: combinación de estructuras de datos y procedimientos interpretativos que producen comportamiento inteligente. Se forma de hechos, conceptos, reglas, ideas y asociaciones para modelar el mundo real.
- **Tipos de conocimiento**:
  - *Declarativo*: un hecho o atributo de un objeto/persona/concepto y sus relaciones.
  - *Procedural*: conjunto de reglas que el experto usa para resolver problemas (genera más conocimiento).
  - *Metaconocimiento*: conocimiento sobre el propio conocimiento; forma parte del motor de inferencia.

## Actores

- **Ingeniero de Conocimiento (ICO)**: especialista informático que extrae el conocimiento del experto humano (con preguntas u otros métodos) y lo plasma e implementa en una **base de conocimiento**. Necesita nociones de psicología para interpretar al experto.
- **Experto humano**: persona de prestigio que pone su experiencia a disposición del sistema.
- **Usuario**: quien usará el sistema; su conocimiento debe considerarse en el diseño.

## ¿Qué es la Ingeniería del Conocimiento (IC)?

Disciplina (rama de la IA) que permite construir **sistemas expertos (SE)**. Se ocupa de la adquisición, representación, validación, inferencia, explicación y mantenimiento del conocimiento. Sirve para dominios difíciles para la informática convencional, donde el conocimiento suele estar mal estructurado, ser inconsistente, incompleto o impreciso.

### Cinco actividades de la IC

1. **Adquisición** del conocimiento (de expertos, libros, sensores, etc.).
2. **Representación** del conocimiento (organizarlo en la base de conocimiento).
3. **Validación** (que el conocimiento se asemeje a la realidad / al experto).
4. **Inferencia** (software que permite deducir conclusiones).
5. **Explicación y justificación** (capacidad de explicar las conclusiones).

## Los 3 procesos fundamentales

1. **Adquisición del conocimiento** — extraer el conocimiento de las fuentes.
2. **Representación del conocimiento** — codificar y hacer explícitas las reglas.
3. **Base de conocimiento** — la información entra tal como llega (el orden no influye); suele representarse con **reglas de producción** ("para ciertas causas, ciertos efectos").

## Adquisición del Conocimiento (AC)

**Fuentes**:
- *Estática (secundaria)*: contenido fijo (libro, revista, artículo, película).
- *Dinámica (primaria)*: variable y basada en la experiencia (el experto humano).

**Objetivo**: comprender cómo un individuo realiza una actividad para poder automatizarla.

### Etapas de la Adquisición (5)

1. **Identificación** — reconocer el problema y sus características; dividir en subproblemas.
2. **Entendimiento** — determinar conceptos y relaciones; decidir cómo representarlos.
3. **Formalización** — organizar el conocimiento según el esquema elegido (mezcla AC con representación).
4. **Implementación** — programar el conocimiento; se obtiene un prototipo de SE.
5. **Pruebas** — validar con ejemplos; revisar reglas con el experto si es necesario.

## Representación del Conocimiento (KR)

Llevar el conocimiento extraído a una forma inteligible. Una buena representación debe ser: **sencilla, fácil de modificar, transparente, independiente y relacional**.

### Esquemas de representación

1. **Reglas de lógica simbólica**
   - *Lógica proposicional*: cada hecho es un símbolo (V/F); usa operadores (∧, ∨, ~, →, ≡). Inferencia con **Modus Ponens**, **Modus Tollens** y **Modus Tollendo Ponens**.
   - *Lógica de predicados*: lenguaje formal con predicados, variables, funciones, constantes, cuantificadores (∃, ∀).
2. **Redes semánticas** — grafos de nodos (elementos) y enlaces (relaciones); relaciones típicas *ES-UN* y *ES-SUBCONJUNTO*. Razonamiento por propagación de activación.
3. **Gráficos conceptuales (mapas de conocimiento)** — relaciones de precedencia, jerarquía y causa-efecto.
4. **Árboles de decisiones** — nodos (metas) y ramas (decisiones); representan el espacio de búsqueda.
5. **Frames (marcos) o slots** — estructuras de objetos con atributos (slots) y facetas; organizados jerárquicamente con herencia. Combinan lo procedural y lo declarativo.
6. **Diagramas lógicos** — esquemas *declarativos* (hechos estáticos) vs. *procedimentales* (reglas dinámicas).

## Técnicas / Métodos de Adquisición

| Método | Descripción | Ejemplos |
|---|---|---|
| **Manuales** | El ICO obtiene el conocimiento por interacción directa. Lentos, costosos, imprecisos, pero capturan lo que otros no. | Entrevistas (estructurada, semiestructurada, no estructurada); métodos de búsqueda (protocolos, observación); casos de análisis, lluvia de ideas, prototipos, examen, informes. |
| **Semiautomatizados** | Apoyan al experto o al ICO. | Soporte al experto (Análisis de Rejilla / *Repertory Grid*); soporte al ICO (editores, explicación, documentación). |
| **Automatizados** | Minimizan/eliminan al experto y al ICO. | Reglas de inducción (algoritmo **ID3**); aprendizaje automatizado. |

---

# Parte 2. Sistemas Expertos Basados en Reglas

## Idea general

Muchas situaciones complejas se rigen por **reglas deterministas** (control de tráfico, seguridad, banca). Son la metodología más sencilla de los sistemas expertos: la **base de conocimiento** contiene las reglas y el **motor de inferencia** saca conclusiones con lógica clásica.

## Base de conocimiento: hechos y reglas

- **Hechos**: información de una situación particular. Dinámicos, cambian entre aplicaciones. Se guardan en la **memoria de trabajo**.
- **Reglas**: relaciones generales entre objetos. Estáticas y permanentes. Se guardan en la **base de conocimiento**.

### Definición de regla

`Si premisa, entonces conclusión`

- **Premisa (antecedente)**: expresión lógica entre *si* y *entonces*, con una o más afirmaciones objeto-valor unidas por *y*, *o*, *no*.
- **Conclusión (consecuente)**: expresión lógica tras *entonces*.
- **Regla simple**: solo expresiones lógicas simples. **Regla compuesta**: con expresiones compuestas.

**Restricciones frecuentes**: no permitir *o* en la premisa, limitar conclusiones a expresiones simples, usar formas normales. Gracias a la **sustitución de reglas**, una regla general puede reemplazarse por un conjunto equivalente sin perder generalidad.

## Motor de inferencia

Usa hechos + reglas para obtener conclusiones (**simples**: de una regla; **compuestas**: de varias).

**Pasos de interpretación de reglas**:
1. **Reconocimiento de patrones** — comparar reglas con la memoria de trabajo; las aplicables van a la **Agenda**.
2. **Resolución de conflictos** — elegir una regla y ejecutar su conclusión.
3. **Ejecución** — cambia la memoria de trabajo.

### Reglas de inferencia

- **Modus Ponens** (hacia adelante): si la premisa es cierta, la conclusión pasa a ser conocimiento. Si "A es cierto" y "Si A entonces B" → **B es cierto**. La más usada.
- **Modus Tollens** (hacia atrás): si la conclusión es falsa, la premisa es falsa. Si "Si A entonces B" y "B es falso" → **A es falso**. Menos usada pero complementaria.
- Ambas combinadas dan más conocimiento que cada una por separado.

### Mecanismo de resolución (conclusiones compuestas)

1. Sustituir cada regla por su expresión lógica equivalente.
2. Combinar las expresiones en una sola.
3. Usar esa expresión para obtener la conclusión.

> No siempre concluye: si se desconoce la verdad de una expresión, el motor abandona la regla o **pregunta al usuario**. **Hipótesis del mundo cerrado**: lo que no se demuestra cierto, se considera falso.

## Estrategias de inferencia

### Encadenamiento de reglas (hacia adelante)

Se usa cuando las premisas de unas reglas coinciden con las conclusiones de otras. Con los hechos se generan nuevos hechos hasta que no se pueda concluir más.

**Algoritmo**: asignar valores conocidos → ejecutar cada regla y concluir → repetir hasta que no haya nuevos hechos. Diferencia claramente **memoria de trabajo** de **base de conocimiento**.

### Encadenamiento orientado a un objetivo (hacia atrás)

El usuario fija una **variable objetivo**; el algoritmo navega las reglas buscando su valor y, si falta información, pregunta al usuario solo por lo relevante. Ventaja: puede resolver el objetivo aunque muchos objetos sigan desconocidos (si son irrelevantes para la meta).

- Encadenamiento → **hacia adelante** (Modus Ponens).
- Orientado a objetivo → **hacia atrás** (Modus Tollens).
- Uso típico: hacia adelante parte de síntomas → busca enfermedades; hacia atrás parte de enfermedades → busca síntomas.

### Compilación de reglas

Si datos y objetivos se conocen de antemano, se escriben los objetivos en función de los datos (**ecuaciones objetivo**). Ej.: `M = A ∧ B ∧ D ∧ E ∧ F ∧ H ∧ I`.

## Control de la coherencia

Evita que información inconsistente entre a la base de conocimiento y ayuda al usuario a no dar hechos contradictorios.

- **Reglas coherentes**: existe al menos un conjunto de valores que produce conclusiones **no contradictorias**.
- **Valores no factibles**: valores que siempre llevan a contradicción; deben eliminarse de la lista de valores posibles del objeto.
- Basta comprobar la coherencia **una vez**, al introducir cada regla. Una regla incoherente se devuelve al experto para corregirla.
- **Coherencia de hechos**: el sistema no acepta datos que contradigan reglas o hechos; debe **actualizar continuamente** la base y eliminar valores no factibles tras cada hecho.

> *Ejemplo de los agentes secretos*: muestra que un conjunto de reglas puede ser insuficiente (no incluía "solo un agente por país") y que Modus Tollens permite reducir reglas redundantes.

## Explicación de conclusiones

Las conclusiones no bastan: el usuario espera saber **por qué**. Como el motor sabe de qué regla vino cada conclusión, el subsistema de explicación entrega la lista de hechos concluidos + las reglas usadas (ej.: "C = cierto, basada en la Regla 1").

## Ejemplo de aplicación: control de tráfico ferroviario

Diseño de reglas para evitar colisiones entre trenes en 5 vías con 14 señales (verde/rojo). Se combinan reglas para: salida de trenes, vías ocupadas, señales enfrentadas y cruces, manteniendo coherencia mediante actualización automática del conocimiento.

## Limitaciones e incertidumbre

Los sistemas basados en reglas sirven para casos **deterministas**, pero muchos problemas reales implican **incertidumbre** (ej.: un síntoma no siempre implica una enfermedad). Por eso se extiende la lógica clásica con medidas de incertidumbre, dando paso a los **sistemas expertos basados en probabilidad**, que generalizan a los basados en reglas.

---

## Referencias de los documentos

- *SGMA. Ingeniería de Conocimiento, Capítulo 2.*
- Luis Valencia Cabrera, *Sistemas basados en reglas (2010/2011)*, Universidad de Sevilla. Basado en Castillo, Gutiérrez y Hadi, *Sistemas Expertos y Modelos de Redes Probabilísticas*.
