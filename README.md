# Secado de leña como transporte de masa: modelo 1-D no estacionario

**IIQ2003 – Fenómenos de Transporte · Pontificia Universidad Católica de Chile · 2026-2**
**Integrantes:** Amanda Helm Montenegro, Sofía Lira Uribe y Sebastián Miranda Correa

---

## Contenido

1. [Descripción general del proyecto](#1-descripción-general-del-proyecto)
2. [Sistema modelado](#2-sistema-modelado)
3. [Esquema del sistema](#3-esquema-del-sistema)
4. [Método numérico](#4-método-numérico)
5. [Validación e independencia de grilla](#5-validación-e-independencia-de-grilla)
6. [Instrucciones de ejecución](#6-instrucciones-de-ejecución)
7. [Gráficos generados y resultados](#7-gráficos-generados-y-resultados)
8. [Limitaciones](#8-limitaciones)
9. [Declaración de uso de IA](#9-declaración-de-uso-de-ia)
10. [Referencias](#10-referencias)

---

## 1. Descripción general del proyecto

En Chile, el Ministerio de Energía [1] afirma que entre las regiones de O’Higgins y Aysén, un 74 % de los hogares usa leña para calefacción o cocina, y el sector residencial es cerca de un 98% del consumo nacional de la leña [2]. Su combustión es la principal fuente de material particulado (MP). Quemar leña húmeda empeora este problema, porque parte de la energía se gasta en evaporar agua, lo que enfría la llama y produce una combustión incompleta, generando más emisiones de MP [3]. Es por esto que la Ley N° 21.499 de Biocombustibles Sólidos y la norma NCh 2907 piden que solamente se comercialice leña con humedad $\leq$ 25 % en base seca [4, 5]. Sin embargo, la leña recién cortada puede llegar a un nivel de 130 % en base seca para *Eucalyptus nitens* [6], y el secado natural es un proceso que tarda entre 6 meses y más de un año [7], generando escasez de leña seca en inviernos. 

Este proyecto se enfoca en Temuco y Padre Las Casas (región de La Araucanía), donde la combustión residencial de leña genera el 91 % de las emisiones de MP₂,₅ [8]. Otro problema con esta zona, son las características climáticas, que enlentecen el secado natural. Para esto, se modela como un problema de **transferencia de masa**, de difusión de agua dentro de la madera con una difusividad efectiva, acoplada a la evaporación por convección a través de la curva de equilibrio madera-aire. Este problema se vincula con la sustentabilidad  con la calidad del aire, la salud de la población y el uso eficiente de un recurso forestal limitado.


---

## 2. Sistema modelado

### 2.1 Sistema físico

Se considera una pieza de leña de *E. nitens* de espesor 2L, que se seca sobre una rejilla, expuesta al aire ambiente por ambas caras. Se presentan dos resistencias en serie para el agua:

- **Interna:**  difusión del agua desde el centro hasta la superficie de la pieza. Se consideran las características fibrosas de la madera. Debido a esto, y a la combinación de difusión en poros, se representa con una **difusividad efectiva** $D_{\text{eff}}$ [9, 10].
- **Externa:** convección del vapor de agua de la interfase de la madera-aire hacia el aire, que depende de la temperatura, humedad relativa y velocidad del viento. 

La variable del modelo es la humedad en base seca, $X$ [kg agua / kg madera seca].

### 2.2 Supuestos

1. La leña es una placa de espesor $2L$, donde $2L \ll W$ y $2L \ll Z$ (con $Z = L_c$). Solo ocurre en la dirección del espesor $x$.
2. La madera es anisotrópica. La orientación de las fibras cambia la difusividad del transporte. Como el espesor es mucho menor que el largo ($2L \ll Z$), se modela solo el transporte y difusividad transversal [10].
3. Dentro del espesor la madera es homogénea ($\rho_s$ constante) y no cambia la forma al secarse.
4. Sin generación de agua y con condiciones de aire constante ($T_\infty$, $\varphi_\infty$, $v_\infty$).
5. Debido a las propiedades de la madera, se usará una difusión efectiva $D_{\text{eff}}$.
6. La pieza de madera es de temperatura uniforme. La temperatura del espesor se iguala mucho más rápido que la humedad.
7. Las piezas de madera son simétricas respecto al plano $x = 0$.
### 2.3 Ecuación gobernante

Un balance de agua en una lámina de espesor $\Delta x$, con el flux de Fick $n_x = -\rho_s D_{\text{eff}}\,\partial X/\partial x$:

$$
\frac{\partial X}{\partial t} = D_{\text{eff}}\,\frac{\partial^2 X}{\partial x^2}, \qquad 0 < x < L,\quad t > 0
$$

### 2.4 Condiciones inicial y de borde

- **Inicial** ($t = 0$): la pieza parte con humedad uniforme.

$$
X(x,0) = X_0
$$

- **Centro** ($x = 0$), por simetría:

$$
\left.\frac{\partial X}{\partial x}\right|_{x=0} = 0
$$

- **Superficie** ($x = L$): el agua que llega por difusión sale por convección.

$$
-\rho_s D_{\text{eff}}\left.\frac{\partial X}{\partial x}\right|_{x=L} = k_\rho\left(\rho_{v,i} - \rho_{v,\infty}\right)
$$


### 2.5 Relaciones necesarias

**Concentración de vapor** (gas ideal y ecuación de Magnus, $T$ en °C):

$$
\rho_{v,i} = \varphi_i\,\rho_{v,\text{sat}}(T), \qquad \rho_{v,\infty} = \varphi_\infty\,\rho_{v,\text{sat}}(T), \qquad \rho_{v,\text{sat}} = \frac{p_{\text{sat}}\,M_w}{R\,(T+273{,}15)}, \qquad p_{\text{sat}} = 611\exp\left(\frac{17{,}27\,T}{T+237{,}3}\right)\ [\text{Pa}]
$$

**Curva de equilibrio** [10]. Relaciona la humedad de la madera con la humedad relativa del aire en equilibrio con ella:

$$
X_{\text{eq}}(T,\varphi) = \frac{18}{W}\left[\frac{K\varphi}{1-K\varphi} + \frac{K_1K\varphi + 2K_1K_2K^2\varphi^2}{1 + K_1K\varphi + K_1K_2K^2\varphi^2}\right]
$$

con los coeficientes (con $T$ en °C):

- $W = 349 + 1{,}29T + 0{,}0135T^2$
- $K = 0{,}805 + 7{,}36\times10^{-4}T - 2{,}73\times10^{-6}T^2$
- $K_1 = 6{,}27 - 9{,}38\times10^{-3}T - 3{,}03\times10^{-4}T^2$
- $K_2 = 1{,}91 + 0{,}0407T - 2{,}93\times10^{-4}T^2$

Si $X_s \geq X_{\text{fsp}}$ (evaluando la isoterma en $\varphi = 1$), existe agua libre en la superficie y $\varphi_i = 1$; para $X_s < X_{\text{fsp}}$, se invierte la isoterma para obtener $\varphi_i$.

**Coeficiente convectivo $k_\rho$.** Se calcula con la correlación de Sherwood para placa plana en flujo laminar ($\text{Re} < 5\times10^5$) [11]:

$$
\text{Sh} = 0{,}664\,\text{Re}^{1/2}\,\text{Sc}^{1/3}, \qquad k_\rho = \frac{\text{Sh}\,\mathcal{D}_{AB}}{L_c}, \qquad \text{Re} = \frac{v_\infty L_c}{\nu}, \qquad \text{Sc} = \frac{\nu}{\mathcal{D}_{AB}}
$$

donde, con $T$ en °C, la viscosidad cinemática del aire es $\nu = 1{,}32\times10^{-5} + 9\times10^{-8}\,T$ [m²/s] y la difusividad del vapor de agua en el aire es $\mathcal{D}_{AB} = 2{,}6\times10^{-5}\left(\frac{T+273{,}15}{298{,}15}\right)^{1{,}75}$ [m²/s].

**Dependencia de $D_{\text{eff}}$ con la temperatura** :

$$
D_{\text{eff}}(T) = D_{\text{ref}}\exp\!\left[-\frac{E_a}{R}\left(\frac{1}{T_K} - \frac{1}{T_{\text{ref},K}}\right)\right]
$$

### 2.6 Parámetros del caso base

| Parámetro | Variable en el código | Valor | Unidad | Fuente |
|---|---|---|---|---|
| Semiespesor | `L` | 0,05 | m | Pieza de 10 cm, bajo el máximo de 12 cm de la NCh 2907 [12] |
| Largo en dirección del viento | `Lc` | 0,30 | m | [13] |
| Densidad básica | `rho_s` | 469 | kg/m³ | Omonte et al. [6] |
| Humedad inicial | `X0` | 1,30 | kg/kg | Omonte et al. [6] |
| Difusividad efectiva de referencia | `D` | 1,3 × 10⁻¹⁰ | m²/s | Bajo el rango de Montero et al. [14], por menor temperatura |
| Energía de activación | `Ea` (en `difusividad_T`) | 25 | kJ/mol | Ajustada a Montero et al. [14] |
| Difusividad térmica de la madera | `alpha_madera` | 1,3 × 10⁻⁷ | m²/s | Glass & Zelinka [10] |
| Temperatura del aire | `T` | 16,2 | °C | Estación Temuco, febrero 2021 [15] |
| Humedad relativa del aire | `phi` | 0,72 | – | Estación Temuco, febrero 2021 [15] |
| Velocidad del viento | `v` | 2,0 | m/s | Supuesto; igual a Montero et al. [14] |
| Humedad objetivo (legal) | `X_legal` | 0,25 | kg/kg | Ley 21.499 y NCh 2907, base seca [4, 5] |

**Valores calculados por el código:** $X_{\text{eq}} = 0{,}138$; $X_{\text{fsp}} = 0{,}290$; $k_\rho = 0{,}0093$ m/s; Re = 40 933; Sc = 0,59.

### 2.7 Justificación del modelo (números adimensionales)

- **Número de Lewis**, $\text{Le} = \alpha/D_{\text{eff}} \approx 1000$. La temperatura de la pieza se equilibra con el ambiente antes que la humedad (tiempo característico térmico de ∼ 5,3 h frente a ∼ 223 días para la humedad), lo que justifica el supuesto de temperatura uniforme.
- **Número de Biot másico**, $\text{Bi}_m \approx 401$. El número de Biot compara la resistencia interna a la difusión con la resistencia externa
de convección:

$$
\text{Bi}_m = \frac{\text{resistencia interna}}{\text{resistencia externa}} = \frac{k_\rho\,L}{\rho_s\,D_{\text{eff}}}\,\frac{\mathrm{d}\rho_{v,i}}{\mathrm{d}X} \approx 401
$$

Como Bim ≫ 1, la resistencia interna por difusión dentro de la madera domina ampliamente sobre la convección externa, por lo que la superficie se seca rápidamente y la velocidad global del proceso queda controlada por la difusión interna.

---

## 3. Esquema del sistema

![Esquema del sistema](figuras/00_esquema.png)

*Figura 1. Pieza de leña modelada como placa de espesor 2L sobre una rejilla, con ambas caras expuestas al aire ($T_\infty$, $\varphi_\infty$, $v_\infty$).*

---

## 4. Método numérico

### 4.1 Elección del método

La ecuación gobernante mencionada previamente (ver [sección 2.3](#23-ecuación-gobernante)), con las condiciones mencionadas constituyen un problema de valores iniciales y de contorno 1-D transiente con una condición de borde superficial no lineal. Para resolverlo en Python, se implemento el método explícito  **diferencias finitas explícitas FTCS** (*Forward Time, Centered Space*), vistas en el Módulo 4 del MOOC del curso. 

Al ser un método explícito, se actualiza por separado el nodo de la superficie en cada paso del tiempo, facilitando la solucion de la condición de borde no lineal (ver [sección 4.3](#43-condición-de-borde-no-lineal-en-la-superficie)).


### 4.2 Discretización

El dominio espacial $0 \le x \le L_{\text{sim}}$ se divide en $N$ nodos igualmente espaciados con paso $\Delta x = L_{\text{sim}}/(N-1)$, donde $L_{\text{sim}} = L$ para secado simétrico por dos caras sobre rejilla y $L_{\text{sim}} = 2L$ para secado por una sola cara sobre suelo impermeable. Para los nodos interiores ($1 \le i \le N-2$) se discretiza la segunda derivada espacial de forma centrada, mientras que en el centro ($i = 0$) se aplica la condición de simetría mediante el nodo espejo $X_{-1} = X_1$.  Con $\text{Fo}_c = D_{\text{eff}}\Delta t/\Delta x^2$:

- **Nodos interiores** ($1 \le i \le N-2$):

$$
X_i^{j+1} = X_i^j + \text{Fo}_c\left(X_{i+1}^j - 2X_i^j + X_{i-1}^j\right)
$$

- **Centro** ($i = 0$):

$$
X_0^{j+1} = X_0^j + 2\,\text{Fo}_c\left(X_1^j - X_0^j\right)
$$

Esto permite expresar el avance temporal en forma matricial:

$$
\mathbf{X}^{j+1} = \mathbf{X}^j + \Delta t\,(\mathbf{A}\,\mathbf{X}^j)
$$

donde $\mathbf{A}$ es una matriz tridiagonal de $N \times N$ con coeficientes $D_{\text{eff}}/\Delta x^2$, con la primera fila modificada por el nodo espejo y la última fila igual a cero (función `construir_matriz_A`).





### 4.3 Condición de borde no lineal en la superficie

En cada paso de tiempo, el nodo de la superficie ($i = N-1$) se actualiza resolviendo la condición de borde convectiva:

$$
\rho_s D_{\text{eff}}\,\frac{X_{N-2}^{j+1} - X_s}{\Delta x} - k_\rho\left(\rho_{v,i}(X_s, T) - \rho_{v,\infty}\right) = 0
$$

Esta ecuación no lineal se resuelve para $X_s$ con el método de Brent (`scipy.optimize.brentq`), invirtiendo la isoterma de equilibrio cuando $X_s < X_{\text{fsp}}$.


### 4.4 Estabilidad

Para garantizar la estabilidad numérica del esquema FTCS, el paso temporal se fija respetando el criterio:

$$
\text{Fo}_c = \frac{D_{\text{eff}}\,\Delta t}{\Delta x^2} = 0{,}4 \le 0{,}5
$$

En cada iteración se calcula además la humedad promedio espacial $\bar{X}(t)$ mediante la regla del trapecio.

---

## 5. Validación e independencia de grilla

### 5.1 Validación analítica

Para verificar que el algoritmo FTCS resuelve correctamente la ecuación de difusión, se comparó la solución numérica con la solución analítica semi-infinita para tiempos cortos en el caso límite de superficie fija en equilibrio ($X(L,t) = X_{\text{eq}}$, condición de Dirichlet):

$$
X(x,t) = X_{\text{eq}} + (X_0 - X_{\text{eq}})\,\text{erf}\left(\frac{L - x}{\sqrt{4D_{\text{eff}}\,t}}\right)
$$

Esta expresión es válida mientras $4\sqrt{D_{\text{eff}}\,t} < L$, lo que para el caso base es $t < 13{,}91$ días. Los perfiles numéricos y analíticos en los días 1, 4, 8 y 12 se superponen con un error cuadrático medio máximo de $\text{RMSE}_{\text{máx}} = 0{,}00201$ kg/kg (menor al 0,2 % del rango de humedad), validando la correcta implementación del solver difusivo ([Figura 2](figuras/02_validacion_analitica.png)).
### 5.2 Conservación de masa

En el modelo completo con condición de borde convectiva se verificó el balance macroscópico de masa: la masa de agua perdida por la media pieza de leña por unidad de área, $m_{\text{sólido}}(t) = \rho_s L\,(X_0 - \bar{X}(t))$, debe coincidir con la integral temporal del flujo convectivo en la superficie, $m_{\text{evap}}(t) = \int_0^t n_x\big|_{x=L}\,\mathrm{d}\tau$, aproximada mediante la regla del trapecio. Se evaporan 26,99 kg/m² por cada cara expuesta, con un error máximo de solo 1,24 % entre ambas curvas. Esta discrepancia aparece al inicio del secado al discretizar la condición superficial sin incluir el almacenamiento en la semicelda del borde ($\Delta x/2$), y por lo tanto confirma la conservación de masa del modelo ([Figura 5](figuras/05_balance_masa.png))).

### 5.3 Independencia de grilla

Para asegurar que la solución no dependa de la resolución de la malla, se simuló el caso base con $N$ = 5, 10, 20, 40 y 60 nodos, comparando el tiempo necesario para alcanzar el límite legal (t<sub>25%</sub>) y tomando $N = 60$ como referencia. Además, se verificó la sensibilidad temporal reduciendo $\text{Fo}_c$ a la mitad (0,2 versus 0,4 iniciales) para $N = 20$.

| Nodos (N) | Δx (mm) | t<sub>25%</sub> (días) | Error relativo vs. N = 60 (%) |
|---|---|---|---|
| 5 | 12,50 | 194,76 | 0,857 |
| 10 | 5,56 | 193,45 | 0,181 |
| 20 | 2,63 | 193,11 | 0,003 |
| 40 | 1,28 | 193,11 | 0,002 |
| 60 | 0,85 | 193,10 | 0,000 |

A partir de $N = 20$ ($\Delta x = 2{,}63$ mm, $\Delta t \approx 5{,}9$ h) el tiempo de secado converge con un error de solo 0,003 % respecto a $N = 60$, y al reducir el paso temporal a la mitad ($\text{Fo}_c = 0{,}2$) se obtiene exactamente el mismo valor (193,11 días). Por lo tanto, se elige $N = 20$ como malla de trabajo por dar un buen equilibrio entre precisión y bajo costo computacional (`figuras/03_independencia_grilla.png`).

---

## 6. Instrucciones de ejecución

### 6.1 Requisitos

- **Python** ≥ 3.9 
- Librerías: `numpy`, `scipy`, `matplotlib`
- Jupyter Notebook o JupyterLab (o VS Code con la extensión de Jupyter)

Para instalar las librerías:

```bash
pip install numpy 
pip install scipy
pip install matplotlib
pip install jupyter
```

### 6.2 Ejecución

1. Descargar el repositorio.
2. Abrir `CodigoProyecto.ipynb` en Jupyter.
3. Correr todas las celdas en orden (*Run All*).
4. Las figuras se guardan solas en la carpeta `figuras/`.



### 6.3 Funciones principales

| Función | Qué hace |
|---|---|
| `densidad_vapor_saturado(T)` | Entrega $\rho_{v,\text{sat}}$ |
| `simular(N, L_sim, T_sim, phi_sim, v_sim, D_sim, cb_sup, dias_max, guardar_dias, Fo_c)` | Resuelve el modelo y entrega valores esenciales |
| `humedad_equilibrio(T, h)` | Isoterma: $X_{\text{eq}}(T, \varphi)$ |
| `vapor_superficie(Xs, T, rho_sat)` | Entrega $\rho_{v,i}$ |
| `construir_matriz_A(N, dx, D_sim)` | Construye la matriz tridiagonal $\mathbf{A}$ |
| `coeficiente_convectivo(v, T, Lc)` | Entrega $k_\rho$, Re y Sc |
| `difusividad_T(T_sim)` | Corrige $D_{\text{eff}}$ con la temperatura |
| `dias_hasta_legal(tiempo, X_media)` | Primer día con $\bar{X} \le 0{,}25$ |

### 6.4 Estructura del repositorio

```
├── README.md
├── CodigoProyecto.ipynb         
└── figuras/                     
    ├── 00_esquema.png
    ├── 01_curva_equilibrio.png
    ├── 02_validacion_analitica.png
    ├── 03_independencia_grilla.png
    ├── 04_caso_base.png
    ├── 05_balance_masa.png
    ├── 06_escenarios_chile.png
    └── 07_emisiones_MP.png
```

---

## 7. Gráficos generados y resultados

Las figuras se encuentran en la carpeta [figuras/](figuras/).

### Figura 1 – Curva de equilibrio (`figuras/01_curva_equilibrio.png`)

![Curva de equilibrio](figuras/01_curva_equilibrio.png)



### Figura 2 – Validación analítica (`figuras/02_validacion_analitica.png`)

![Validación](figuras/02_validacion_analitica.png)


### Figura 3 – Independencia de grilla (`figuras/03_independencia_grilla.png`)

![Grilla](figuras/03_independencia_grilla.png)



### Figura 4 – Caso base (`figuras/04_caso_base.png`)

![Caso base](figuras/04_caso_base.png)



### Figura 5 – Flux y balance de masa (`figuras/05_balance_masa.png`)

![Balance](figuras/05_balance_masa.png)


### Figura 6 – Escenarios en Chile (`figuras/06_escenarios_chile.png`)

![Escenarios](figuras/06_escenarios_chile.png)



### Figura 7 – Impacto ambiental (`figuras/07_emisiones_MP.png`)

![Emisiones](figuras/07_emisiones_MP.png)

La curva de equilibrio (Figura 1) muestra que en Temuco en verano la leña puede secarse hasta $X_{\text{eq}} = 13{,}8\ \%$, bajo el límite legal, mientras que en invierno el equilibrio sube a 19,4 %. Las Figuras 2 y 3 validan el código. En la Figura 4, el caso base de una pieza de 10 cm sobre rejilla alcanza el 25 % en 193,1 días. La superficie se seca mucho más rápido que el centro. En la Figura 5, también se verifica el balance de masa con un error de 1,24 %. Por otro lado, la Figura 6 muestra distintos escenarios y como cambian los resultados. Por ultimo, la Figura 7 muestra que quemar leña seca al 25% en vez de húmeda ahorra mucha leña por hogar al año, y reduce las emisiones de $\text{MP}_{2,5}$.

La curva de equilibrio (Figura 1) muestra que en Temuco en verano la leña puede secarse hasta $X_{\text{eq}} = 13{,}8\ \%$, bajo el límite legal, mientras que en invierno el equilibrio sube a 19,4 %. Las Figuras 2 y 3 validan el código. El resultado no cambia desde N = 20 nodos, y la solucion coincide con la analítica. En la Figura 4, el caso base de una pieza de 10 cm sobre una rejilla alcanza el 25 % en 193,1 dias (6,3 meses aproximadamente), lo que calza con el rango reportado por el Ministerio de Energía [7]. La superficie baja rapidamente hacia $X_{\text{eq}}$, mientras el centro sigue húmedo por meses, confirmando que el proceso está controlado por la difusión interna. En la Figura 5, también se verifica el balance de masa con un error de 1,24 %. En la Figura 6, se muestra que el tiempo de secado escala con $L^2/D_{\text{eff}}$: dejar la leña en el suelo lo cuadruplica (770,5 días), el invierno alarga el secado a 345,6 días, un secador pasivo logra que la leña se seque en 82,9 días y partir las piezas de leña a 6 cm lo baja a 69,9 días. Por último, la Figura 7 muestra que quemar leña seca al 25 % en vez de húmeda al 60 % reduce el consumo de 4229 a 3146 kg/año y diminuyen entre 61 % y 67 % las emisiones anuales de MP₂,₅. Por esto, el uso de rejilla, piezas delgadas y secadores pasivos son medidas utiles y positivas para mejorar la calidad del aire en el sur.

---
## 8. Limitaciones
Si bien el modelo reproduce órdenes de magnitud coherentes con la literatura, presenta limitaciones que nacen principalmente de sus supuestos:

1. La difusividad efectiva $D_{\text{eff}}$ se asume independiente del contenido de humedad, cuando en realidad los mecanismos de transporte difieren por sobre y por debajo del punto de saturación de fibras ($X_{\text{fsp}}$).
2. Se utilizan condiciones climáticas constantes por escenario, omitiendo ciclos día y noche, cambios estacionales y fenómenos como la lluvia (que podrían re-humedecerían la pieza).
3. La geometría 1-D ignora la difusión longitudinal por los extremos de la pieza.
4. El supuesto isotérmico desprecia el enfriamiento evaporativo inicial en la superficie.

Como extensiones futuras se propone incorporar una difusividad dependiente de humedad y temperatura $D_{\text{eff}}(X, T)$, incluir en las condiciones de borde series meteorológicas diarias reales de Temuco, mejorar la geometría a un dominio 2-D para piezas cilíndricas y acoplar un balance de energía que permita dimensionar secadores solares pasivos para pequeños productores.

---

## 9. Declaración de uso de IA

Durante la elaboración de este proyecto se utilizaron herramientas de inteligencia artificial como Claude para apoyo en la redacción de código para el esquema físico (a partir de un bosquejo hecho a mano), y Antigravity en la estructuración de comentarios del notebook de Python, en la verificación del formato bibliográfico y en la revisión de claridad de redacción. Toda la redacción, formulación física, selección de parámetros, ejecución numérica, validación y análisis de resultados fue hecha, revisada, comprendida y verificada por las y los integrantes del grupo, quienes asumen total responsabilidad de lo entregado.
---

## 10. Referencias

[1] Ministerio de Energía. (2016). *Conoce más de la Política de Uso de la Leña y sus derivados*. Gobierno de Chile. https://energia.gob.cl/noticias/nacional/conoce-mas-de-la-politica-de-uso-de-la-lena-y-sus-derivados

[2] Corporación de Desarrollo Tecnológico (CDT) y Ministerio del Medio Ambiente (MMA). (2015). *Medición del consumo nacional de leña y otros combustibles sólidos derivados de la madera*. https://calefaccionsustentable.mma.gob.cl/wp-content/uploads/2017/09/Medicion-del-consumo-nacional-de-lena-y-otros-combustibles-solidos-derivados-de-la-madera.pdf

[3] Ministerio del Medio Ambiente (MMA). (2014). *Norma de emisión para material particulado, para los artefactos que combustionen o puedan combustionar leña y pellet de madera* (D.S. N° 39). https://normasaire.mma.gob.cl/nambientales/normas-de-emision/norma-de-emision-para-material-particulado-para-los-artefactos-que-combustionen-o-puedan-combustionar-lena-y-pellet-de-madera/

[4] Biblioteca del Congreso Nacional de Chile (BCN). (2022). *Ley N° 21.499: Regula los biocombustibles sólidos*. https://www.bcn.cl/leychile/navegar?i=1183783

[5] Ministerio de Energía. (s.f.). *Ley de Biocombustibles Sólidos: preguntas frecuentes*. https://energia.gob.cl/ley-de-biocombustibles-solidos/preguntas-frecuentes

[6] Omonte, M., Sáez-Carrillo, K., Ananías, R. A., & Valenzuela-Hurtado, L. (2019). Variación del contenido de humedad verde y de la densidad básica de la madera en árboles de *Eucalyptus nitens* con dimensiones aserrables. *Maderas. Ciencia y Tecnología*, 21(3), 413–424. https://doi.org/10.4067/S0718-221X2019005000313

[7] Ministerio de Energía. (2014). *Guía práctica para el buen uso de la leña: Leña seca, leña eficiente*. https://www.energia.gob.cl/sites/default/files/guia_buen_uso_de_la_lena_web.pdf

[8] Ministerio del Medio Ambiente (MMA). (2025). *Decreto Supremo N° 8 de 2023: Plan de Descontaminación Atmosférica por MP2,5 y MP10 para las comunas de Temuco y Padre Las Casas*. https://ppda.mma.gob.cl/araucania/pda-para-las-comunas-de-temuco-y-padre-las-casas/

[9] da Silva, W. P., Silva, C. M. D. P. S., Rodrigues, A. F., & de Figueirêdo, R. M. F. (2015). One-dimensional numerical solution of the diffusion equation to describe wood drying: Comparison with two- and three-dimensional solutions. *Journal of Wood Science*, 61(4), 364–371. https://link.springer.com/article/10.1007/s10086-015-1479-6

[10] Glass, S. V., & Zelinka, S. L. (2010). Moisture relations and physical properties of wood. En *Wood handbook: Wood as an engineering material* (FPL-GTR-190, cap. 4). USDA Forest Service, Forest Products Laboratory. https://research.fs.usda.gov/download/treesearch/37428.pdf

[11] Incropera, F. P., DeWitt, D. P., Bergman, T. L., & Lavine, A. S. (2007). *Fundamentals of heat and mass transfer* (6.ª ed.). John Wiley & Sons.

[12] Servicio Nacional del Consumidor (SERNAC). (2014). *Recomendaciones de compra responsable de leña y Norma Chilena NCh 2907:2005*. Gobierno de Chile.

[13] Triana, M. A. (2001). Factor de conversión de unidades 'estéreo' a m³ para cuantificar volúmenes de leña. Un estudio de caso en el sur de Chile. *Colombia Forestal*, 7(14), 25–32. https://revistas.udistrital.edu.co/index.php/colfor/article/view/3206/4685

[14] Montero, C., Rozas, C., & Picarte, C. (2020). Simulación del secado en madera de *Eucalyptus nitens* usando modelos de difusión bajo condiciones unidimensionales e isotérmicas. *Scientia Forestalis*, 48(126), e2957. https://www.ipef.br/publicacoes/scientia/nr126/2318-1222-scifor-48-126-e2957.pdf

[15] Tutiempo.net. (2021). *Datos climáticos históricos: Estación meteorológica Temuco (SCTC / 857430), febrero y junio de 2021*. https://www.tutiempo.net/clima/ws-857430.html

[16] Krajnc, N. (2015). *Wood fuels handbook*. Food and Agriculture Organization of the United Nations (FAO). http://large.stanford.edu/courses/2017/ph240/timcheck1/docs/fao-krajnc-2015.pdf
