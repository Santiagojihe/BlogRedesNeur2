---
layout: default
permalink: /trabajo2/
---

# Trabajo 2 – Perceptrón multicapa para riesgo de crédito: PD, LGD y pérdida esperada

**Presentado por:**  
Santiago Jimenez Henao - sjimenezhe@unal.edu.co  
Catalina Arango Sierra - carangosi@unal.edu.co  
Sara Castano Montoya - scastanomo@unal.edu.co  
Juan Diego Cifuentes - jucifuenteso@unal.edu.co

**Profesor:** Juan David Ospina Arango

**Monitor:** Andrés Mauricio Zapata Rincón

**Universidad Nacional de Colombia**  
**Facultad de Minas**  
**Redes Neuronales y Algoritmos Bioinspirados - 2026-02**

---

## Tabla de contenido
{: .no_toc}

* TOC
{:toc}

---

## Enlace Repositorio Git

<https://github.com/jucifuenteso/Redes-neuronales-yalgoritmos-bioinspirados>

## Enlace a la aplicación desplegada

<https://redes-neuronales-yalgoritmos-bioinspirados-aiapuforpvjyjh7tuh2.streamlit.app/>

---

## Parte 1: probabilidad de incumplimiento (PD)

### Resumen

Un perceptrón multicapa (MLP) y una regresión logística (RL) discriminan igual de bien el incumplimiento en créditos de Lending Club: en la partición de prueba, el AUC es 0,669 ± 0,001 (MLP, 30 semillas) y 0,668 (RL), con 6.273 y 48 parámetros respectivamente. La diferencia de medias (0,0005) es menor que una desviación estándar entre semillas (0,0014), por lo que la red no aporta una mejora apreciable en discriminación.

Trabajamos con 268.530 créditos etiquetados (de 887.379 registros crudos, originados entre junio de 2007 y diciembre de 2015) y 17 variables disponibles al momento de la solicitud. La partición es temporal: entrenamiento hasta 2012, validación en 2013 y prueba desde 2014. La tasa de malos pasa de 16,3 % en entrenamiento a 26,0 % en prueba, y eso deteriora la calibración: la red predice en promedio 19,6 % de incumplimiento en prueba frente a 26,0 % observado.

Convertimos la probabilidad en puntaje con base 600, odds de 50 a 1 y 20 puntos para duplicar las odds. La scorecard aditiva de la red reproduce el puntaje exacto con correlación 0,97 y error absoluto medio de 5,7 puntos. Las variables que más reducen el AUC al permutarse son el plazo del crédito, el ingreso anual y la utilización de crédito revolvente.

### Datos

Usamos el conjunto Credit Risk Analysis de Kaggle (Ranadeep, s. f.), con créditos de consumo de la plataforma Lending Club. El archivo `loan.csv` tiene 887.379 registros y 74 columnas; los créditos fueron originados entre junio de 2007 y diciembre de 2015.

#### Variable objetivo

Construimos la variable binaria y a partir de `loan_status` con la codificación del enunciado: 1 es un cliente malo (incumple) y 0 un buen pagador. Los estados sin desenlace conocido (Current, Issued, In Grace Period y Late (16-30 days)) quedan como NA y no se usan. La Tabla 1 muestra el conteo de cada estado.

**Tabla 1.** Conteo de `loan_status` y codificación de la variable objetivo. Fuente: elaboración propia a partir de `loan.csv` (`data_summary.json`).

| `loan_status`                                         | Registros | Codificación |
|-----------------------------------------------------|-----------|--------------|
| Current                                             | 601.779   | NA           |
| Fully Paid                                          | 207.723   | 0            |
| Charged Off                                         | 45.248    | 1            |
| Late (31-120 days)                                  | 11.591    | 1            |
| Issued                                              | 8.460     | NA           |
| In Grace Period                                     | 6.253     | NA           |
| Late (16-30 days)                                   | 2.357     | NA           |
| Does not meet the credit policy. Status:Fully Paid  | 1.988     | 0            |
| Default                                             | 1.219     | 1            |
| Does not meet the credit policy. Status:Charged Off | 761       | 1            |

#### Variables predictoras

Usamos 17 variables de la solicitud: 14 numéricas y 3 categóricas. Calculamos además dos derivadas: la antigüedad crediticia en años (`cr_hist_years`, fecha de originación menos `earliest_cr_line`) y la relación crédito/ingreso (`loan_to_income`). Tras el preprocesamiento el modelo recibe 47 entradas. La Tabla 2 resume las variables, con su significado según el diccionario.

**Tabla 2.** Variables predictoras y su significado. Fuente: LendingClub (s. f.).

| Variable               | Significado según el diccionario                                                      |
|------------------------|---------------------------------------------------------------------------------------|
| `loan_amnt`              | Monto del crédito solicitado por el cliente                                           |
| `term_months`            | Número de pagos del crédito, en meses (36 o 60); se obtiene de term                   |
| `emp_length`             | Antigüedad laboral en años, de 0 (menos de un año) a 10 (diez o más)                  |
| `annual_inc`             | Ingreso anual declarado por el cliente al registrarse                                 |
| `dti`                    | Deuda mensual total (sin hipoteca ni este crédito) sobre el ingreso mensual declarado |
| `delinq_2yrs`            | Moras de 30 o más días en los últimos 2 años                                          |
| `inq_last_6mths`         | Consultas de crédito en los últimos 6 meses, sin contar auto ni hipoteca              |
| `mths_since_last_delinq` | Meses desde la última mora                                                            |
| `open_acc`               | Número de líneas de crédito abiertas                                                  |
| `pub_rec`                | Número de registros públicos negativos                                                |
| `revol_bal`              | Saldo total de crédito revolvente                                                     |
| `revol_util`             | Utilización de la línea revolvente respecto al crédito disponible                     |
| `total_acc`              | Total de líneas de crédito en el historial                                            |
| `home_ownership`         | Situación de vivienda declarada (RENT, OWN, MORTGAGE, OTHER)                          |
| `verification_status`    | Estado de verificación del ingreso (supuesto; ver arriba)                             |
| `purpose`                | Categoría del crédito declarada por el cliente                                        |

### Caso de uso

El modelo lo usa el analista de originación de un banco de consumo en el momento en que llega una solicitud de crédito. Con la información del formulario y del reporte de buró (monto, plazo, ingreso, deuda sobre ingreso, historial de moras, consultas y utilización del crédito), decide si aprueba, rechaza o fija el precio. La salida es la probabilidad de que el cliente sea malo (valor 1) y un puntaje de scorecard que el analista puede explicar al solicitante.

Este caso de uso fija cuatro decisiones de modelamiento:

- **Solo información disponible al solicitar.** Los pagos, las recuperaciones, los saldos pendientes y las fechas del último pago ocurren después del desembolso. Usarlos daría un AUC irreal, así que se excluyen.

- **Sin `int_rate` ni `grade`.** Lending Club las asigna con su propio modelo de riesgo. Un banco que construye su propia scorecard no las tendría antes de decidir.

- **Partición temporal.** Entrenar con créditos antiguos y evaluar con los nuevos imita el uso real: el modelo se entrena con el pasado y puntea solicitudes futuras.

- **Probabilidad calibrada.** El banco necesita la probabilidad de incumplimiento, no solo un orden de riesgo; por eso no se reponderan las clases y se usa la verosimilitud de Bernoulli.

#### Limitaciones del caso de uso

Excluir los créditos *Current* introduce censura: los créditos recientes solo entran si ya terminaron, y los de 36 meses terminan antes que los de 60. Por eso la tasa de malos de las originaciones de 2014 y 2015 no es comparable con la de los años maduros. Además, el conjunto solo contiene créditos aprobados por Lending Club, así que el modelo no ve a los solicitantes rechazados.

### Análisis descriptivo e hipótesis

La tasa de malos de los 268.530 créditos etiquetados es 21,9 %. Cambia mucho con el año de originación: 13,7 % en 2009, 22,9 % en 2013 y 26,2 % en 2014 (Figura 1). Esa deriva temporal es la razón principal de la diferencia entre entrenamiento (16,3 %) y prueba (26,0 %). Las variables con más datos faltantes son `mths_since_last_delinq` (55,2 %) y `emp_length` (4,0 %); el resto tiene menos de 0,1 %.

Formulamos nueve hipótesis sobre qué hace más riesgosa a una persona. La Tabla 3 las contrasta con la tasa de malos observada en los datos.

**Tabla 3.** Hipótesis de riesgo y veredicto según la tasa de malos observada. Fuente: elaboración propia (`descriptive_bad_rate.csv`).

