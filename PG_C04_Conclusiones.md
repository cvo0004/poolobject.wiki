## Conclusiones aplicaciones de identificación de defectos del grupo 1

Analizar la experiencia de identificación de defectos mediante herramientas y la necesidad de revisiones humanas por expertos para evitar falsos negativos.  

## Conclusiones aplicaciones de identificación de defectos Switch Statements

Para este proceso de detección de BadSmells he utilizado las métricas obtenidas por SourceMeter de los métodos. El BadSmell es Switch Statements y lo hemos detectado con la fórmula de la literatura: SCC > 10 . SourceMeter no nos da esta métrica, pero he querido utilizar la métrica CC, que si bien no es la complejidad ciclomática estricta se le aproxima muchas veces. 

He podido observar lo siguiente: había ciertos métodos en los que se había calculado esta métrica y daban resultados exagerados de 6 cifras, lo cual es muy improbable. Tras examinar los métodos manualmente hemos visto que calculando la complejidad ciclomática rara vez pasaban de 10. Hemos seleccionado los que la pasaban cumpliendo la fórmula y el resto han sido descartados. Tiene toda la pinta de que SourceMeter no calcula correctamente esta métrica porque había métodos con números muy exagerados de 6 cifras y la gran mayoría con el valor 0. Muy posiblemente entre estos a 0 habría unos cuantos que pasarán de 10 y no han podido ser detectados por el mal funcionamiento de SourceMeter.  

## Conclusiones aplicaciones de identificación de defectos del grupo 3

Analizar la experiencia de identificación de defectos mediante herammientas y la necesidad de revisiones humanas por expertos para evitar falsos negativos. 

## Conclusiones aplicaciones de identificación de defectos del grupo 4

Analizar la experiencia de identificación de defectos mediante herammientas y la necesidad de revisiones humanas por expertos para evitar falsos negativos.  




## Conclusión de general convergencia

Analizar los datos en común 