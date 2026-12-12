# Finanzas cuantitativas

> Los modelos de las finanzas y la infraestructura que los hace funcionar: datos de mercado y su limpieza, Markowitz, CAPM y factores, Black-Scholes y el cálculo estocástico, Monte Carlo, GARCH, cointegración y tasas, con QuantLib, cálculo en paralelo y en GPU, motores de valoración e investigación reproducible que llega a producción.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/finanzas-cuantitativas/

---

# Tabla de contenido

*Los 18 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/finanzas-cuantitativas/temario.html.

## Parte 1 · Datos e infraestructura cuantitativa

Antes de cualquier modelo: el taller donde se trabaja, los datos que lo alimentan y las pruebas que dicen si se puede confiar en ellos.

### 01. El taller de un *quant*: la pila tecnológica cuantitativa

Qué hace un equipo cuantitativo, con qué herramientas trabaja y cómo viaja un modelo desde la idea hasta la mesa de operaciones.

- Los oficios cuantitativos: investigación, valoración (*pricing*), riesgo, ejecución y la ingeniería que los sostiene
- El recorrido de un modelo: datos, investigación, prototipo, validación, producción y monitoreo
- La pila de código abierto: Python con `numpy`, `pandas` y `scipy`; R con `xts` y `quantmod`; QuantLib en C++ con enlaces a Python
- Cuadernos, scripts y paquetes: cuándo usar cada uno
- Entornos reproducibles: `venv`, `conda`, `uv` y contenedores (Python a fondo está en Programación en Python; R, en R y aplicaciones interactivas)
- Plataformas del mercado como ejemplos: terminales de datos, bibliotecas de valoración comerciales y plataformas de investigación en la nube
- La biblioteca cuantitativa del curso: su estructura de carpetas, sus módulos y sus pruebas

**Laboratorios**

- El viaje de un modelo: arrastra un modelo de volatilidad por las etapas, de la idea a producción, y mira qué artefacto, qué prueba y qué responsable aparece en cada una
- Arma la pila: elige lenguaje, bibliotecas, almacenamiento y forma de ejecución para tres tareas (investigar, valorar una cartera cada noche, cotizar en vivo) y mira dónde se rompe cada combinación

**Prácticas**

- Crea un entorno de Python con `uv` o `conda`, instala `pandas`, `numpy`, `scipy` y QuantLib (`pip install QuantLib`) y valora un bono de prueba con el ejemplo de la documentación. Qué observar: qué versiones quedan fijadas en el archivo de bloqueo y por qué eso importa para repetir un cálculo

**La idea clave:** Un modelo cuantitativo es software: vive en una pila concreta, con versiones, pruebas y un camino definido hasta producción.

### 02. Datos de mercado y de referencia: fuentes, formatos y almacenamiento

De dónde salen los precios, cómo se identifican los instrumentos y cómo se guardan series de millones de filas para consultarlas rápido.

- Datos de mercado, de referencia y alternativos: qué es cada uno y quién los vende
- Del mercado al modelo: cotizaciones en vivo, cierres, barras e históricos (los protocolos de difusión de la bolsa y FIX están en Sociedades de corretaje)
- Fuentes públicas y API: FRED, el Tesoro de EE. UU., la biblioteca de Kenneth French y las API de precios con `yfinance` y `quantmod`
- Identificar un instrumento: ISIN, CUSIP, FIGI, *ticker* y el mapa entre ellos
- Precio de cierre y precio ajustado por dividendos y divisiones; rendimientos simples y logarítmicos
- Guardar series de tiempo: CSV, Parquet, bases de datos de series de tiempo y columnares (el diseño de bases de datos está en Bases de datos)
- El *snapshot* de mercado: congelar los datos de una hora para que todos los cálculos usen los mismos

**Laboratorios**

- Precio ajustado: aplica o quita los ajustes por dividendos y divisiones a una serie y mira cuánto cambia el rendimiento de diez años
- Formatos frente a frente: carga diez años de precios diarios de quinientas acciones en CSV y en Parquet, filtra por fecha y columna y mira el tamaño y el tiempo de cada consulta
- Simples frente a logarítmicos: arrastra la magnitud del movimiento y mira cuándo se separan las dos medidas