| Hipótesis                                                          | Evidencia                                                                         | Veredicto                    |
|--------------------------------------------------------------------|-----------------------------------------------------------------------------------|------------------------------|
| H1. Un plazo de 60 meses es más riesgoso que uno de 36.            | 34,6 % frente a 18,1 %                                                            | Confirmada                   |
| H2. Un DTI alto aumenta el riesgo.                                 | Crece de 14,9 % (primer decil) a 33,9 % (último decil)                            | Confirmada                   |
| H3. Una alta utilización revolvente aumenta el riesgo.             | De 13,5 % a 28,2 % entre el primer y el último decil                              | Confirmada                   |
| H4. Un ingreso bajo aumenta el riesgo.                             | 28,1 % en el decil más bajo y 16,2 % en el más alto                               | Confirmada                   |
| H5. Más consultas recientes aumentan el riesgo.                    | De 19,9 % (0 consultas) a 29,7 % (5 consultas)                                    | Confirmada                   |
| H6. Las moras y los registros públicos previos aumentan el riesgo. | Moras: de 21,4 % (0) a 28,4 % (4). Registros públicos: de 21,7 % (0) a 27,6 % (3) | Confirmada                   |
| H7. Una historia crediticia corta aumenta el riesgo.               | 23,9 % en el primer decil y entre 20,4 % y 21,1 % en los más antiguos             | Confirmada, con efecto débil |
| H8. El propósito `small_business` es más riesgoso.                   | 32,3 % frente a 21,9 % en el total                                                | Confirmada                   |
| H9. Una mayor antigüedad laboral reduce el riesgo.                 | Entre 20,8 % y 22,7 % sin tendencia clara                                         | No confirmada                |

### Metodología

Todos los modelos usan los mismos datos, el mismo preprocesamiento y las mismas particiones. El código está en el paquete `pdmodel` y cada experimento se lanza con un comando; los parámetros se cambian desde `configs/default.yaml` o con `--set`, sin editar el código.

#### Particiones

Separamos los datos por fecha de originación (`issue_d`), de modo que el modelo se entrena con el pasado y se evalúa con el futuro, como en el uso real. La validación sirve para elegir hiperparámetros y detener el entrenamiento; la prueba solo se usa para reportar.

**Tabla 4.** Particiones temporales. Fuente: `data_summary.json`.

| Partición     | Periodo de originación | Créditos | Tasa de malos |
|---------------|------------------------|----------|---------------|
| Entrenamiento | jun. 2007 a dic. 2012  | 90.347   | 16,3 %        |
| Validación    | 2013                   | 73.194   | 23,0 %        |
| Prueba        | 2014 a dic. 2015       | 104.989  | 26,0 %        |

#### Preprocesamiento

Todas las estadísticas se calculan solo con entrenamiento y se aplican sin cambios a validación y prueba, para evitar fuga de información. Los pasos, en orden, son:

1.  Variables derivadas: logaritmo de `annual_inc` y de `revol_bal`, y la relación `loan_to_income`.

2.  Winsorización de las variables numéricas a los percentiles 1 y 99 de entrenamiento.

3.  Indicador de dato faltante e imputación con la mediana, para las variables que tienen faltantes en entrenamiento.

4.  Estandarización con la media y la desviación estándar de entrenamiento.

5.  Codificación *one-hot* de las categóricas; las categorías con frecuencia menor a 0,5 % se agrupan en una sola.

#### Modelo de referencia

Como modelo de baja complejidad ajustamos una regresión logística con penalización L2 (scikit-learn). Probamos siete valores del inverso de la regularización *C* (de 10⁻⁴ a 100) y elegimos el de mayor AUC en validación, *C* = 0,1.

##### Neurona artificial y perceptrón multicapa

Una neurona calcula una combinación lineal de sus entradas y aplica una función de activación g:

$$z = \mathbf{w}^{\top}\mathbf{x} + b, \qquad h = g(z)$$

Un perceptrón multicapa (MLP) con $$L$$ capas ocultas parte de $$\mathbf{a}^{0} = \mathbf{x}$$. Cada capa oculta calcula:

$$\mathbf{z}^{l} = \mathbf{a}^{l-1} W^{l} + \mathbf{b}^{l}, \qquad \mathbf{h}^{l} = g(\mathbf{z}^{l}), \qquad l = 1,\dots,L$$

La capa de salida produce un solo número, el logit z, y la sigmoide lo convierte en probabilidad:

$$\begin{aligned} z &= \mathbf{a}^{L}\mathbf{w} + b \\ p &= \sigma(z) = \frac{1}{1+e^{-z}} = P(y=1 \mid \mathbf{x}) \end{aligned}$$

La regresión logística es el caso sin capas ocultas: $$p = \sigma(\mathbf{w}^{\top}\mathbf{x} + b)$$.

##### Funciones de activación

- $$\mathrm{ReLU}(z) = \max(0, z)$$

- $$\mathrm{LeakyReLU}(z) = z$$ si $$z > 0$$; $$0{,}01\,z$$ si $$z \le 0$$

- $$\tanh(z) = \dfrac{e^{z} - e^{-z}}{e^{z} + e^{-z}}$$

- Sigmoide (salida): $$\sigma(z) = \dfrac{1}{1 + e^{-z}}$$

Sus derivadas, necesarias para la retropropagación:

- $$\mathrm{ReLU}'(z) = 1$$ si $$z > 0$$; $$0$$ en otro caso

- $$\mathrm{LeakyReLU}'(z) = 1$$ si $$z > 0$$; $$0{,}01$$ en otro caso

- $$\tanh'(z) = 1 - \tanh^{2}(z)$$

- $$\sigma'(z) = \sigma(z)\,\big(1 - \sigma(z)\big)$$

##### Pérdida por máxima verosimilitud

Suponemos que, dado $$x_i$$, el resultado $$y_i$$ sigue una distribución de Bernoulli con parámetro $$p_i = \sigma(z_i)$$, y que los créditos son independientes. La verosimilitud de la muestra es:

$$L(\theta) = \prod_{i=1}^{n} p_i^{\,y_i}\,(1-p_i)^{\,1-y_i}$$

Maximizar la verosimilitud equivale a minimizar el logaritmo negativo promedio, que es la entropía cruzada binaria:

$$J(\theta) = -\frac{1}{n}\sum_{i=1}^{n}\Big[\, y_i \ln p_i + (1-y_i)\ln(1-p_i) \,\Big]$$

En términos del logit se calcula de forma estable como:

$$\max(z,0) - z\,y + \ln\!\big(1 + e^{-|z|}\big)$$

Su derivada respecto al logit, usando $$\sigma' = p(1-p)$$, es:

$$\frac{\partial}{\partial z_i}\Big[-y_i \ln\sigma(z_i) - (1-y_i)\ln\big(1-\sigma(z_i)\big)\Big] = -y_i(1-p_i) + (1-y_i)p_i = p_i - y_i$$

Por tanto $$\partial J/\partial z_i = (p_i - y_i)/n$$. Este resultado simple explica por qué se combina la entropía cruzada con la sigmoide.

##### Retropropagación

Para un lote de $$n$$ créditos, se aplica la regla de la cadena desde la salida hacia la entrada. El error en la salida es $$\boldsymbol{\delta} = (\mathbf{p} - \mathbf{y})/n$$.

Capa de salida:

- $$\nabla_{\mathbf{w}} J = (\mathbf{a}^{L})^{\top}\boldsymbol{\delta}$$

- $$\nabla_{b} J = \sum_i \delta_i$$

- $$d\mathbf{a}^{L} = \boldsymbol{\delta}\,\mathbf{w}^{\top}$$

Para cada capa oculta $$l$$:

- $$\boldsymbol{\delta}^{l} = d\mathbf{a}^{l} \odot g'(\mathbf{z}^{l})$$

- $$\nabla_{W^{l}} J = (\mathbf{a}^{l-1})^{\top}\boldsymbol{\delta}^{l}$$

- $$\nabla_{\mathbf{b}^{l}} J = \sum_i \boldsymbol{\delta}^{l}_{i}$$

- $$d\mathbf{a}^{l-1} = \boldsymbol{\delta}^{l}\,(W^{l})^{\top}$$

El símbolo ⊙ es el producto elemento a elemento. Estas fórmulas se verificaron contra diferencias finitas centradas para las tres activaciones.

##### Optimizadores

Con $$g_t$$ el gradiente del lote en el paso $$t$$ y $$\eta$$ la tasa de aprendizaje, SGD con momento actualiza:

$$\begin{aligned} v_t &= \mu\, v_{t-1} + g_t \\ \theta_t &= \theta_{t-1} - \eta\, v_t \end{aligned}$$

Adam (Kingma y Ba, 2015) usa promedios móviles del gradiente y de su cuadrado, con corrección de sesgo:

$$\begin{aligned} m_t &= \beta_1 m_{t-1} + (1-\beta_1)\,g_t \\ v_t &= \beta_2 v_{t-1} + (1-\beta_2)\,g_t^{2} \\ \hat m_t &= \frac{m_t}{1-\beta_1^{t}}, \qquad \hat v_t = \frac{v_t}{1-\beta_2^{t}} \\ \theta_t &= \theta_{t-1} - \eta\,\frac{\hat m_t}{\sqrt{\hat v_t} + \varepsilon} \end{aligned}$$

