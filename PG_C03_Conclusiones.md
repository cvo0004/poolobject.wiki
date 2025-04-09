## Conclusiones intervalos de medidas y valores anómalos del iDempiere

El análisis de las métricas de calidad del proyecto iDempiere pone en evidencia un conjunto de valores que superan los umbrales establecidos, lo que refleja una estructura de código con elevada complejidad, clases con múltiples responsabilidades y una interfaz pública demasiado amplia. Destacan especialmente los indicadores WMC (32), NM (15), NPM (7), NLPM (10) y McCC (3), todos por encima de los límites recomendados, lo que sugiere métodos largos, lógicos y poco cohesionados, que dificultan la legibilidad, el testeo y el mantenimiento. Esta situación compromete la escalabilidad y sostenibilidad del sistema a medio y largo plazo. Por tanto, se recomienda realizar una refactorización orientada a reducir la complejidad ciclomática, dividir métodos extensos, limitar la exposición pública de las clases y reforzar el principio de responsabilidad única, con el objetivo de mejorar la calidad interna del software y facilitar su evolución futura.



## Conclusiones intervalos de medidas y valores anómalos del proyecto WukongCRM.
Podemos ver que algunas métricas salen fuera de los valores normales, sobre todo por la parte baja (Q1). Esto significa que hay muchas clases muy simples, con pocos métodos o pocos públicos. Podría deberse a un diseño muy modular, pero también puede ser que muchas clases estén poco desarrolladas o sean muy internas. En cambio, no hay excesos en complejidad, herencia ni número de métodos altos.


## Conclusiones intervalos de medidas y valores anómalos del proyecto Briana-CRM
Presenta métricas que en su mayoría están dentro de los umbrales, lo que indica un diseño sencillo, con pocas clases y métodos, y un bajo acoplamiento.
El desvio en las métricas WMC, RFC, LCOM5 y McCC indican un diseño simple, con bajo número de métodos y baja complejidad.
Bajo CBO, NOC y CBOI,  es una señal bajo acoplamiento entre clases, y de que el proyecto podría estar bien modularizado.
En general, las métricas sugieren un proyecto sencillo, con poco código y clases menos complejas. Sin embargo, también es importante considerar que, debido a la baja cantidad de líneas de código en comparación con las tenidas en cuenta en la media ponderada, el proyecto podría ser muy simple o incluso estar en sus primeras fases de desarrollo.


## Conclusiones intervalos de medidas y valores anómalos del proyecto JavaCRM
En el análisis del proyecto java-crm, algunas métricas salen fuera de los valores normales según los cuartiles calculados en base al tamaño de cada proyecto. La métrica RFC es bastante alta, lo que indica que algunas clases responden a muchos métodos, y eso puede significar que están haciendo demasiadas cosas. También se sale NPM, que mide cuántos métodos públicos hay, y NLPM, que cuenta los públicos definidos en la clase. Estos dos valores son más altos de lo habitual, lo que podría indicar que las clases están muy expuestas y no se está usando bien la encapsulación. Aunque no conozco en profundidad todas estas métricas, parece que el diseño del proyecto puede mejorarse dividiendo algunas clases grandes o limitando los métodos públicos.
Además, sería interesante analizar los valores de estas medidas (umbrales y anómalos) desglosando por autor o tipo de entidad, y también según el tipo de característica (tamaño, complejidad, herencia…).



## Conclusión de general convergencia
Tras observar los resultados finales nos damos cuenta de que en casi todas las métricas obtenemos resultados anómalos, que salen fuera de los umbrales calculados a través de la ponderación sobre líneas de código. Esto es debido principalmente a la diferencia de tamaño entre proyectos. Nos centramos en buscar proyectos similares en cuanto a su ámbito comercial y lenguaje, pero no nos dimos cuenta de que muchas métricas se escapan a los intervalos por esta razón. Tenemos dos proyectos bastante similares en cuanto a tamaño, pero los otros dos son bastante más grandes y hacen que los umbrales se distorsionen bastante y que los proyectos no converjan.<br>
También nos hemos dado cuenta de que todas las métricas basadas en atributos las saca a 0. No estamos seguros si es por la versión gratuita de SourceMeter o por alguna configuración adicional o ejecución de una forma diferente que no hemos hecho.

## Descarga de los archivos excel y pdf con las cuestiones:
[Archivo Excel.](https://raw.githubusercontent.com/wiki/cvo0004/poolobject/ArchivosPG03/PG_C03.xlsx)<br>
[Respuestas a las cuestiones.](https://raw.githubusercontent.com/wiki/cvo0004/poolobject/ArchivosPG03/C03_Preguntas%20de%20reflexión.pdf)