**Prácticas**

- Descarga con `yfinance` (Python) o `quantmod` (R) diez años de precios de cinco acciones y un índice, calcula los rendimientos logarítmicos y guárdalos en Parquet con `pandas`. Qué observar: el tamaño del archivo frente al CSV y los días con datos faltantes que trae cada fuente

**La idea clave:** Un dato de mercado sin identificador, hora y fuente no es un dato: es un número que nadie puede reproducir.

### 03. Limpiar, validar y versionar datos financieros

Errores, huecos, eventos corporativos y sesgos que arruinan un modelo, y las pruebas automáticas que los atrapan antes.

- Errores típicos: precios fuera de rango, ceros, duplicados y zonas horarias mezcladas
- Calendarios de días hábiles, festivos de cada bolsa y cómo alinear mercados distintos
- Datos faltantes: rellenar, interpolar o descartar, y lo que cada decisión le hace al modelo
- Sesgos de los datos: supervivencia, mirar el futuro (*look-ahead*) y selección
- Datos a una fecha (*point-in-time*): lo que se sabía ese día, no lo que se corrigió después
- Pruebas automáticas de calidad con `pandera` o *Great Expectations*, y alertas cuando fallan
- Versionar los datos: guardar qué versión alimentó cada cálculo (los *pipelines* a fondo están en Ingeniería de datos)

**Laboratorios**

- Tubería de limpieza: activa o quita cada paso (duplicados, valores atípicos, calendario, ajustes) sobre una serie con errores sembrados y mira cuántos atrapa cada uno
- Sesgo de supervivencia: compara el rendimiento de un índice armado con las acciones que hoy existen y con las que existían cada año

**Prácticas**

- Escribe en Python un esquema de `pandera` para tus rendimientos diarios (sin nulos, fechas únicas, rendimientos entre -50 % y 50 %) y córrelo sobre los datos descargados. Qué observar: qué filas fallan y si son errores o movimientos reales del mercado

**La idea clave:** Los datos se prueban como el código: con reglas escritas, automáticas y versionadas que fallan antes que el modelo.

## Parte 2 · Rendimientos, portafolio y factores

Cómo se comportan de verdad los rendimientos, cómo se elige la mejor cartera con un optimizador y qué factores explican lo que gana.

### 04. Cómo se comportan los rendimientos: los hechos estilizados

Colas pesadas, volatilidad que se agrupa y rendimientos casi impredecibles: lo que todo modelo debe respetar.

- El supuesto normal y por qué falla
- Colas pesadas: curtosis, gráficos Q-Q y la t de Student
- Asimetría: las caídas son más bruscas que las subidas
- Rendimientos sin autocorrelación, cuadrados con mucha
- Agrupamiento de volatilidad y el efecto apalancamiento
- Correlaciones que suben en las crisis
- El lunes negro de 1987: un movimiento de más de 20 desviaciones estándar
- Un informe automático de hechos estilizados que la biblioteca genera para cualquier serie nueva
- La matemática a fondo: Matemática del riesgo financiero, cap. 1 «Pérdidas, rendimientos y factores de riesgo»; Matemática del riesgo financiero, cap. 7 «Correlación lineal, correlación de rangos y sus límites»; Series de tiempo, cap. 1 «Series de tiempo, estacionariedad y autocorrelación»

**Laboratorios**

- Ajusta una normal y una t de Student al histograma de rendimientos de un índice y mira en las colas cuál se equivoca
- Autocorrelación: compara el correlograma de los rendimientos con el de sus cuadrados y sus valores absolutos

**Prácticas**

- Calcula en Python o R la curtosis, la asimetría y la prueba de Jarque-Bera de los rendimientos diarios de tu universo, y empaqueta el cálculo en una función que devuelva una tabla. Qué observar: que todas las series rechazan la normalidad y cuántos días superan las cuatro desviaciones estándar

**La idea clave:** Los rendimientos no son normales: tienen colas pesadas y volatilidad que cambia; un modelo que lo ignore subestima el riesgo.