con $$\beta_1 = 0{,}9$$, $$\beta_2 = 0{,}999$$ y $$\varepsilon = 10^{-8}$$ (valores del código).

##### Regularización

Penalización L2 (sobre los pesos, sin los sesgos):

$$\begin{aligned} J_{\text{tot}} &= J + \frac{\lambda}{2}\sum_{l}\lVert W^{l}\rVert_F^{2} \\ \nabla_{W^{l}} J_{\text{tot}} &= \nabla_{W^{l}} J + \lambda\, W^{l} \end{aligned}$$

Equivale a una estimación máximo a posteriori con un prior gaussiano centrado en cero sobre los pesos. Con Adam, esta penalización dentro del gradiente no es lo mismo que el decaimiento de pesos desacoplado de AdamW (Loshchilov y Hutter, 2019).

Dropout invertido: en entrenamiento, cada neurona oculta se apaga con probabilidad $$q$$ y las demás se reescalan:

$$\tilde h_j = \frac{m_j}{1-q}\, h_j, \qquad m_j \sim \mathrm{Bernoulli}(1-q)$$

Así $$E[\tilde h_j] = h_j$$, y en inferencia no se aplica máscara (Srivastava et al., 2014).

Parada temprana: se detiene el entrenamiento cuando la pérdida de validación no mejora durante un número de épocas (la paciencia) y se restauran los pesos de la mejor época.

##### Métricas de evaluación

$$\begin{aligned} \mathrm{AUC} &= P(\hat p_{\text{malo}} > \hat p_{\text{bueno}}) + \tfrac{1}{2}\,P(\hat p_{\text{malo}} = \hat p_{\text{bueno}}) \\ \mathrm{Gini} &= 2\cdot\mathrm{AUC} - 1 \\ \mathrm{KS} &= \max_{t}\,\big|F_{\text{malos}}(t) - F_{\text{buenos}}(t)\big| \\ \mathrm{Brier} &= \frac{1}{n}\sum_{i}(\hat p_i - y_i)^2 \quad \text{(Brier, 1950)} \\ \mathrm{ECE} &= \sum_{b=1}^{B}\frac{n_b}{n}\,\big|\bar y_b - \bar p_b\big| \end{aligned}$$

El AUC se calcula por rangos, como el estadístico U de Mann-Whitney normalizado. F es la distribución acumulada del puntaje en cada grupo. En el ECE, $$B$$ es el número de grupos (deciles), $$n_b$$ el tamaño de cada grupo, $$\bar y_b$$ la tasa observada de malos y $$\bar p_b$$ la probabilidad media predicha.

#### Red neuronal

Implementamos el perceptrón multicapa en NumPy, incluidas la propagación hacia adelante, la retropropagación, los optimizadores, el dropout y la parada temprana, para que cada ecuación del informe tenga su línea de código. Una prueba unitaria verifica los gradientes contra diferencias finitas para las tres activaciones. Los pesos se inicializan con He (ReLU y Leaky-ReLU) o Glorot (tanh), y el sesgo de salida arranca en el logit de la tasa base.

Para elegir la arquitectura y los hiperparámetros usamos búsqueda aleatoria (Bergstra y Bengio, 2012), porque cubre mejor un espacio mixto de variables discretas y continuas que una malla del mismo costo. La primera configuración es una referencia fija (dos capas de 32 y 16 neuronas) y las otras 29 se muestrean del espacio de la Tabla 5. Cada configuración se entrena hasta 25 épocas, con parada temprana de paciencia 4 sobre la pérdida de validación, y se elige la de mayor AUC en validación.

**Tabla 5.** Espacio de búsqueda de la red. Fuente: `configs/default.yaml`.

| Hiperparámetro      | Valores                                                        |
|---------------------|----------------------------------------------------------------|
| Capas ocultas       | 1, 2 o 3, todas del mismo ancho                                |
| Neuronas por capa   | 16, 32, 64 o 128                                               |
| Activación          | ReLU, Leaky-ReLU o tanh                                        |
| Dropout             | 0; 0,1; 0,2 o 0,3                                              |
| Penalización L2     | log-uniforme entre 10⁻⁶ y 10⁻²                                 |
| Optimizador         | Adam o SGD con momento                                         |
| Tasa de aprendizaje | Adam: log-uniforme entre 3×10⁻⁴ y 10⁻². SGD: entre 10⁻² y 10⁻¹ |
| Tamaño de lote      | 512, 1.024 o 2.048                                             |

La mejor configuración tiene una capa oculta de 128 neuronas con ReLU, dropout 0,3, penalización L2 de 6,3×10⁻⁵, Adam con tasa de aprendizaje 4,2×10⁻⁴ y lotes de 2.048 (AUC de validación 0,6707). Su mejor época en la búsqueda fue la 23 de 25, así que el límite de épocas pudo cortar el entrenamiento antes de converger; en las corridas finales, con hasta 60 épocas, la mejor época llega a 46.

#### Corridas finales y presupuesto

Entrenamos la configuración elegida con 30 semillas independientes (semilla base 42 más 1.000 más *k*, con *k* de 0 a 29), hasta 60 épocas y paciencia 6. Para cada métrica reportamos media, desviación estándar, mejor y peor valor. La red que usa la scorecard y la aplicación es la de la semilla con menor pérdida en validación (semilla 1047), nunca la elegida con la prueba.

La Tabla 6 muestra el presupuesto de cómputo de cada familia. La regresión logística recibió menos configuraciones que la red, así que la comparación de la sección de resultados debe leerse con esa diferencia presente.

**Tabla 6.** Presupuesto de búsqueda y complejidad. Fuente: `compute_budget.json`.

| Modelo              | Configuraciones | Tiempo de búsqueda | Corridas finales       | Parámetros entrenables |
|---------------------|-----------------|--------------------|------------------------|------------------------|
| Regresión logística | 7               | 2,6 s              | 1 ajuste               | 48                     |
| Red neuronal        | 30              | 207,8 s            | 30 semillas en 401,2 s | 6.273                  |

### Resultados

En la partición de prueba, la red y la regresión logística quedan muy cerca (Tabla 7). La red tiene un AUC medio de 0,6690 con desviación de 0,0014 entre las 30 semillas, y la regresión logística 0,6685, que cae dentro del rango de la red (0,6657 a 0,6712). La red supera a la regresión logística en AUC en 21 de las 30 semillas, en KS en 28 y en Brier en 27. La ventaja es consistente pero pequeña: 0,0038 en KS y 0,0004 en Brier, del orden de una a dos desviaciones estándar entre semillas.

**Tabla 7.** Métricas en la partición de prueba. La regresión logística es un solo ajuste; la red muestra media ± desviación estándar de 30 semillas, con el mejor y el peor valor. Fuente: `comparison_lr_vs_mlp.csv` y `mlp_seeds_metrics.csv`.

| Métrica  | Regresión logística | Red: media ± desv. | Red: mejor | Red: peor |
|----------|---------------------|--------------------|------------|-----------|
| AUC      | 0,6685              | 0,6690 ± 0,0014    | 0,6712     | 0,6657    |
| Gini     | 0,3369              | 0,3379 ± 0,0028    | 0,3424     | 0,3314    |
| KS       | 0,2433              | 0,2471 ± 0,0021    | 0,2506     | 0,2420    |
| Brier    | 0,1853              | 0,1849 ± 0,0003    | 0,1845     | 0,1857    |
| Log-loss | 0,5578              | 0,5562 ± 0,0008    | 0,5547     | 0,5590    |
| ECE      | 0,0709              | 0,0668 ± 0,0020    | 0,0634     | 0,0722    |

#### Fidelidad y resultados

Para la red, el puntaje aditivo se parece mucho al exacto (el que sale de la probabilidad de la red): la correlación en prueba es 0,970 y el error absoluto medio es 5,7 puntos. Para la regresión logística es 0,995 y 1,9 puntos. La diferencia es la contribución de las interacciones, que la aproximación aditiva no recoge.

En prueba, los puntajes exactos de la red van de 452 a 616 y la mayoría queda entre 480 y 585. Los malos se concentran en puntajes menores que los buenos (Figura 6), pero las dos distribuciones se solapan mucho, igual que lo anticipaba el AUC de 0,67. Como el puntaje base de 600 equivale a una probabilidad de 2 % y la población tiene 22 % de malos, casi nadie se acerca a ese valor; es una decisión de escala que se puede cambiar con `--set scorecard.base_odds=...` sin tocar el código.

La Figura 7 muestra los puntos de cada variable continua y la Tabla 9 resume el rango de puntos de las ocho variables con mayor rango. Pasar de un plazo de 36 a 60 meses resta 28,7 puntos, casi 1,5 veces el PDO, de modo que las odds de ser buen pagador se dividen por unas 2,7.

**Tabla 9.** Rango de puntos (máximo menos mínimo) de las variables con mayor rango. Fuente: `scorecard_mlp_points.csv`.

