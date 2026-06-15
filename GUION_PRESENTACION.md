# Guion de Presentación — *F1: Predicción de Tiempos de Vuelta*
### Qué decir en cada diapositiva · presentación en español · diapositivas en inglés

**Duración objetivo: ~16–18 min** (con margen sobre el mínimo de 15). Tiempos sugeridos por
diapositiva entre paréntesis; si vas corto, extiende las diapositivas **9, 11 y 12** (son las de
más contenido). Hay **16 diapositivas**.

**Arco narrativo (la idea que debe quedar):**
> "Un modelo puede *parecer* casi perfecto (R²=0.996) y aun así no servir, porque solo está
> midiendo **en qué circuito estamos**. Reformulamos el problema para medir el **ritmo real** y lo
> evaluamos con **honestidad** (prediciendo Grandes Premios nunca vistos). El resultado es más
> humilde pero verdadero — y revela qué importa: el **offset del circuito**, el **combustible** y
> el **neumático**."

---

### Diapositiva 1 — Portada *(~30 s)*
**Decir:** "Buenas tardes. Somos Héctor Eguiarte, Sinuhe Salamanca y Eduardo Martínez, y les presentamos nuestro proyecto:
un sistema de minería de datos y aprendizaje automático que **predice los tiempos de vuelta en
Fórmula 1** a partir de datos reales de telemetría."
**Nota:** Energía y breve. Establece el tema y pasa.

---

### Diapositiva 2 — Resumen ejecutivo *(~75 s)*
**Decir:** "El objetivo es predecir el tiempo de una vuelta con información disponible *antes* de que
ocurra. Pero el aporte central de este proyecto no es un número de exactitud alto — es una
**lección metodológica**. Les adelanto el desenlace: nuestro primer modelo alcanzó un R² de
**0.996**, casi perfecto. Suena espectacular… pero como verán, ese número era en gran parte una
**ilusión**: medía el circuito, no la habilidad de predecir el ritmo. Hoy les vamos a contar cómo
lo descubrimos y cómo lo corregimos."
**Nota:** Es tu *gancho*. Siembra la intriga del "R² engañoso" sin resolverla. No la expliques aún.

---

### Diapositiva 3 — El objetivo *(~45 s)*
**Decir:** "En concreto, queremos una herramienta para el **estratega de carrera**: estimar el ritmo en
tiempo real para tomar decisiones tácticas — por ejemplo, cuándo parar en boxes — *antes* de que el
coche cruce la meta. Si puedes anticipar el tiempo de las próximas vueltas, puedes anticipar la
estrategia del rival."
**Nota:** Conecta lo técnico con una decisión de negocio concreta.

---

### Diapositiva 4 — Definición del problema *(~40 s)*
**Decir:** "La pregunta que guía todo el proyecto es esta: ¿podemos predecir el tiempo de vuelta con
suficiente precisión como para preparar una estrategia distinta que ayude al equipo a rendir
mejor? Todo lo que sigue es nuestro intento de responderla con honestidad."
**Nota:** Léela casi como pregunta retórica; marca el inicio del desarrollo.

---

### Diapositiva 5 — Panorama de datos *(~75 s)*
**Decir:** "Construimos un dataset propio con **FastF1**, la API oficial de datos de Fórmula 1.
Reunimos **19.245 vueltas** de la temporada 2023 — 20 Grandes Premios, todos los pilotos y
equipos. Y aquí viene una decisión importante de criterio: filtramos el ‘ruido’. Quitamos vueltas
de entrada y salida de boxes, vueltas bajo Safety Car y de lluvia extrema, para quedarnos con el
**ritmo de carrera puro**. No es solo descargar datos: es decidir qué cuenta como una vuelta
representativa."
**Nota:** Enfatiza el filtrado — demuestra criterio de dominio, no solo volumen.

---

### Diapositiva 6 — Pipeline del proyecto *(~70 s)*
**Decir:** "Esta es la arquitectura de extremo a extremo. **Primero**, extraemos y limpiamos los datos con
FastF1. **Segundo**, entrenamos el modelo en dos versiones: la v1, que predice el tiempo de vuelta
absoluto; y la v2, que predice el *déficit de ritmo* y se valida de forma honesta. **Tercero**, el
sistema produce tres salidas: un modelo entrenado y guardado, un **reporte automático** generado
con IA, y un **dashboard interactivo** de telemetría. Todo el pipeline es reproducible en un solo
notebook."
**Nota:** Da al jurado el mapa mental completo antes de entrar en detalle.

---

