## <p align="center"><b> Predicción y segmentación de la pérdida de clientes en un gimnasio </b></p>


### **Introducción**

En el presente proyecto se analizan datos sobre la cadena de gimnasios Model Fitness, con el propósito de saber si los clientes se quedan o se van durante un periódo de tiempo, y así, elaborar una estrategia de retención de clientes.

Para saber si los clientes se quedan o se van, realizaremos un Análisis Exploratorio de los Datos, construiremos un modelo de Regresión Logística y Bosque Aleatorio, para ver que factores impactan la pérdida de clientes.

Además, entrenaremos un modelo K-means, que nos ayudará a decidir que grupos tienen altas tasas de riesgo de irse.

### **Datasets utilizados**

Trabajaremos con el dataset que contiene datos sobre la cancelación de un mes en concreto e información del mes que lo precedía. 

Datos del usuario del mes anterior

- <b>Registro de visitas y compras</b> 
([dataset](https://github.com/AleCuahuizo/pronosticos_y_predicciones/blob/main/gym_churn_us.csv)) 


### **Análisis**

Una vez analizados los datos, tenemos los siguientes resultados más relevantes:

- Las personas que ya llevan tiempo en el gimnasio, la mayoría de los usuarios tienen entre 31 y 33 años aproximadamente, llevan entre 0 a 5 meses en el gym, los usuarios visitan el gimnasio hasta 6 veces por semana y la mayoría gasta entre $ \$100 - \$200$ en otros servicios del gimnasio.

- Se construyen dos modelos para predecir la cancelación de usuarios y se obtiene lo siguiente:
    - **Regresión Logística:**

    Métricas de clasificación de Regresión Logística

	Exactitud: 0.92

	Precisión: 0.85

	Recall: 0.83

    - **Bosque aleatorio:**

    Métricas de clasificación de Random Forest

	Exactitud: 0.92

	Precisión: 0.84

	Recall: 0.82

Las métricas no varían mucho en cada modelo. En este caso, no podemos guiarnos con la exactitud, pues nuestras clases no están equilibradas. 

Podemos decir que el modelo de Regresión Logística es el mejor, pues la métrica Recall es la que tiene un valor más alto (perder un cliente no detectado cuesta dinero). 

- Realizamos un algoritmo K-Means para ver el comportamiento de los usuarios. Utilizamos un dendrograma  para saber cuantos clústeres hay:

<p align="center">
  <img src="clusteres.png">
</p>

Cada clúster nos dice:

- **Clúster 0:**

  Usuarios de 30 años, compras adicionales altas, tienen contratos largos, tienen mucho tiempo restante de contrato, frecuencia media de visitas baja (se puede deber a que llevan poco tiempo en el gimnasio) y Churn bajo (no hay riesgo de irse)

- **Clúster 1:**

    Usuarios de 29 años, contratos cortos, compras adicionales altas, mucho tiempo restante de contrato y Churn alto (riesgo bajo de irse)

- **Clúster 2:** 

    Usuarios de 28 años, contratos cortos, compras adicionales altas y Churn alto (riesgo alto de irse)

- **Clúster 3:**

    Usuarios de 28 años, contratos muy cortos, compras adicionales altas y Churn bajo (riesgo muy alto de irse)
  
- **Clúster 4:**

    Usuarios de 30 años, contratos cortos, compras adicionales muy altas y Churn bajo (no hay riesgo de irse)


## **Conclusión**

Una vez desarrollados y evaluados los modelos, se concluye que el de Regresión Logística es el más adecuado para predecir la probabilidad de cancelación de usuarios activos. Además, permite identificar los factores que influyen en el churn y estimar el riesgo individual de abandono.

Por otro lado, el análisis de segmentación mediante KMeans permitió identificar cinco clústeres de usuarios con comportamientos diferenciados:

- Los grupos 2 y 3 presentan un riesgo elevado de cancelación y comparten características como: contratos de corta duración, compras adicionales moderadas y altos niveles de churn. 

- El grupo 3 tiene una tasa de cancelación del 51.4%, por lo que se recomienda no destinar recursos de retención, sino aplicar estrategias de bajo costo como comunicación moderada con el cliente hasta que este de vaya.

- El grupo 2 tiene una tasa de cancelación del 44.3%, también presenta un riesgo alto, pero puede haber ciertas acciones de marketing para tratar de retener a la mayor parte de estos clientes, por ejemplo, descuentos en mensualidades o promociones en servios adicionales del gimnasio.

- Los grupos 0 y 4 corresponden a los clientes más fieles, tienen contratos largos, mayor tiempo restante de contrato, alta compra de servicios adicionales y bajo riesgo de cancelación. Para seguir reteniéndolos, se pueden aplicar descuentos o beneficios exclusivos por ser clientes que llevan más tiempo.

Finalmente, estos modelos nos permetir predecir el riesgo de irse y observar que características comparten los grupos para poder implementar acciones basadas en los datos y así tener una mejor rentabilidad para la empresa y beneficios para los clientes.