| Variable       | Rango de puntos | Referencia                               |
|----------------|-----------------|------------------------------------------|
| `annual_inc`     | 37,5            | Menos ingreso resta puntos               |
| `revol_util`     | 35,5            | Mayor utilización resta puntos           |
| `term_months`    | 28,8            | 36 meses: +5,3. 60 meses: −23,4          |
| `purpose`        | 25,3            | `small_business`: −18,7. `credit_card`: +6,6 |
| `inq_last_6mths` | 24,3            | Más consultas restan puntos              |
| `loan_amnt`      | 23,7            | Mayor monto resta puntos                 |
| `open_acc`       | 21,1            | Más cuentas abiertas restan puntos       |
| `revol_bal`      | 19,1            | Mayor saldo suma puntos                  |

### Discusión

La red neuronal aportó muy poco frente a la regresión logística en este problema. A continuación se compara con las cuatro lentes que pide el enunciado.

- **Métricas.** En prueba, la red mejora el AUC en 0,0005 (0,6690 frente a 0,6685), el KS en 0,0038 y el Brier en 0,0004. Son ventajas consistentes en KS y Brier (28 y 27 de 30 semillas) pero de magnitud pequeña, y en AUC la regresión logística queda dentro del rango de la red.

- **Variabilidad.** La desviación entre semillas es 0,0014 en AUC y 0,0021 en KS. Esa variabilidad es del mismo orden que la ventaja, así que una sola corrida de la red podría haber quedado por encima o por debajo de la regresión logística por azar. Esa es la razón de usar 30 semillas.

- **Costo de cómputo.** La regresión logística se ajustó en 2,6 s con 7 configuraciones. La red necesitó 207,8 s de búsqueda con 30 configuraciones y 401,2 s para las 30 semillas, y tiene 131 veces más parámetros (6.273 frente a 48). La comparación debe leerse con ese presupuesto desigual: la red tuvo más oportunidades de ajuste.

- **Interpretabilidad.** La regresión logística es aditiva en el logit, así que su scorecard es casi exacta (correlación 0,995, error de 1,9 puntos). La de la red es una aproximación (0,970 y 5,7 puntos) y sus efectos parciales mezclan variables correlacionadas.

En conjunto, la ganancia de la red no compensa su costo ni la pérdida de interpretabilidad, salvo que el uso final valore mucho una mejora marginal del KS. Esto concuerda con lo reportado para datos tabulares, donde los modelos de árboles suelen igualar o superar a las redes. No probamos modelos de árboles en este trabajo, así que no podemos afirmar si habrían superado a ambos modelos.

### Cacería de la alucinación (Parte 1)

#### Hallazgo 1 (datos): los datos crudos con valores nulos afectaron el modelo

La primera versión del preprocesamiento usó los datos crudos sin tratar los valores nulos, como si estuvieran completos.  
Sospecha: el archivo `loan.csv` tiene muchas columnas con valores faltantes, y un modelo no puede ajustarse bien si esos nulos no se tratan de forma explícita.

#### Hallazgo 2 (conceptos): faltaron variables importantes para el nivel de riesgo

La IA propuso un conjunto de variables que dejaba fuera algunas con sentido de riesgo de crédito.  
Sospecha: en riesgo crediticio se esperan variables de capacidad de pago, endeudamiento e historial, y la lista inicial no las incluía todas.

#### Hallazgo 3 (conceptos y datos): se usaron variables arbitrarias, como la ubicación geográfica y el texto de descripción

La IA incluyó la ubicación geográfica (estado y código postal) y el texto libre de descripción como predictores.  
Sospecha: la ubicación no explica la capacidad de pago de una persona y puede introducir sesgo y discriminación indirecta; el texto libre es ruidoso, está muy incompleto y es difícil de justificar.

#### Hallazgo 4 (conceptos): el peso asignado a las variables fue desproporcionado

Los pesos o la importancia de ciertas variables resultaron desproporcionados frente a su sentido de negocio.  
Sospecha: una variable con un peso demasiado grande suele indicar fuga de información, una escala sin normalizar o una variable que resume el objetivo.

Corrección: se excluyeron las variables que resumen el riesgo ya evaluado por el prestamista, se estandarizaron las variables y se añadió regularización L2.

### Gráficas de la Parte 1

**Figura 1.** Tasa de clientes malos por año de originación del crédito. Sube de 13,7 % en 2009 a 22,9 % en 2013 y 26,2 % en 2014, lo que muestra el cambio en el tiempo que motiva la partición temporal.

![Tasa de clientes malos por año de originación del crédito.]({{ "/assets/images/trabajo2-figura-01.png" | relative_url }})

**Figura 2.** Pérdida de entrenamiento y de validación por época de la red (semilla representante). La de validación se aplana cerca de 0,517; la de entrenamiento sigue bajando.

![Pérdida de entrenamiento y de validación por época de la red (semilla representante).]({{ "/assets/images/trabajo2-figura-02.png" | relative_url }})

**Figura 3.** Curvas ROC en prueba de la red y la regresión logística. Casi se superponen, es decir, discriminan igual.

![Curvas ROC en prueba de la red y la regresión logística.]({{ "/assets/images/trabajo2-figura-03.png" | relative_url }})

**Figura 4.** Curvas de KS en prueba. La red queda un poco por encima en la zona central (máximo 0,251 frente a 0,243).

![Curvas de KS en prueba.]({{ "/assets/images/trabajo2-figura-04.png" | relative_url }})

**Figura 5.** Curva de calibración en prueba: probabilidad predicha frente a tasa observada de malos por deciles. Ambos modelos subestiman el riesgo por el aumento de la tasa de incumplimiento en el tiempo.

![Curva de calibración en prueba: probabilidad predicha frente a tasa observada de malos por deciles.]({{ "/assets/images/trabajo2-figura-05.png" | relative_url }})

**Figura 6.** Distribución del puntaje de la scorecard para buenos y malos. Los malos se concentran en puntajes más bajos, pero las distribuciones se solapan mucho, como anticipa el AUC de 0,67.

![Distribución del puntaje de la scorecard para buenos y malos.]({{ "/assets/images/trabajo2-figura-06.png" | relative_url }})

**Figura 7.** Puntos que aporta cada variable continua a la scorecard de la red (dependencia parcial). Las curvas van en el sentido esperado para el riesgo.

![Puntos que aporta cada variable continua a la scorecard de la red (dependencia parcial).]({{ "/assets/images/trabajo2-figura-07.png" | relative_url }})

**Figura 8.** Importancia por permutación (caída del AUC al barajar cada variable). Plazo, ingreso anual y uso del crédito rotativo son las que más aportan en ambos modelos.

![Importancia por permutación (caída del AUC al barajar cada variable).]({{ "/assets/images/trabajo2-figura-08.png" | relative_url }})

## Parte 2: pérdida dado incumplimiento (LGD) y pérdida esperada

### 6.1 Variable objetivo

Para los créditos incumplidos cuya cobranza ya terminó, la LGD es la fracción del monto desembolsado que no se recuperó:

$$\mathrm{LGD} = \operatorname{recortar}_{[0,1]}\!\left(1 - \frac{P + \max(R - C,\,0)}{D}\right) \tag{30}$$

donde D = `funded_amnt`, P = `total_rec_prncp`, R = recoveries y C = `collection_recovery_fee`. Cada campo se justifica por su definición en el diccionario (véase la Tabla 1): D es la exposición comprometida y actúa como denominador y como EAD; P es el capital ya recuperado por pagos regulares; R es lo cobrado después del castigo, y C es el costo de ese cobro, que se resta para obtener la recuperación neta.

**¿Qué incumplidos tienen LGD observable?** La Tabla 8 muestra que los créditos en Default y en Late (31-120 days), malos para la PD, no registran ninguna recuperación posterior al castigo (0.0 % y 0.0 % con `recoveries > 0`, frente a 53.5 % de los Charged Off). Su cobranza no ha ocurrido, así que calcular su LGD con la Ecuación 30 la sobreestimaría. La LGD se observa solo en Charged Off y en su variante de política. Esto deja sin LGD observable al 38.6 % de los incumplidos de prueba.

**Tabla 8.** Incumplidos por estado y partición, y evidencia de recuperación

| Estado                                          | Entren. | Valid. | Prueba | Con recuperaciones | Capital pagado / desembolso | LGD observable |
|-----------------------------------------------------|-------------|------------|------------|------------------------|---------------------------------|--------------------|
| Charged Off                                         | 13 658      | 14 836     | 16 754     | 53.5 %                 | 0.251                           | Sí                 |
| Default                                             | 37          | 182        | 1 000      | 0.0 %                  | 0.254                           | No                 |
| Does not meet the credit policy. Status:Charged Off | 761         | 0          | 0          | 64.4 %                 | 0.324                           | Sí                 |
| Late (31-120 days)                                  | 273         | 1 780      | 9 538      | 0.0 %                  | 0.267                           | No                 |