### 05. El portafolio de Markowitz y los optimizadores

La optimización de media y varianza con matrices, resuelta con un optimizador convexo: la frontera eficiente, la cartera tangente y su fragilidad.

- Rendimiento y riesgo de una cartera en forma matricial: wᵀμ y wᵀΣw
- La cartera de mínima varianza con multiplicadores de Lagrange
- La frontera eficiente, el activo libre de riesgo y la cartera tangente
- Restricciones reales y optimización convexa: `cvxpy` y los resolvedores cuadráticos (la programación cuadrática a fondo está en Investigación de operaciones)
- El error de estimación: carteras extremas que cambian con cada dato
- Remedios: contracción de la covarianza (Ledoit-Wolf), Black-Litterman y paridad de riesgo
- El optimizador como servicio: entradas, restricciones, tiempo de cálculo y registro de cada corrida

**Laboratorios**

- Frontera eficiente con datos históricos: activa o quita acciones y la venta en corto y mira moverse la frontera y la cartera tangente
- Fragilidad: cambia un poco el rendimiento esperado de un activo y mira cuánto cambian los pesos óptimos
- Remuestreo: re-estima la frontera con cien muestras distintas de los mismos datos y mira la nube de carteras óptimas

**Prácticas**

- Calcula en Python con `numpy` la cartera de mínima varianza y la tangente de tu universo y resuélvela también con `cvxpy` sin ventas en corto y con un límite de 20 % por activo. Qué observar: cuántos activos quedan con peso cero y cuánto tarda el resolvedor al pasar de 12 a 500 activos

**La idea clave:** La optimización de media y varianza es exacta con los parámetros verdaderos y frágil con los estimados: regulariza siempre.

### 06. El CAPM y los modelos de factores

Si todos invierten como Markowitz, el precio del riesgo es la beta; cuando los datos no alcanzan, aparecen los factores de Fama y French.

- Derivación del CAPM: de la cartera tangente a la cartera de mercado y la línea del mercado de valores (SML)
- Estimar la beta por regresión y las pruebas empíricas: series de tiempo y Fama-MacBeth (la regresión a fondo está en Modelos lineales generalizados)
- Lo que falla: la SML demasiado plana y la crítica de Roll
- La teoría de precios por arbitraje (APT) y los modelos de varios factores
- Fama y French: tamaño, valor, rentabilidad, inversión y *momentum*
- Factores estadísticos con componentes principales (la teoría está en Estadística multivariante)
- Modelos de riesgo de factores comerciales como ejemplos del mercado, y cómo se construye uno propio
- El zoológico de factores, las pruebas múltiples y el terremoto cuantitativo de agosto de 2007

**Laboratorios**

- Línea característica: elige una acción y una ventana de estimación y mira la beta, el alfa y su intervalo de confianza
- Regresión de factores: elige un fondo o una acción y agrega o quita factores, y mira cómo cambian las cargas y el alfa
- Factores con PCA: mira los primeros componentes de los rendimientos de tu universo y compáralos con el mercado

**Prácticas**

- Descarga los factores de la biblioteca de Kenneth French y estima con `statsmodels` (Python) o `lm` (R) el modelo de tres y de cinco factores de un ETF. Qué observar: si el alfa sigue siendo significativo con cinco factores y cuánto cambia la beta al mover la ventana un año

**La idea clave:** Un rendimiento extra suele ser la paga por un riesgo que no habías nombrado: antes de creer en el alfa, controla por factores.

## Parte 3 · Tiempo continuo y opciones

El cálculo estocástico que lleva a Black-Scholes, la fórmula convertida en código y las griegas y la volatilidad implícita que se calculan en vivo.

### 07. Cálculo estocástico aplicado

El movimiento browniano, la integral y el lema de Itô, el movimiento browniano geométrico y cómo se simula en el computador.

- De la caminata aleatoria al movimiento browniano (la teoría completa está en Procesos estocásticos)
- Por qué el cálculo ordinario no alcanza: la variación cuadrática
- La integral y el lema de Itô: la regla de la cadena con un término extra
- El movimiento browniano geométrico y su solución
- Simular trayectorias: el esquema de Euler-Maruyama y la solución exacta
- Simular sin bucles: trayectorias vectorizadas con `numpy` y semillas reproducibles
- De Bachelier (1900) a Black, Scholes y Merton (1973)

