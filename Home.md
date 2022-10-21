# Primera Etapa

**La descripción más detallada de cada sección se encuentra en el [documento](https://github.com/UnfriendlyKoala/Proyecto_IN_2022-20/blob/main/Documento%20-%20Etapa%201%20-%20Proyecto%20de%20Inteligencia%20de%20Negocios.pdf)**

Elegimos el problema del contexto de salud mental, dar apoyo a la detección de intentos de suicidio a partir de información recolectada de Reddit a nivel de comunidades que sufren de depresión o han intentado suicidarse, pues nos parece un problema más relevante.

## Presentación
[Link a la presentación de la primera etapa del proyecto 1] (https://github.com/UnfriendlyKoala/Proyecto_IN_2022-20/blob/main/Presentaci%C3%B3n%20-%20Etapa%201%20-%20Proyecto%20de%20Inteligencia%20de%20Negocios.pdf)

## Video
[Link al video de la primera etapa del proyecto 1](https://youtu.be/uVdYkJqLz2Y)

## Roles

**María Valentina García**: Líder de datos y líder de analítica 

**Pedro Vallejo**: Líder de proyecto y líder de negocio 

## Comprensión de negocio y enfoque analítico 

El negocio necesita automatizar la detección de intentos de suicidio a partir de información recolectada de Reddit a nivel de comunidades que sufren de depresión o han intentado suicidarse.

Para esto, vamos a implementar una tarea de aprendizaje supervisado, utilizando algoritmos de clasificación de texto en "suicide" y "non suicide". Los algoritmos que se seleccionaron para llevar esto a cabo son: 

* Árboles de decisión 

* Bosques aleatorios 

* Bernoulli – Naive Bayes 

* Multinomial– Naive Bayes 

* Máquina de Soporte Vectorial con kernel lineal – LinearSVC 

El criterio de selección se dio respecto a dos factores importantes: desempeño en clasificación, según experiencia de laboratorios pasados y según la literatura, y tiempo de ejecución. 

La organización se verá beneficiada ya que teniendo un sistema automatizado se podrán evaluar y concluir sobre cantidades masivas de datos de una manera rápida y eficiente. Dado esto proceso, se abre la posibilidad del negocio de responder de manera ágil sobre los casos de emergencia que se puedan presentar dentro de su plataforma.  

## Preparación de los datos
Esta etapa se puede clasificar en limpieza, normalización y vectorización de texto. Un paso extra se realizó para el algoritmo de Árboles de Decisión, que es el balanceo de clases. El notebook de preparación se encuentra en el siguiente [enlace](https://github.com/UnfriendlyKoala/Proyecto_IN_2022-20/blob/main/Preparaci%C3%B3nDatos/Preparaci%C3%B3nDatos%20-%20Jupyter%20Notebook.pdf) y da como resultado el dataset que se encuentra en el siguiente enlace de [Drive](https://drive.google.com/file/d/1kpPva0LPgWYG_54WeXlnH9ySfWfem-Aq/view)

## Modelado y evaluación 

Se implementaron 5 algoritmos de clasificación:  

* Árboles de decisión ([notebook](https://github.com/UnfriendlyKoala/Proyecto_IN_2022-20/blob/main/ArbolesDeDecision/ArbolDeDecision.html)): F1 Score de 0.86.

* Bosques aleatorios ([notebook](https://github.com/UnfriendlyKoala/Proyecto_IN_2022-20/blob/main/RandomForest/RandomForest.html)): F1 Score de 0.91.

* Bernoulli – Naive Bayes ([notebook](https://github.com/UnfriendlyKoala/Proyecto_IN_2022-20/blob/main/Naive-Bayes%20y%20SVM/Naive-Bayes%20y%20SVM.html)): F1 Score de 0.75.

* Multinomial– Naive Bayes ([notebook](https://github.com/UnfriendlyKoala/Proyecto_IN_2022-20/blob/main/Naive-Bayes%20y%20SVM/Naive-Bayes%20y%20SVM.html)): F1 Score de 0.90.

* Máquina de Soporte Vectorial con kernel lineal – LinearSVC ([notebook](https://github.com/UnfriendlyKoala/Proyecto_IN_2022-20/blob/main/Naive-Bayes%20y%20SVM/Naive-Bayes%20y%20SVM.html)): F1 Score de 0.93.

Los dos primeros algoritmos se escogieron basados en los buenos resultados obtenidos en el laboratorio de clasificación. Los tres últimos se escogieron en base a una revisión de los mejores algoritmos para clasificación de textos en la literatura. 

Es importante resaltar que se intentó implementar otros algoritmos de clasificación como KNN y BaggingClassifier, pero estos tomaron un tiempo de ejecución demasiado grande en comparación a los 5 seleccionados, es por esto que se descartaron. Cada uno toma horas solamente en el entrenamiento.  

## Resultados

Todos los modelos tienen precisión alta definida como una mayor al 60%. A pesar de esto, el modelo que tuvo un mejor puntaje F1 score (que representa tanto el recall y la precisión), fue el de máquina de soporte vectorial **LinearSVC**, el cual fue de F1:0.93. Además, este modelo no tuvo overfitting pues el Recall también es alto, de maś del 90%. Una ventaja adicional y que es útil para el tipo de plataformas como Reddit, que manejan grandes cantidades de datos, es que el tiempo de ejecución de LinearSVC es muy bajo siendo del orden de segundos.La clasificación con este algoritmo se da de la siguiente manera:

![Matriz de confusión](https://github.com/UnfriendlyKoala/Proyecto_IN_2022-20/blob/main/cm.png)

Además, encontramos que las palabras que tienen más importancia al momento de la clasificación son las relacionadas con suicidio (suicide), ayuda (help), morir (die), matar (kill), como se muestra en el siguiente gráfico:

![Importancia de las palabras](https://github.com/UnfriendlyKoala/Proyecto_IN_2022-20/blob/main/features.png)

La selección de estas palabras como las más importantes tiene sentido en el contexto de usuarios de comunidades que sufren de depresión o han intentado suicidarse, y con respecto a nuestro objetivo que es identificar potenciales intentos de suicidio. 

Siendo así, sugerimos a la empresa utilizar el algoritmo de LinearSVC con un parámetro C=1.12, pues tiene muy buenos resultados al momento de clasificar comentarios entre “suicide” y “non suicide”, no hace overfitting y tiene un tiempo de ejecución extremadamente corto. Teniendo en cuenta la gran cantidad de datos manejados, consideramos que esta es la mejor opción. Recomendamos tener especial cuidado con los comentarios que contienen las palabras “suicide”, “anymore”, “myself”, “help”, “die”, y las otras que se muestran en el gráfico de barras anterior. Sugerimos tener un identificador automático de estas palabras para hacerle seguimiento a estos usuarios desde una etapa temprana y tener así más chances de detectar los intentos de suicidio.  

Los resultados se explican mejor en el video.

# Segunda Etapa