*Nota.* Fuente: `lgd_estados_por_particion.csv` y `lgd_recuperaciones_por_estado.csv` (Parte 2).

La Tabla 9 y la Figura 9 describen la LGD observada. Con la definición elegida la distribución es unimodal y asimétrica, con mediana 0.741 y casi sin masa en los extremos: solo el 0.6 % vale 0.99 o más. Si la LGD se midiera sobre el saldo al momento del castigo, la mediana sería 0.981 y el 49.7 % de los créditos perdería prácticamente todo el saldo. La forma de la distribución depende, por tanto, de la definición.

**Tabla 9.** Distribución de la LGD observada según su definición

| Definición                           | Media | Desv. est. | P10 | Mediana | P90 | ≤ 0.01 | ≥ 0.99 |
|------------------------------------------|-----------|----------------|---------|-------------|---------|------------|------------|
| LGD sobre desembolso (objetivo)          | 0.696     | 0.202          | 0.400   | 0.741       | 0.921   | 0.1 %      | 0.6 %      |
| LGD sobre saldo al castigo (alternativa) | 0.930     | 0.098          | 0.850   | 0.981       | 1.000   | 0.1 %      | 49.7 %     |

*Nota.* Créditos con pérdida definitiva de todas las particiones (n = 46 009). Fuente: `lgd_distribucion.json`.

**Figura 9.** Distribución de la LGD observada con las dos definiciones

![Distribución de la LGD observada con las dos definiciones]({{ "/assets/images/trabajo2-figura-09.png" | relative_url }})

*Nota.* Elaboración propia con los créditos con pérdida definitiva.

**Limitaciones.** (a) La LGD es contable: no descuenta los flujos al costo de capital ni incluye costos internos. (b) El denominador es el monto original, de modo que quien pagó mucho capital antes de incumplir tiene LGD baja. (c) Hay censura: las recuperaciones posteriores a la fecha de corte no se observan, y los castigos recientes son incumplimientos tempranos con poco capital pagado. La Figura 10 lo muestra: la LGD media es estable cerca de 0.59 hasta 2012, pero sube a 0.79 en 2014 y a 0.92 en 2015. Esa deriva condiciona toda la evaluación de la sección 6.4.

**Figura 10.** LGD media observada por año de originación

![LGD media observada por año de originación]({{ "/assets/images/trabajo2-figura-10.png" | relative_url }})

*Nota.* n = número de créditos con pérdida definitiva por año. Elaboración propia.

### 6.2 Modelos de referencia

Se ajustaron tres referencias de baja complejidad con el mismo preprocesamiento y las mismas particiones: la media de entrenamiento (¿aprende algo el modelo?); una regresión lineal con penalización L2 (Ridge), con α elegido entre 6 valores por RMSE de validación y predicciones recortadas a \[0, 1\], y un logit fraccional, con L2 elegido entre 5 valores. El logit fraccional es la red sin capas ocultas, así que separa el aporte del enlace logístico del aporte de las capas ocultas.

### 6.3 Red neuronal

**Activación de salida y pérdida.** La LGD es continua y acotada en \[0, 1\]; una salida sigmoide garantiza predicciones dentro de ese soporte, a diferencia de la salida lineal. La pérdida es la BCE, interpretada como cuasi-verosimilitud Bernoulli (sección 4.3): solo exige especificar bien la media condicional, no supone normalidad ni varianza constante, y su gradiente en el logit no se anula al saturarse la salida. La red reutiliza la implementación en NumPy de la Parte 1; con BCE el entrenamiento es idéntico, lo cual verifica una prueba unitaria.

**Búsqueda.** Se evaluaron 30 configuraciones con búsqueda aleatoria en el mismo espacio que la Parte 1, seleccionando por RMSE de validación (11.4 s; Figura 11). La mejor tiene 3 capas ocultas de 128 neuronas `leaky_relu`, dropout 0.2, L2 = 1.31e-03, adam con tasa 2.43e-03 y lotes de 512, para 39 297 parámetros. La Figura 12 muestra que la pérdida de validación toca su mínimo en pocas épocas: con 30 semillas, la mediana de la mejor época fue 5.5 y 5 semillas se detuvieron en la primera. Como la LGD de validación es más alta que la de entrenamiento, la parada temprana favorece los modelos menos ajustados a entrenamiento.

**Figura 11.** RMSE de validación de las configuraciones de la búsqueda aleatoria (LGD)

![RMSE de validación de las configuraciones de la búsqueda aleatoria (LGD)]({{ "/assets/images/trabajo2-figura-11.png" | relative_url }})

*Nota.* El color indica el logaritmo de la tasa de aprendizaje. Elaboración propia.

**Figura 12.** Curva de aprendizaje de la red de LGD (semilla representante)

![Curva de aprendizaje de la red de LGD (semilla representante)]({{ "/assets/images/trabajo2-figura-12.png" | relative_url }})

*Nota.* La línea punteada marca la época cuyos pesos se restauran. Elaboración propia.

### 6.4 Evaluación

La Tabla 10 resume el error de cada modelo. La red mejora a las tres referencias en validación y en prueba: su RMSE de prueba es 0.224 (mejor semilla 0.199, peor 0.233), frente a 0.240 de la regresión lineal. La regresión lineal y el logit fraccional son prácticamente indistinguibles. La desviación estándar entre semillas es 5.4 veces mayor en prueba que en validación (Figura 13): pequeñas diferencias en el nivel medio predicho se amplifican cuando la LGD de prueba se ha desplazado.

**Tabla 10.** Error de los modelos de LGD

| Modelo                 | Parámetros | Configuraciones | MAE prueba  | RMSE prueba | RMSE validación |
|----------------------------|----------------|---------------------|-----------------|-----------------|---------------------|
| Media constante            | 1              | —                   | 0.2212          | 0.2439          | 0.1817              |
| Regresión lineal (Ridge)   | 48             | 6                   | 0.2168          | 0.2399          | 0.1666              |
| Logit fraccional           | 48             | 5                   | 0.2170          | 0.2403          | 0.1668              |
| Red neuronal (30 semillas) | 39 297         | 30                  | 0.2005 ± 0.0071 | 0.2244 ± 0.0069 | 0.1620 ± 0.0013     |

*Nota.* Red: media ± desviación estándar sobre semillas. Fuente: `comparacion_modelos.csv`, `referencias_resultado.json` y `semillas_resumen.csv` (Parte 2).

**Figura 13.** MAE y RMSE de prueba de la red en sus 30 semillas frente a las referencias

![MAE y RMSE de prueba de la red en sus 30 semillas frente a las referencias]({{ "/assets/images/trabajo2-figura-13.png" | relative_url }})

*Nota.* Cada punto es una semilla; las líneas son los modelos de referencia. Elaboración propia.

**Distribución de las predicciones.** La Tabla 11 y la Figura 14 comparan las distribuciones. Todos los modelos predicen una distribución desplazada y mucho más estrecha que la observada: la media observada en prueba es 0.812, mientras la media predicha por la red es 0.623, cercana a la LGD de entrenamiento (0.598). El estadístico KS de dos muestras es de al menos 0.77 en los tres modelos. La Figura 15 muestra que, aun así, el ordenamiento se conserva: la LGD observada crece con el decil de predicción, pero toda la curva está por encima de la diagonal.

**Tabla 11.** Distribución de la LGD predicha frente a la observada (prueba)

| Serie        | Media | Desv. est. | P5 | Mediana | P95 | KS (2 muestras) | Wasserstein-1 |
|------------------|-----------|----------------|--------|-------------|---------|---------------------|-------------------|
| Observada        | 0.812     | 0.117          | 0.607  | 0.823       | 0.970   | —                   | —                 |
| Regresión lineal | 0.600     | 0.068          | 0.509  | 0.579       | 0.710   | 0.776               | 0.214             |
| Logit fraccional | 0.600     | 0.070          | 0.503  | 0.580       | 0.710   | 0.776               | 0.214             |
| Red neuronal     | 0.623     | 0.068          | 0.524  | 0.609       | 0.718   | 0.775               | 0.192             |

*Nota.* Red: semilla representante. Fuente: `distribucion_predicciones.json` (Parte 2).

**Figura 14.** Distribución de la LGD observada y predicha en la partición de prueba

![Distribución de la LGD observada y predicha en la partición de prueba]({{ "/assets/images/trabajo2-figura-14.png" | relative_url }})

*Nota.* Izquierda: densidades; derecha: distribuciones acumuladas empíricas. Elaboración propia.

**Figura 15.** Calibración de la LGD por deciles de predicción

![Calibración de la LGD por deciles de predicción]({{ "/assets/images/trabajo2-figura-15.png" | relative_url }})

*Nota.* Media observada frente a media predicha en diez grupos de igual tamaño; la diagonal es la calibración perfecta. Elaboración propia.

**Ablación de la función de pérdida.** Con la misma arquitectura, los mismos hiperparámetros y las mismas 30 semillas se entrenó la red con BCE y con MSE (Tabla 12 y Figura 16). Las diferencias no son significativas (valores p de la prueba t pareada de 0.35 y 0.38). La BCE se mantiene por su justificación teórica, no porque prediga mejor en estos datos.

