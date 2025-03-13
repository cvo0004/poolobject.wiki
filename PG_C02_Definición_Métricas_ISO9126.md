
| Líneas de código     | 						  |
|----------------------|--------------------------| 
| Propósito            | Medir el tamaño del código fuente |
| Método de aplicación | Lectura y análisis del código |
| Medición fórmula     | Cuenta las líneas de código, sin contar comentarios y espacios |
| Interpretación       | A mayor número de líneas más grande es el código, puede implicar mayor número de otras métricas |
| Tipo escala          | Absoluta |
| Tipo medida          | Cuantitativa |
| Fuente de medición   | Código fuente |


| Complejidad ciclomática | 						  |
|----------------------|--------------------------|
| Propósito            | Evaluar la dificultad de comprensión y mantenimiento del código |
| Método de aplicación | Cálculo del número de caminos independientes en el código |
| Medición fórmula     | CC=E-N+2P (E= nº aristas, N= nº nodos, P= componentes conectados) |
| Interpretación       | A valor más alto, más dificultad de comprensión y mantenimiento |
| Tipo escala          | Ratio                    |
| Tipo medida          | Cuantitativa             |
| Fuente de medición   | Estructuras de control dentro del código |


| Duplicación de código| 						  |
|----------------------|--------------------------|
| Propósito            |Detección de código redundante innecesario |
| Método de aplicación |Comparación de partes de código repetidas o similares |
| Medición fórmula     |porcentaje de código duplicado respecto al código total |
| Interpretación       |A porcentaje más alto código menos eficiente y con mayores problemas de mantenibilidad |
| Tipo escala          |Ratio |
| Tipo medida          |Cuantitativa |
| Fuente de medición   |Interpretación del código fuente por herramientas de análisis estático |


| Code Smells          | 						  |
|----------------------|--------------------------|
| Propósito            |Identificar malas practicas en el código |
| Método de aplicación |Se analizan patrones de código con reglas predefinidas |
| Medición fórmula     |Cuenta el número de patrones detectados |
| Interpretación       |A mayor número de detecciones, menos calidad del código |
| Tipo escala          |Ordinal |
| Tipo medida          |Cualitativa |
| Fuente de medición   |El código fuente y las reglas de calidad de código predefinidas |


| Cobertura de código  | 			  |
|----------------------|--------------------------|
| Propósito            |Medir la cantidad de código cubierto por las pruebas |
| Método de aplicación |Ejecución del test con cobertura de código |
| Medición fórmula     |Porcentaje de líneas ejecutadas en pruebas unitarias |
| Interpretación       |A mayor valor mayor cantidad de código testeado |
| Tipo escala          |Ratio |
| Tipo medida          |Cuantitativa |
| Fuente de medición   |Código fuente y código de testeo |


| Deuda técnica        | 			  |
|----------------------|--------------------------|
| Propósito            |Cuantificación del esfuerzo en la corrección de problemas |
| Método de aplicación |Estimación del tiempo necesario para las correcciones |
| Medición fórmula     |Tiempo estimado para corregir problemas |
| Interpretación       |A mayor tiempo, mas problemas a corregir |
| Tipo escala          |Ratio |
| Tipo medida          |Cuantitativa |
| Fuente de medición   |Se basa en otras métricas que denotan fallos |


| Issues               | 			  |
|----------------------|--------------------------|
| Propósito            |Identificar problemas según los estándares |
| Método de aplicación |Análisis con reglas predefinidas |
| Medición fórmula     |Cuenta el número de veces que saltan reglas |
| Interpretación       |A mayor número, mas problemas a corregir |
| Tipo escala          |Discreta |
| Tipo medida          |Cualitativa |
| Fuente de medición   |El código fuente y las reglas de calidad de código predefinidas |