**Laboratorios**

- Caminata a browniano: reduce el tamaño del paso y mira converger la caminata aleatoria al movimiento browniano
- Movimiento browniano geométrico: mueve la deriva y la volatilidad y mira el abanico de trayectorias y la distribución lognormal del precio final

**Prácticas**

- Simula en Python diez mil trayectorias de un movimiento browniano geométrico con un bucle y con `numpy` vectorizado, y compara la media y la varianza del precio final con las fórmulas teóricas. Qué observar: cuántas veces más rápido es el código vectorizado y que la mediana queda por debajo de la media

**La idea clave:** El lema de Itô agrega un término de segundo orden porque el ruido browniano no desaparece al achicar el paso.

### 08. Black-Scholes: derivación, fórmula y código

La cartera que elimina el riesgo, la ecuación que resulta, su solución y cómo la implementa una biblioteca de valoración.

- La cartera cubierta: opción más delta acciones
- La ecuación en derivadas parciales de Black-Scholes y su solución para la call y la put europeas
- La valoración neutral al riesgo como esperanza descontada
- El árbol binomial como límite (el árbol está en Inversiones)
- Dividendos, divisas y futuros: Merton, Garman-Kohlhagen y Black
- La fórmula en QuantLib: instrumento, proceso, motor de cálculo (*pricing engine*) y resultado
- Los supuestos y dónde fallan

**Laboratorios**

- Calculadora de Black-Scholes: mueve el precio, el ejercicio, el plazo, la tasa y la volatilidad y mira la prima de la call y la put
- La superficie del precio: gira la gráfica del precio de la opción contra el precio del activo y el plazo
- Las piezas de QuantLib: arma una opción eligiendo instrumento, curva, volatilidad y motor de cálculo, y mira qué cambia en el precio al cambiar solo el motor (fórmula, árbol o Monte Carlo)

**Prácticas**

- Programa la fórmula de Black-Scholes en Python, valora la misma opción con QuantLib y con un árbol binomial de 1000 pasos. Qué observar: la diferencia en centavos entre los tres y cómo cae con más pasos

**La idea clave:** Si una cartera de opción y activo no tiene riesgo, debe rendir la tasa libre de riesgo: de ahí sale el precio sin preguntar por las expectativas.

### 09. Griegas, cobertura dinámica y la superficie de volatilidad

Delta, gamma, vega y theta calculadas de tres formas, la cobertura día a día y la superficie de volatilidad que se arma con precios del mercado.

- Delta, gamma, vega, theta y rho
- Tres formas de calcular una griega: fórmula cerrada, diferencias finitas (*bump and revalue*) y diferenciación automática
- Cobertura delta discreta: el resultado de rebalancear cada día, y gamma y theta como su costo
- La volatilidad implícita: invertir la fórmula con Newton-Raphson o Brent
- La sonrisa y la superficie de volatilidad: interpolar entre ejercicios y plazos sin crear arbitraje (SVI)
- El seguro de cartera y el lunes negro de 1987
- Volatilidad estocástica y saltos en una línea: Heston y Merton
- La matemática a fondo: Matemática del riesgo financiero, cap. 19 «Volatilidad realizada, volatilidad implícita, superficie y VIX»

**Laboratorios**

- Cobertura delta: simula una trayectoria, rebalancea cada día, cada semana o cada mes y mira la distribución del error de cobertura
- Griegas en vivo: mueve el precio del activo y el plazo y mira las curvas de delta, gamma y vega; luego cambia el tamaño del salto de las diferencias finitas y mira cuándo se vuelven ruido
- Superficie de volatilidad: con precios de opciones de un día histórico, calcula la volatilidad implícita por ejercicio y plazo, y mira la superficie interpolada

**Prácticas**

- Con precios públicos de opciones sobre un índice, calcula en Python la volatilidad implícita de cada ejercicio con `scipy.optimize.brentq`. Qué observar: la sonrisa, y los contratos donde el resolvedor no converge