**Tabla 12.** Ablación de la función de pérdida (misma red y semillas)

| Métrica | BCE         | MSE         | Semillas donde BCE gana | p (t pareada) | p (Wilcoxon) |
|-------------|-----------------|-----------------|-----------------------------|-------------------|------------------|
| MAE prueba  | 0.2005 ± 0.0071 | 0.1994 ± 0.0069 | 15/30                       | 0.35              | 0.58             |
| RMSE prueba | 0.2244 ± 0.0069 | 0.2234 ± 0.0069 | 12/30                       | 0.38              | 0.57             |

*Nota.* Fuente: `ablacion_perdida_resumen.json` (Parte 2).

**Figura 16.** MAE y RMSE de prueba con pérdida BCE y MSE

![MAE y RMSE de prueba con pérdida BCE y MSE]({{ "/assets/images/trabajo2-figura-16.png" | relative_url }})

*Nota.* Diagramas de caja sobre las mismas semillas. Elaboración propia.

### 6.5 Pérdida esperada y exposición al incumplimiento

$$E[L_i] = \mathrm{PD}_i \cdot \mathrm{LGD}_i \cdot \mathrm{EAD}_i, \qquad \mathrm{EAD}_i = \mathrm{funded\_amnt}_i \tag{31}$$

La EAD es el monto desembolsado: en el caso de uso la decisión se toma al originar, cuando el saldo al incumplir no existe, y la LGD está definida sobre el mismo monto, así que LGD · EAD es la pérdida en dólares. Su limitación es que sobreestima la exposición de quien amortiza antes de incumplir. La PD proviene de los modelos guardados de la Parte 1 y la LGD de los de la Parte 2; se verificó que ambos usan los mismos créditos, particiones y estadísticas de preprocesamiento. La pérdida realizada solo se puede medir en créditos con desenlace definitivo: se excluyen 10 538 créditos de prueba en estado Late o Default. La Tabla 13 compara tres combinaciones con la pérdida realizada de 206.9 millones de USD.

**Tabla 13.** Pérdida esperada frente a pérdida realizada en la partición de prueba

| Combinación                        | E\[L\] total | E\[L\] / realizada | Error absoluto medio por crédito (USD) |
|----------------------------------------|------------------|------------------------|--------------------------------------------|
| PD logística × LGD lineal (referencia) | 172.8 millones   | 0.835                  | 3 117                                      |
| PD red × LGD red                       | 187.0 millones   | 0.904                  | 3 196                                      |
| PD red × LGD constante                 | 171.9 millones   | 0.831                  | 3 139                                      |

*Nota.* 94 451 créditos con desenlace definitivo. Fuente: `perdida_esperada_resumen.json` (Parte 2).

Todas las combinaciones subestiman la pérdida. El diagnóstico separa las dos fuentes de error. La PD media predicha por la red en los créditos evaluados es 0.190, frente a una tasa observada de 0.177: la PD está razonablemente calibrada en este subconjunto. La LGD media predicha es 0.623, frente a 0.812 observada. La subestimación viene, por tanto, de la LGD y de su deriva temporal. La combinación de redes es la que más se acerca a la pérdida realizada porque su LGD predicha es la más alta. Por deciles de PD (Figura 17), la pérdida esperada de la red sigue el ordenamiento de la realizada; la subestima en los deciles 1, 2, 3, 4, 5, 6, 7 y 8; la sobreestima en el decil 10; y se aproxima a ella (±5 %) en el decil 9.

**Figura 17.** Pérdida esperada y realizada por decil de PD en la partición de prueba

![Pérdida esperada y realizada por decil de PD en la partición de prueba]({{ "/assets/images/trabajo2-figura-17.png" | relative_url }})

*Nota.* Créditos con desenlace definitivo; suma por decil. Elaboración propia.

## 7. Comparación justa: presupuesto y complejidad

La Tabla 14 declara, para cada familia de modelos, cuántas configuraciones se entrenaron, el tiempo de cómputo y el número de parámetros entrenables. Las redes recibieron un presupuesto de búsqueda varias veces mayor que las referencias, y sus ventajas deben leerse con esa aclaración.

**Tabla 14.** Presupuesto de búsqueda, tiempo de cómputo y complejidad

| Tarea | Modelo          | Configuraciones | Búsqueda (s) | Corridas finales (s) | Parámetros |
|-----------|---------------------|---------------------|------------------|--------------------------|----------------|
| PD        | Regresión logística | 7                   | 2.6              | —                        | 48             |
| PD        | Red neuronal        | 30                  | 207.8            | 186.4 (30 sem.)          | 6 273          |
| LGD       | Regresión lineal    | 6                   | 0.02             | —                        | 48             |
| LGD       | Logit fraccional    | 5                   | 0.40             | —                        | 48             |
| LGD       | Red neuronal        | 30                  | 11.4             | 47.9 (30 sem.)           | 39 297         |

*Nota.* Tiempos en un computador personal con CPU. Fuente: `compute_budget.json` (Parte 1) y `presupuesto_computo.json` (Parte 2).

## 8. Discusión

### 8.1 ¿Qué aportó la red neuronal?

**En la PD, prácticamente nada.** La mejora media de AUC (0.0005) es menor que la variabilidad entre semillas, la peor semilla queda por debajo de la regresión logística y la calibración es igual de deficiente en prueba. A cambio, la red usa 6 273 parámetros frente a 48, 80 veces más tiempo de búsqueda y una scorecard solo aproximadamente aditiva. Con variables de solicitud y un número moderado de predictores, las relaciones son casi monótonas y la regresión logística las captura; el resultado es coherente con la literatura sobre datos tabulares (Grinsztajn et al., 2022; Shwartz-Ziv y Armon, 2022).

**En la LGD, una mejora real pero frágil.** La red reduce el RMSE de prueba de 0.240 a 0.224 y también mejora en validación (0.162 frente a 0.167). Como el logit fraccional no mejora a la regresión lineal, la ganancia proviene de las capas ocultas y no del enlace logístico. Sin embargo, el error de todos los modelos está dominado por la deriva de la LGD, la variabilidad entre semillas en prueba es grande (0.0069) y la red es menos interpretable. Para un banco, la decisión más importante no es el modelo sino recalibrar la LGD con castigos recientes.

### 8.2 Aprendizajes sobre el problema

- La partición temporal revela una deriva fuerte: la tasa de malos sube de 16.3 % en entrenamiento a 26.0 % en prueba y la LGD media de 0.598 a 0.812. Una partición aleatoria la habría ocultado.

- Excluir Current, como exige el enunciado, sesga las cohortes recientes hacia el incumplimiento temprano; esto afecta más a la calibración que a la discriminación.

- La definición de la LGD cambia su distribución: sobre el desembolso es unimodal (mediana 0.741); sobre el saldo al castigo, la mitad de los créditos lo pierde casi todo.

- El 38.6 % de los incumplidos de prueba (Late y Default) no tiene LGD observable porque su cobranza no ha terminado.

- La elección entre BCE y MSE para la LGD no cambió el desempeño; se justifica por la naturaleza del objetivo.

- Una referencia mal entrenada infla la ventaja de la red: hay que verificar la convergencia de todos los modelos, no solo de la red (hallazgo H5).

- La verificación de ingresos se asocia a **más** riesgo, contra la intuición; las asociaciones marginales no son efectos causales.

- La scorecard de la red es una aproximación aditiva con un error medio de 5.7 puntos; la de la regresión logística es casi exacta.

## 9. Reproducibilidad y ejecución en vivo