### Diapositiva 7 — Ingeniería de variables *(~75 s)*
**Decir:** "Estas son las variables clave. La más importante es **CircuitRefTime**: el tiempo de
referencia del circuito, calculado como el promedio de las mejores vueltas de clasificación —
fija la ‘línea base’ de cada pista. Luego, el **desgaste del neumático** y el **número de vuelta**,
que capturan la degradación y el efecto del combustible. Y factores de contexto: el **clima**
—lluvia, temperatura de pista y aire, humedad— y el **compuesto** de neumático. La idea es darle al
modelo todo lo que un ingeniero miraría antes de la vuelta."
**Nota:** Menciona que estas variables están disponibles *antes* de la vuelta (sin fuga de información).

---

### Diapositiva 8 — Análisis exploratorio: correlación *(~70 s)*
**Decir:** "Antes de modelar, exploramos. Este mapa de calor muestra las correlaciones entre variables.
Fíjense en una en particular: el tiempo de vuelta correlaciona **0.92** con CircuitRefTime — una
relación lquísima fuerte. En ese momento parecía una gran noticia… pero, guarden ese 0.92: es
justo la pista que nos tendió una **trampa**, y la van a entender en dos diapositivas."
**Nota:** Asegúrate de que la imagen sea el heatmap de tiempos de vuelta. Es el puente hacia el modelo.

---

### Diapositiva 9 — Comparación de modelos *(~90 s · CLAVE)*
**Decir:** "Entrenamos tres modelos de regresión: Ridge, Random Forest y Gradient Boosting, con un
preprocesamiento estándar — codificación de variables categóricas y estandarización. **Random
Forest gana**, con un error medio de menos de **0.4 segundos** y un **R² de 0.996**. Casi perfecto.
Aquí es donde la mayoría de los proyectos pondrían ‘misión cumplida’… pero nosotros nos hicimos una
pregunta incómoda: ¿de verdad el modelo entiende el ritmo, o solo está aprendiendo a distinguir un
circuito de otro? Porque recuerden ese 0.92 con CircuitRefTime."
**Nota:** Diapositiva pesada en texto (el ‘verdict’). Habla pausado y deja la duda planteada para la
siguiente.

---

### Diapositiva 10 — ¿Qué modelo gana? (v1) *(~60 s)*
**Decir:** "Aquí está la comparación de error de los tres modelos sobre el conjunto de prueba. Random
Forest es claramente el mejor: 0.38 segundos de error medio absoluto. Sobre el papel, un resultado
excelente. Pero este gráfico esconde el problema, porque está evaluado con una división **aleatoria**
de los datos — y en datos de carreras eso hace trampa: vueltas casi idénticas del mismo stint
quedan a la vez en entrenamiento y en prueba. Vamos a evaluarlo en serio."
**Nota:** Introduce la idea de ‘fuga por división aleatoria’ — prepara el golpe de la diapositiva 11.

---

### Diapositiva 11 — La prueba honesta: v1 vs v2 *(~120 s · EL GIRO)*
**Decir:** "Este es el corazón de la presentación. Hicimos dos cambios. **Uno**: en vez de predecir el
tiempo absoluto, predecimos el **déficit de ritmo** respecto a la clasificación — así el modelo ya
no puede ganar solo sabiendo en qué circuito está. **Dos**: validamos con **GroupKFold por Gran
Premio**, es decir, el modelo entrena con unos circuitos y predice **circuitos que nunca vio** —
que es exactamente el escenario real de un estratega. Miren el resultado: el R² se desploma de
**0.996** a **aproximadamente −0.6**. Negativo. ¿Qué significa? Que predecir un circuito totalmente
nuevo es genuinamente difícil — peor que apostar por el promedio. Y eso **está bien**: es la verdad
que el 0.996 nos estaba ocultando. El primer modelo no era bueno; solo medía la longitud del
circuito."
**Nota:** Tu diapositiva estrella — dale aire. Marca el contraste 0.996 → −0.6 con la mano sobre el gráfico.
Si vas corto de tiempo, esta es la que debes alargar.

---

### Diapositiva 12 — Qué impulsa el ritmo (v2) *(~90 s)*
**Decir:** "Si el circuito ya no es una trampa, ¿qué impulsa el ritmo? Usamos **importancia por
permutación**, que es más honesta que la importancia clásica. El resultado es revelador: incluso
prediciendo el *déficit de ritmo*, **el circuito sigue siendo el factor número uno** — porque cada
pista tiene su propio desfase entre clasificación y carrera, y eso es justo lo que hace difícil
generalizar. Después aparecen los impulsores reales del ritmo: el **combustible** —que aligera el
coche vuelta a vuelta—, el **compuesto** de neumático y el **número de vuelta**. Es decir: física de
carrera, no identidad de la pista."
**Nota:** Corrige cualquier expectativa: el circuito *sigue* importando; lo nuevo es que ahora vemos
también combustible y neumático. Conecta con la dificultad de la diapositiva 11.