**La idea clave:** El precio de Black-Scholes es el costo de una cobertura perfecta que nadie puede hacer: las griegas miden cuánto te alejas de ella.

## Parte 4 · Cálculo numérico a escala

Cuando no hay fórmula se simula o se resuelve numéricamente, y cuando son millones de cálculos se reparten entre núcleos, máquinas y GPU.

### 10. Monte Carlo en finanzas

Valorar por simulación las opciones sin fórmula, medir el error y reducirlo.

- La idea: el precio como promedio de pagos simulados y descontados
- El error estándar y la ley de la raíz de n
- Opciones dependientes de la trayectoria: asiáticas, de barrera y *lookback*
- Reducción de varianza: variables antitéticas y de control, y muestreo por importancia
- Cuasi-Monte Carlo con secuencias de Sobol
- Varios activos correlacionados: la descomposición de Cholesky
- Generadores de números aleatorios para cálculo paralelo: flujos independientes y reproducibles (el VaR por simulación está en Gestión de riesgos)
- La matemática a fondo: Simulación, cap. 1 «Simulación: generalidades y el método de Monte Carlo»; Simulación, cap. 9 «Métodos de reducción de varianza»; Matemática del riesgo financiero, cap. 4 «VaR histórico, filtrado y Monte Carlo»

**Laboratorios**

- Monte Carlo en vivo: lanza trayectorias de a cien y mira cómo el precio estimado y su intervalo se acercan al de Black-Scholes
- Antitéticas, control y Sobol: compara el error de cuatro estimadores con el mismo número de simulaciones

**Prácticas**

- Valora en Python con `numpy` una opción asiática por Monte Carlo con y sin variable de control, y luego con secuencias de Sobol de `scipy.stats.qmc`. Qué observar: cuántas simulaciones ahorras para el mismo error

**La idea clave:** Simular es integrar con muestras: el error cae con la raíz de n, así que reducir la varianza vale más que simular más.

### 11. Árboles, diferencias finitas y calibración de modelos

Resolver la ecuación de valoración en una malla, valorar opciones americanas y ajustar los parámetros de un modelo a los precios del mercado.

- Árboles binomiales y trinomiales para opciones americanas
- Diferencias finitas: la malla, los esquemas explícito, implícito y Crank-Nicolson, y la estabilidad
- Valorar por transformada de Fourier: el modelo de Heston con FFT
- Calibrar: elegir los parámetros que mejor reproducen los precios del mercado
- Optimizadores locales y globales, mínimos locales y parámetros que no se identifican
- Calibración diaria en producción: tiempos, parámetros que saltan y alertas

**Laboratorios**

- Malla de diferencias finitas: mueve el número de pasos en precio y en tiempo con el esquema explícito y mira cuándo explota la solución; cambia a Crank-Nicolson y mira la diferencia
- Calibración de Heston: elige el punto de partida del optimizador y mira a qué parámetros llega y qué tan bien ajusta la sonrisa

**Prácticas**

- Calibra en Python con QuantLib (`HestonModel` y `HestonModelHelper`) el modelo de Heston a los precios de opciones del capítulo anterior. Qué observar: cuánto cambian los parámetros al calibrar dos días seguidos

**La idea clave:** Calibrar es optimizar contra el mercado: un buen ajuste con parámetros inestables es una señal de alarma, no un éxito.

### 12. Cálculo en paralelo, GPU y diferenciación automática

Cómo se valoran millones de escenarios en minutos: vectorizar, compilar, repartir entre núcleos y máquinas, usar la GPU y calcular todas las griegas de una vez.

- Dónde se va el tiempo: perfilar el código antes de acelerarlo
- Vectorizar con `numpy` y compilar con `numba`
- Varios núcleos y varias máquinas: `multiprocessing`, Dask y Ray, y la ley de Amdahl
- La GPU para Monte Carlo: miles de trayectorias a la vez con CuPy o JAX
- Diferenciación automática adjunta (AAD): todas las sensibilidades por el costo de unas pocas valoraciones
- La malla de cálculo (*grid*) de un banco y la nube: lotes nocturnos, escalado y costo
- El cálculo paralelo a fondo está en Computación paralela y GPU; los sistemas distribuidos, en Sistemas distribuidos