El [repositorio](https://github.com/jucifuenteso/Redes-neuronales-yalgoritmos-bioinspirados) contiene el código, las configuraciones, los datos procesados, los modelos entrenados, las tablas y las figuras. Cada parte se instala con versiones fijas (`Parte_1/requirements.txt`; la Parte 2 reutiliza el mismo entorno) y cada experimento se lanza con un solo comando. Todos los parámetros se cambian desde la línea de comandos sin editar el código, y la configuración efectiva se imprime antes de entrenar.

- Parte 1, demostración en menos de dos minutos: `python -m pdmodel all --config configs/demo.yaml`

- Parte 1, corrida completa: `python -m pdmodel all --config configs/default.yaml`

- Parte 2, demostración (incluye la Parte 1 en modo demostración): `python -m lgdmodel todo --config configs/demo.yaml`

- Parte 2, corrida completa: `python -m lgdmodel todo`

- Modificación en vivo, por ejemplo: `--set scorecard.pdo=40`, `--set final.sobreescribir.hidden=[64,32]`, `--set red.perdida=mse`

- Regenerar las figuras sin reentrenar: `python -m lgdmodel figuras`; regenerar este documento: `python reporte/construir_reporte.py`

Las semillas están fijadas: la semilla global es 42 y las corridas finales usan las semillas 1042 a 1071. La Parte 2 verifica automáticamente que sus particiones y su preprocesamiento coinciden con los de la Parte 1, y se detiene si no es así.

## 10. Cacería de la alucinación

La Tabla 15 resume nueve errores reales generados por la IA durante el desarrollo, en cuatro categorías. La primera versión del código, que contiene H1–H4, H7, H8 y H9, se conserva en el commit `639ea05` del repositorio (`git show 639ea05`), de modo que la evidencia es reproducible.

**Tabla 15.** Resumen de los hallazgos de la cacería de la alucinación

|     | Categoría        | Hallazgo                                                                   |
|-----|----------------------|--------------------------------------------------------------------------------|
| H1  | Código               | Los cambios de arquitectura con `--skip-search --set` se ignoraban en silencio.  |
| H2  | Código               | El modo demostración sobrescribía los parámetros pasados con `--set`.            |
| H3  | Matemáticas          | El estadístico KS se calculaba mal cuando había empates.                       |
| H4  | Datos del mundo real | Explicación falsa del sesgo de la pérdida esperada (créditos Current).         |
| H5  | Conceptos            | Una referencia sin converger favorecía a la red en la comparación.             |
| H6  | Código               | Variable sin renombrar que habría detenido todos los comandos.                 |
| H7  | Datos del mundo real | Afirmación sin respaldo de que la partición era «la misma de la Parte 1».      |
| H8  | Conceptos            | «La LGD tiene forma de U, con masa en 0 y en 1», usado para justificar la BCE. |
| H9  | Datos del mundo real | El estado Default se trataba como pérdida definitiva.                          |

*Nota.* Cuatro categorías cubiertas: código, matemáticas, datos del mundo real y conceptos.

### H1 · Código: cambios en vivo ignorados en silencio

1. **Contexto:** el error estaba en la primera versión de la Parte 2, generada de una sola vez a partir del enunciado y antes de que existiera la Parte 1. Se encontró después, cuando se le pidió a la IA revisar críticamente su propio trabajo.

2. **Respuesta de la IA:** el README afirmaba que `python run.py lgd --skip-search --set lgd.mlp.hidden=[128,64]` … cambia la arquitectura sin editar el código.

3. **Sospecha:** al revisar el código, la función cargaba `models/lgd_best_hp.json` si existía, antes de leer la configuración.

4. **Evidencia (experimento):** se pidió `hidden=[7]` y `activation=tanh`; el modelo entrenado usó `hidden=[16]` y `elu`, los valores del archivo guardado.

5. **Corrección:** final.sobreescribir se combina clave por clave con la mejor configuración, la configuración efectiva se imprime y se guarda, y una clave mal escrita produce error. Dos pruebas unitarias lo cubren.

6. **Lección:** después de cada modificación por línea de comandos, verificar la configuración *efectiva*. En la sustentación, la predicción del equipo no habría coincidido con lo ejecutado.

### H2 · Código: el modo demostración pisaba los parámetros

1. **Cómo apareció:** también en la primera versión. La revisión crítica posterior, hecha con experimentos y no solo leyendo el código, lo identificó.

2. **Respuesta:** `python run.py lgd --demo --set …` “cambia parámetros sin editar código”.

3. **Sospecha:** la función que activa la demostración se aplicaba después de las sobrescrituras.

4. **Evidencia:** con `--demo --set lgd.mlp.epochs=50 --set n_seeds=10` quedaron 8 épocas y 3 semillas.

5. **Corrección:** como en la Parte 1, la demostración es un archivo de configuración propio y los `--set` se aplican después de leerlo. Hay una prueba unitaria.

6. **Lección:** probar juntas las combinaciones de opciones que se usarán en vivo.

### H3 · Matemáticas: KS mal calculado con empates

1. **Origen y detección:** la función venía de la primera versión generada. Al pedir la revisión de posibles alucinaciones, las pruebas con experimentos mostraron el fallo.

2. **Respuesta:** una función `ks()` que ordenaba con `argsort` y tomaba el máximo de la diferencia de acumuladas sobre *filas*, no sobre umbrales distintos.

3. **Sospecha:** con puntajes repetidos, el orden dentro de un empate es arbitrario.

4. **Evidencia:** con `y = [0, 1]` y `p = [0.5, 0.5]` la función devolvía KS = 1.0, cuando el valor correcto es 0; con puntajes redondeados daba 0.2301, frente a 0.2171 de `scipy.stats.ks_2samp`.

5. **Corrección:** la Parte 2 ya no implementa ese KS; la Parte 1 usa `ks_score`, que evalúa un valor por empate y cuya prueba lo contrasta con la curva ROC de scikit-learn.

6. **Lección:** probar cada métrica con empates y contra una implementación de referencia; las scorecards producen puntajes enteros con muchos empates.

### H4 · Datos del mundo real: explicación falsa de un sesgo

1. **Contexto de la revisión:** durante la revisión crítica de la primera versión se cuestionó el resumen que la IA había escrito sobre el sesgo de la pérdida esperada.

2. **Respuesta:** “Sesgo por censura: en los créditos recientes los 'Current' (que casi siempre terminan pagando) y los 'Late (31-120 days)' quedan fuera, así que la pérdida realizada observable está sobreestimada…”.

3. **Sospecha:** la codificación del enunciado ya excluye Current de todo el entrenamiento y la evaluación.

4. **Evidencia:** el conjunto procesado no contiene ningún crédito Current. Con datos reales, el diagnóstico mostró que en los créditos evaluados la PD está casi calibrada y la brecha viene de la LGD (sección 6.5).

5. **Corrección:** el resumen ya no afirma un mecanismo: reporta un diagnóstico que separa PD y LGD con datos.

6. **Lección:** antes de explicar un sesgo, comprobar qué filas entran realmente en cada cálculo.

### H5 · Conceptos: una referencia sin converger favorecía a la red

1. **Contexto de la reconstrucción:** a diferencia de los anteriores, este error no estaba en la primera versión: apareció al rehacer la Parte 2 sobre la Parte 1 con las correcciones previas, y se detectó durante esa reconstrucción.

2. **Respuesta:** el logit fraccional se entrenaba como la red: Adam, 15 épocas y lotes de 1024.

3. **Sospecha:** en la demostración el logit fraccional (un GLM) daba RMSE 0.2106, casi igual a la media constante (0.2116), mientras la regresión lineal daba 0.1849.

4. **Evidencia:** con unos 1 700 créditos y lotes de 1024 había unos 2 pasos por época y la mejor época era la última. Con 300 épocas el mismo modelo llegó a 0.1849.

5. **Corrección:** el logit fraccional se resuelve hasta convergencia con L-BFGS; una prueba verifica que, con objetivo binario, coincide con la regresión logística de scikit-learn. La búsqueda y las semillas avisan cuando la mejor época es la última.

6. **Lección:** en una comparación justa hay que verificar la convergencia de *cada* modelo, no solo de la red.

### H6 · Código: variable sin renombrar

1. **Contexto de mantenimiento:** se pidió una mejora de legibilidad sobre el código ya generado, y el renombrado automático de variables fue lo que introdujo el error.

2. **Respuesta:** renombrado masivo de variables mediante un script de reemplazos.

3. **Sospecha:** revisión con búsqueda de texto de los nombres antiguos tras el reemplazo.

4. **Evidencia:** quedó `print(f"… {name} …")` cuando la variable ya se llamaba `step_name`, lo que habría producido un `NameError` en todos los comandos.

5. **Corrección:** se corrigió y se ejecutó el flujo completo y las pruebas.

6. **Lección:** tras un cambio automático, ejecutar el flujo completo; leer el diff no basta.

### H7 · Datos del mundo real: afirmación sin respaldo sobre la partición

1. **Contexto:** el comentario se escribió en la primera versión, cuando la Parte 1 aún no existía. La dependencia salió a la luz al preguntar a la IA si la Parte 2 necesitaba algo de la Parte 1; su primera respuesta fue incompleta y solo al insistir incorporó la partición.

2. **Respuesta:** comentario en la configuración: “Partición temporal por fecha de originación (`issue_d`); la misma de la Parte 1.”

3. **Sospecha:** en ese momento la Parte 1 no existía.

4. **Evidencia:** la Parte 1 usa `val_end: 2013-12-31`; la versión de la IA usaba 2013-06-30.

5. **Corrección:** la Parte 2 lee la partición de la configuración de la Parte 1 y la verifica contra su `data_summary.json`; la pérdida esperada se detiene si no coincide. Hay una prueba unitaria.

6. **Lección:** la consistencia entre módulos debe garantizarse con código y pruebas, no con un comentario.

### H8 · Conceptos: «la LGD tiene forma de U»

1. **Origen:** la afirmación venía de la primera versión. La revisión crítica posterior la dejó como pendiente de verificar con datos reales.

2. **Respuesta:** “Distribución en forma de U / masa en los extremos. Una parte de las LGD queda en ≈1 (nada recuperado) y otra cerca de 0” y, en el README, la justificación de la BCE “por ser la LGD un objetivo en \[0,1\] con masa en los extremos”.

3. **Sospecha:** con la LGD sobre el monto desembolsado, que descuenta el capital pagado antes del castigo, una LGD ≈ 1 exige no haber pagado nada y una LGD ≈ 0 es casi imposible.

4. **Evidencia (datos reales):** solo el 0.6 % de las LGD vale 0.99 o más y el 0.1 % vale 0.01 o menos; la mediana es 0.741 (Tabla 9). El hecho estilizado sí se parece más a la LGD sobre el saldo al castigo, donde el 49.7 % vale 0.99 o más.

5. **Corrección:** la BCE se justifica por el soporte acotado y la cuasi-verosimilitud, y la ablación mostró que BCE y MSE no difieren significativamente en estos datos.

6. **Lección:** verificar los hechos estilizados de la literatura con la definición y los datos propios antes de usarlos como argumento. Es el más sutil de los hallazgos: suena correcto y no produce ningún error visible.

### H9 · Datos del mundo real: Default no es pérdida definitiva

1. **Pista inicial:** la revisión crítica de la primera versión marcó este caso como pendiente de verificar con los datos reales; la lista de estados venía de esa versión inicial.

2. **Respuesta:** `LOAN_STATUSES_WITH_FINAL_LOSS` = {"Charged Off", "Default", "Does not meet the credit policy. Status:Charged Off"}.

3. **Sospecha:** Default es un estado de mora prolongada; si el crédito aún no ha sido castigado, su cobranza no ha empezado.

4. **Evidencia (datos reales):** ninguno de los 1 219 créditos en Default registra recuperaciones posteriores al castigo, frente al 53.5 % de los Charged Off (Tabla 8). Incluirlos habría calculado su LGD sin recuperaciones, sobreestimándola.

5. **Corrección:** la lista de estados con pérdida definitiva excluye Default y es configurable; el comando describir produce la evidencia por estado.

6. **Lección:** contrastar las definiciones del negocio con los propios datos.

## 11. Limitaciones y trabajo futuro

- La partición temporal está afectada por la censura de las cohortes recientes; una evaluación con datos posteriores a 2015 permitiría separar la deriva real del sesgo de selección.

- La LGD es contable, nominal y medida sobre el monto desembolsado; un banco usaría flujos descontados y, en seguimiento, la exposición al momento del incumplimiento.

- Se comparó solo con modelos lineales; modelos de árboles potenciados serían una referencia más exigente para datos tabulares (Grinsztajn et al., 2022).

- Las PD y LGD de prueba requieren recalibración antes de usarse para provisionar.

## Referencias

- Bergstra, J., y Bengio, Y. (2012). Random search for hyper-parameter optimization. *Journal of Machine Learning Research, 13*, 281–305.

- Breiman, L. (2001). Random forests. *Machine Learning, 45*(1), 5–32. [https://doi.org/10.1023/A:1010933404324](https://doi.org/10.1023/A:1010933404324)

- Brier, G. W. (1950). Verification of forecasts expressed in terms of probability. *Monthly Weather Review, 78*(1), 1–3. [https://doi.org/10.1175/1520-0493(1950)078\<0001:VOFEIT\>2.0.CO;2](https://doi.org/10.1175/1520-0493%281950%29078%3C0001:VOFEIT%3E2.0.CO;2)

- Fisher, A., Rudin, C., y Dominici, F. (2019). All models are wrong, but many are useful: Learning a variable's importance by studying an entire class of prediction models simultaneously. *Journal of Machine Learning Research, 20*(177), 1–81.

- Friedman, J. H. (2001). Greedy function approximation: A gradient boosting machine. *The Annals of Statistics, 29*(5), 1189–1232. [https://doi.org/10.1214/aos/1013203451](https://doi.org/10.1214/aos/1013203451)

- Glorot, X., y Bengio, Y. (2010). Understanding the difficulty of training deep feedforward neural networks. En *Proceedings of the Thirteenth International Conference on Artificial Intelligence and Statistics* (pp. 249–256). PMLR.

- Gourieroux, C., Monfort, A., y Trognon, A. (1984). Pseudo maximum likelihood methods: Theory. *Econometrica, 52*(3), 681–700. [https://doi.org/10.2307/1913471](https://doi.org/10.2307/1913471)

- Grinsztajn, L., Oyallon, E., y Varoquaux, G. (2022). Why do tree-based models still outperform deep learning on typical tabular data? En *Advances in Neural Information Processing Systems 35* (Datasets and Benchmarks Track).

- Hanley, J. A., y McNeil, B. J. (1982). The meaning and use of the area under a receiver operating characteristic (ROC) curve. *Radiology, 143*(1), 29–36. [https://doi.org/10.1148/radiology.143.1.7063747](https://doi.org/10.1148/radiology.143.1.7063747)

- He, K., Zhang, X., Ren, S., y Sun, J. (2015). Delving deep into rectifiers: Surpassing human-level performance on ImageNet classification. En *Proceedings of the IEEE International Conference on Computer Vision* (pp. 1026–1034). [https://doi.org/10.1109/ICCV.2015.123](https://doi.org/10.1109/ICCV.2015.123)

- Kingma, D. P., y Ba, J. (2015). Adam: A method for stochastic optimization. En *3rd International Conference on Learning Representations (ICLR)*. [https://arxiv.org/abs/1412.6980](https://arxiv.org/abs/1412.6980)

- Liu, D. C., y Nocedal, J. (1989). On the limited memory BFGS method for large scale optimization. *Mathematical Programming, 45*(1–3), 503–528. [https://doi.org/10.1007/BF01589116](https://doi.org/10.1007/BF01589116)

- Loshchilov, I., y Hutter, F. (2019). Decoupled weight decay regularization. En *7th International Conference on Learning Representations (ICLR)*. [https://arxiv.org/abs/1711.05101](https://arxiv.org/abs/1711.05101)

- Massey, F. J., Jr. (1951). The Kolmogorov-Smirnov test for goodness of fit. *Journal of the American Statistical Association, 46*(253), 68–78. [https://doi.org/10.1080/01621459.1951.10500769](https://doi.org/10.1080/01621459.1951.10500769)

- Papke, L. E., y Wooldridge, J. M. (1996). Econometric methods for fractional response variables with an application to 401(k) plan participation rates. *Journal of Applied Econometrics, 11*(6), 619–632. [https://doi.org/10.1002/(SICI)1099-1255(199611)11:6\<619::AID-JAE418\>3.0.CO;2-1](https://doi.org/10.1002/%28SICI%291099-1255%28199611%2911:6%3C619::AID-JAE418%3E3.0.CO;2-1)

- Pedregosa, F., Varoquaux, G., Gramfort, A., Michel, V., Thirion, B., Grisel, O., Blondel, M., Prettenhofer, P., Weiss, R., Dubourg, V., Vanderplas, J., Passos, A., Cournapeau, D., Brucher, M., Perrot, M., y Duchesnay, É. (2011). Scikit-learn: Machine learning in Python. *Journal of Machine Learning Research, 12*, 2825–2830.

- Ranadeep. (s. f.). *Credit risk analysis* \[Conjunto de datos\]. Kaggle. Recuperado el 30 de octubre de 2026, de [https://www.kaggle.com/datasets/ranadeep/credit-risk-dataset](https://www.kaggle.com/datasets/ranadeep/credit-risk-dataset)

- Rumelhart, D. E., Hinton, G. E., y Williams, R. J. (1986). Learning representations by back-propagating errors. *Nature, 323*(6088), 533–536. [https://doi.org/10.1038/323533a0](https://doi.org/10.1038/323533a0)

- Shwartz-Ziv, R., y Armon, A. (2022). Tabular data: Deep learning is not all you need. *Information Fusion, 81*, 84–90. [https://doi.org/10.1016/j.inffus.2021.11.011](https://doi.org/10.1016/j.inffus.2021.11.011)

- Siddiqi, N. (2006). *Credit risk scorecards: Developing and implementing intelligent credit scoring*. John Wiley & Sons.

- Srivastava, N., Hinton, G., Krizhevsky, A., Sutskever, I., y Salakhutdinov, R. (2014). Dropout: A simple way to prevent neural networks from overfitting. *Journal of Machine Learning Research, 15*(56), 1929–1958.

- Virtanen, P., Gommers, R., Oliphant, T. E., Haberland, M., Reddy, T., Cournapeau, D., Burovski, E., Peterson, P., Weckesser, W., Bright, J., van der Walt, S. J., Brett, M., Wilson, J., Millman, K. J., Mayorov, N., Nelson, A. R. J., Jones, E., Kern, R., Larson, E., ... SciPy 1.0 Contributors. (2020). SciPy 1.0: Fundamental algorithms for scientific computing in Python. *Nature Methods, 17*, 261–272. [https://doi.org/10.1038/s41592-019-0686-2](https://doi.org/10.1038/s41592-019-0686-2)