---

### Diapositiva 13 — Predecir un Gran Premio no visto *(~80 s)*
**Decir:** "Para hacerlo tangible, ocultamos por completo un Gran Premio — **Mónaco** — y entrenamos con
el resto. Este gráfico compara el tiempo real contra el predicho para cada vuelta de Mónaco. El
error medio sobre el tiempo reconstruido es de unos **5,7 segundos**. Mónaco es, además, el caso más
duro: un circuito urbano, lento, con muy poca degradación, muy distinto al resto. Es un recordatorio
honesto de los límites del modelo cuando enfrenta algo realmente nuevo."
**Nota:** Humaniza el número: Mónaco es atípico, por eso cuesta. Refuerza la honestidad del proyecto.

---

### Diapositiva 14 — Limitaciones y próximos pasos *(~80 s)*
**Decir:** "Somos transparentes con los límites. **Uno**: generalizar a un circuito nuevo es el caso más
difícil, por ese desfase propio de cada pista. **Dos** — y esta es la clave práctica: el uso real
del estratega no es ‘un circuito nuevo’, sino **predecir las vueltas posteriores de una carrera en
un circuito con historial**. Una validación **temporal** —entrenar con las vueltas tempranas y
predecir las tardías— daría métricas mucho mejores, y es el siguiente paso natural. **Tres**:
capturar el compuesto de la vuelta de referencia y curvas de degradación. **Cuatro**: pasar de una
predicción puntual a **intervalos** de confianza, para comunicar el riesgo."
**Nota:** Aquí cierras el arco: el caso difícil tiene solución (validación temporal). Deja al jurado con
sensación de madurez, no de fracaso.

---

### Diapositiva 15 — Recomendaciones técnicas *(~75 s)*
**Decir:** "Resumiendo nuestras recomendaciones: **uno**, enriquecer los datos con curvas de degradación
por stint y el compuesto de referencia. **Dos**, adoptar la validación honesta basada en tiempo —el
uso real, donde el modelo rinde mucho mejor. Y **tres**, predicciones con intervalos de confianza
para que el estratega vea el riesgo, no solo un número. Son pasos concretos y accionables."
**Nota:** Es el ‘qué haríamos después’. Enlázalo con la diapositiva 14.

---

### Diapositiva 16 — Cierre / Preguntas *(~45 s)*
**Decir:** "En resumen: aprendimos a distinguir un modelo que *parece* preciso de uno que *de verdad*
entiende el ritmo de carrera — y construimos un pipeline reproducible para demostrarlo. La lección,
más allá de la Fórmula 1, es no dejarse engañar por una métrica bonita. Muchas gracias; quedamos
atentos a sus preguntas."
**Nota:** Cierra con la frase de la diapositiva. Ten a mano los números clave.

---

## Posibles preguntas del jurado (prepáralas)
- **"¿Por qué un R² negativo no es un error del modelo?"** → Mide la generalización a un circuito
  nunca visto; ser peor que la media ahí es esperable y honesto. La v1 ocultaba esa dificultad con
  una división aleatoria que filtraba información.
- **"Si la importancia dice que el circuito sigue mandando, ¿de qué sirvió la v2?"** → La v2 deja de
  inflar la métrica con la longitud del circuito y revela los impulsores *modificables* del ritmo
  (combustible, neumático), que son los que un estratega puede usar.
- **"¿Por qué no usaron redes neuronales o SVM?"** → En datos tabulares, los ensambles de árboles
  (Random Forest / HistGBR) suelen rendir mejor; lo reportamos con honestidad en vez de forzar un
  modelo más complejo por moda.
- **"¿Cuál es el uso práctico entonces?"** → Predecir las vueltas restantes de una carrera en un
  circuito con historial (validación temporal); ahí la precisión es alta y útil para la estrategia.
- **"¿Cómo evitan fugas de información (leakage)?"** → CircuitRefTime proviene de la clasificación
  (pre-carrera) y validamos agrupando por Gran Premio, sin mezclar vueltas del mismo stint entre
  entrenamiento y prueba.
- **"¿Qué tan grande es el dataset y de qué año?"** → 19.245 vueltas limpias, temporada 2023, 20 GPs.

## Datos clave a memorizar
19.245 vueltas · 20 GP (2023) · **v1**: Random Forest, MAE 0.38 s, R² **0.996** · **v2**: pace-delta
+ GroupKFold, R² **≈ −0.6** · PaceDelta medio **5.3 s** · Mónaco oculto: MAE **≈ 5.7 s**.