**Laboratorios**

- Ley de Amdahl: elige la parte paralelizable del cálculo y el número de núcleos y mira el tiempo y la aceleración real
- AAD frente a diferencias finitas: aumenta el número de factores de riesgo de una cartera y mira cómo crece el costo de calcular todas las griegas con cada método
- Monte Carlo en la GPU: mueve el número de trayectorias y mira el tiempo en CPU y en GPU, y desde qué tamaño conviene copiar los datos a la tarjeta

**Prácticas**

- Acelera en Python el Monte Carlo de la opción asiática con `numba` y luego con JAX (en un cuaderno gratuito con GPU, como Google Colab). Qué observar: el tiempo de la primera llamada, que incluye la compilación, frente al de las siguientes

**La idea clave:** Primero mide, después vectoriza y por último reparte: y si necesitas muchas sensibilidades, deriva el código en lugar de revaluarlo.

## Parte 5 · Volatilidad, pares y tasas

Una volatilidad que cambia y se pronostica, dos precios que se acompañan y una curva de tasas que se construye y se modela.

### 13. Volatilidad: de la histórica a GARCH

Medir y pronosticar una volatilidad que cambia: ventanas móviles, EWMA, ARCH, GARCH y sus variantes asimétricas, recalculados cada día.

- Volatilidad histórica con ventana móvil y el promedio móvil exponencial (EWMA)
- ARCH y GARCH(1,1): la volatilidad que vuelve a su nivel de largo plazo
- Estimación por máxima verosimilitud
- Pronosticar la volatilidad y su estructura temporal
- Asimetría: GJR-GARCH y EGARCH
- Volatilidad realizada con datos de alta frecuencia, implícita y el índice VIX
- Reestimar cada noche: actualizar el modelo, vigilar que converja y guardar el pronóstico
- La matemática a fondo: Matemática del riesgo financiero, cap. 2 «Volatilidad condicional: EWMA y GARCH»; Series de tiempo, cap. 5 «Procesos ARMA causales e invertibles»; Inferencia estadística, cap. 3 «Método de los momentos y máxima verosimilitud»
- La matemática a fondo: Matemática del riesgo financiero, cap. 19 «Volatilidad realizada, volatilidad implícita, superficie y VIX»

**Laboratorios**

- Mueve ω, α y β de un GARCH(1,1) y mira la serie de rendimientos simulada, sus rachas de volatilidad y la persistencia
- Volatilidad de un índice desde 2000: compara la ventana móvil, EWMA y GARCH en las crisis de 2008 y 2020

**Prácticas**

- Estima un GARCH(1,1) con la biblioteca `arch` en Python o `rugarch` en R sobre los rendimientos de un índice, y repite la estimación con una ventana que avanza un mes cada vez. Qué observar: que α + β queda cerca de 1 y cuánto se mueven los parámetros de una ventana a la siguiente

**La idea clave:** La volatilidad de hoy predice la de mañana: GARCH lo convierte en un pronóstico que regresa a la media.

### 14. Cointegración y trading de pares

Dos precios que deambulan pero no se separan: probar la cointegración y convertir el diferencial en una señal.

- Regresión espuria: por qué dos series con tendencia parecen relacionadas
- Raíz unitaria y la prueba de Dickey-Fuller aumentada (la teoría está en Series de tiempo)
- Cointegración y el método de Engle-Granger en dos pasos
- Varias series a la vez: la prueba de Johansen
- El diferencial, su vida media (Ornstein-Uhlenbeck) y las reglas de entrada y salida
- Buscar pares entre miles de combinaciones: costo de cálculo y el riesgo de encontrar pares por azar
- Cuando la relación se rompe; ejecutar y probar la estrategia sobre datos históricos está en Análisis técnico y trading algorítmico

**Laboratorios**

- Regresión espuria: genera dos caminatas aleatorias independientes y mira cuántas veces la regresión sale significativa
- Par cointegrado simulado: mueve la velocidad de reversión y el ruido y mira el diferencial, sus bandas y las señales de entrada y salida

**Prácticas**

- Con precios públicos de dos ETF o acciones del mismo sector, aplica Engle-Granger con `statsmodels` (`coint`) en Python o la prueba de Johansen con `urca` en R. Qué observar: si la cointegración se mantiene al dividir la muestra en dos mitades

**La idea clave:** Dos precios no estacionarios pueden tener una combinación estacionaria; esa combinación, y no la correlación, es lo que se opera en un par.

### 15. Curvas, modelos y derivados de tasas de interés

Construir la curva con QuantLib, modelar la tasa corta con Vasicek, CIR y Hull-White, y valorar caps, floors y swaptions.

- Construir la curva (*bootstrapping*): depósitos, futuros y *swaps* en QuantLib, y el cambio de la LIBOR a la SOFR
- Por qué la tasa no sigue un browniano geométrico: reversión a la media
- Vasicek, CIR y Hull-White: del precio cerrado del bono cero a la calibración a la curva de hoy
- Componentes principales de la curva: nivel, pendiente y curvatura
- Caps, floors y swaptions con el modelo de Black
- Árboles de tasas para el bono rescatable; el modelo de mercado (LMM) en una línea
- Tasas negativas: lo que los modelos no esperaban (la curva de rendimientos y la duración están en Inversiones)

**Laboratorios**

- Vasicek y CIR: mueve la velocidad de reversión, el nivel de largo plazo y la volatilidad y mira las trayectorias de la tasa y la curva que resulta
- Nivel, pendiente y curvatura: arrastra cada componente y mira cómo se deforma la curva del Tesoro
- Cap de la tostadora: elige el techo y el plazo del préstamo variable y mira la prima y el pago en cada periodo con tasas simuladas

**Prácticas**

- Construye en Python con QuantLib una curva SOFR a partir de tasas de *swaps* públicas y valora con ella un *swap* de cinco años; luego calcula los componentes principales de los cambios diarios de la curva del Tesoro con datos de FRED. Qué observar: qué porcentaje de la variación explica el primer componente

**La idea clave:** Las tasas regresan a la media y la curva se mueve en pocas formas: tres factores explican casi todo.

## Parte 6 · De la investigación a la producción

Cómo un modelo deja el cuaderno y se vuelve un motor confiable: arquitectura, reproducibilidad, pruebas, monitoreo y los límites de lo que el modelo sabe.

### 16. Motores de valoración y de riesgo: la arquitectura

Las piezas de un sistema que valora toda la cartera de una institución cada noche y en el día: instrumentos, datos de mercado, modelos, escenarios y resultados.

- Qué hace un motor de valoración: posiciones más datos de mercado más modelos igual a precios y sensibilidades
- El modelo de datos de los instrumentos: operaciones, flujos y la representación de un derivado
- Biblioteca de modelos, motor de cálculo y orquestador: separar el qué del cómo
- Lotes nocturnos y cálculo intradía: *snapshots*, dependencias y tiempos de entrega
- Escenarios y revaluación masiva para el riesgo (la plataforma de riesgos y el VaR están en Gestión de riesgos)
- Ejemplos del mercado: QuantLib, Open Source Risk Engine (ORE) y plataformas comerciales de *front-to-back*
- El servicio de valoración: una API que recibe una operación y devuelve precio y griegas (el diseño de API está en Backend y APIs)
- La matemática a fondo: Matemática del riesgo financiero, cap. 3 «VaR paramétrico: delta-normal y delta-gamma»; Matemática del riesgo financiero, cap. 4 «VaR histórico, filtrado y Monte Carlo»

**Laboratorios**

- La noche del motor: suelta una cartera de cincuenta operaciones en el orquestador y mira cada paso (cargar posiciones, congelar el mercado, calibrar, valorar, agregar) con su tiempo; luego tumba un paso y mira qué se retrasa
- De la operación al resultado: elige un *swap*, una opción o un bono, y mira qué datos de mercado pide, qué modelo usa y qué devuelve

**Prácticas**

- Instala Open Source Risk Engine (ORE) o usa sus ejemplos en Python, corre el ejemplo de valoración de una cartera de *swaps* y abre los archivos de salida. Qué observar: qué datos de mercado pidió, qué flujos generó y qué sensibilidades devolvió

**La idea clave:** Un motor de valoración separa las posiciones, los datos de mercado y los modelos: así cada pieza se cambia, se prueba y se audita por separado.

### 17. Investigación reproducible y el paso a producción

Del cuaderno al paquete con pruebas, versiones y monitoreo: lo que hace falta para que un resultado se pueda repetir y un modelo se pueda usar.

- El problema: el resultado que nadie puede repetir seis meses después
- Control de versiones del código, los datos, los parámetros y el entorno
- Del cuaderno al paquete: funciones puras, configuración separada y documentación
- Pruebas de un modelo: unitarias, contra fórmulas cerradas, de regresión numérica y de propiedades (sin arbitraje, paridad put-call)
- Integración continua y revisión de código para modelos
- Desplegar un modelo: lotes, servicio o biblioteca embebida, y la tolerancia de diferencias entre investigación y producción
- Monitorear en producción: resultados fuera de rango, tiempos y deriva de los datos (MLOps a fondo está en IA en producción)

**Laboratorios**

- ¿Se puede repetir? Cambia la versión de una biblioteca, la semilla o el día de los datos y mira cuál rompe la reproducción de un precio y por cuánto
- Batería de pruebas: introduce un error en la fórmula de Black-Scholes de la biblioteca del curso y mira qué pruebas lo atrapan y cuáles no

**Prácticas**

- Convierte la calculadora de Black-Scholes del curso en un paquete de Python con `pytest`, una prueba de paridad put-call y otra contra QuantLib, y córrelas con GitHub Actions en un repositorio de prueba. Qué observar: que la prueba falla si cambias un signo y cuánto tarda la integración continua

**La idea clave:** Un resultado que no se puede repetir no es un resultado: versiona todo lo que entra en el cálculo y prueba el modelo como cualquier software.

### 18. Cuando el modelo falla: riesgo de modelo

Supuestos que se rompen, correlaciones que cambian, sobreajuste y modelos usados fuera de su terreno: LTCM y la cópula gaussiana.

- Qué es el riesgo de modelo: especificación, estimación, implementación y uso
- Dependencia más allá de la correlación: cópulas
- La cópula gaussiana y los CDO en 2008
- LTCM en 1998: apalancamiento, liquidez y correlaciones que se juntan
- Sobreajuste y el *backtesting* de estrategias (los sesgos del *backtesting* a fondo están en Análisis técnico y trading algorítmico)
- Aprendizaje automático en finanzas: más parámetros, más riesgo de sobreajuste y la validación cruzada con purga (los modelos generales están en Aprendizaje automático)
- Errores de implementación: cuando el modelo es correcto y el código no; el riesgo de contraparte y el CVA están en Gestión de riesgos
- Probar fuera de muestra; la validación independiente, el inventario de modelos y el gobierno están en Gestión de riesgos
- La matemática a fondo: Matemática del riesgo financiero, cap. 7 «Correlación lineal, correlación de rangos y sus límites»; Matemática del riesgo financiero, cap. 8 «Cópulas: teoría, dependencia de cola y simulación»; Matemática del riesgo financiero, cap. 12 «El modelo de un factor de Vasicek y la fórmula IRB de Basilea»
- La matemática a fondo: Matemática del riesgo financiero, cap. 20 «Sobreajuste en el *backtesting* de estrategias: sesgo de selección, *deflated Sharpe ratio* y validación con purga»

**Laboratorios**

- Cópulas: genera pares de rendimientos con la misma correlación y cópulas gaussiana y t, y mira cuántas caídas conjuntas produce cada una
- Sobreajuste: prueba cien reglas al azar sobre datos simulados sin señal y mira la mejor en muestra y fuera de muestra

**La idea clave:** Todo modelo es una simplificación con supuestos: conócelos, mide cuánto importan y vigila cuándo dejan de cumplirse.
