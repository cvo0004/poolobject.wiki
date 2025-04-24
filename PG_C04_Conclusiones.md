## Conclusiones aplicaciones de identificación de defectos Large Class y Long Parameter List

* Conclusión de Large Class: 
Para este proceso de detección se han utilizado las métricas obtenidas por SourceMeter de las clases. El BadSmell Large Class lo hemos detectado con la fórmula de la literatura: NOM + NOF > 20. Como SourceMeter no nos da estas métricas hemos usado las que consideramos equivalentes en la mayoría de los casos, pero con otra nomenclatura, NM y NOA. Tras la realización de la revisión manual de estos casos positivos veo que parece que los datos están falseados en su mayoría. No los quito porque no estoy seguro de cómo hace SourceMeter para considerar cuando es un atributo y cuando no, etc y si tiene en cuenta las clases de las que heredan. Por lo que podría tener una lógica interna, la cual desconozco.

* Conclusión de Long Parameter List:
Para este proceso de detección se han utilizado las métricas obtenidas por SourceMeter de las clases. El BadSmell Large Class lo hemos detectado con la fórmula de la literatura:  NOP > 5. Como SourceMeter no nos da estas métricas hemos usado las que consideramos equivalentes en este caso, pero con otra nomenclatura, NUMPAR > 5. Tras una revisión manual de los métodos observamos que las métricas son correctas y que pasa de 5 parámetros en todos los métodos.  

## Conclusiones aplicaciones de identificación de defectos Switch Statements

Para este proceso de detección de BadSmells he utilizado las métricas obtenidas por SourceMeter de los métodos. El BadSmell es Switch Statements y lo hemos detectado con la fórmula de la literatura: SCC > 10 . SourceMeter no nos da esta métrica, pero he querido utilizar la métrica CC, que si bien no es la complejidad ciclomática estricta se le aproxima muchas veces. 

He podido observar lo siguiente: había ciertos métodos en los que se había calculado esta métrica y daban resultados exagerados de 6 cifras, lo cual es muy improbable. Tras examinar los métodos manualmente hemos visto que calculando la complejidad ciclomática rara vez pasaban de 10. Hemos seleccionado los que la pasaban cumpliendo la fórmula y el resto han sido descartados. Tiene toda la pinta de que SourceMeter no calcula correctamente esta métrica porque había métodos con números muy exagerados de 6 cifras y la gran mayoría con el valor 0. Muy posiblemente entre estos a 0 habría unos cuantos que pasarán de 10 y no han podido ser detectados por el mal funcionamiento de SourceMeter.  

## Conclusiones aplicaciones de identificación de defectos de Feature Envy

Los dos métodos presentan el problema de diseño denominado Feature Envy, que surge cuando un método se aprovecha de manera intensiva de los datos de otras clases, en vez de funcionar principalmente con los datos de su propia clase.  En las situaciones de testProxyConstructor y testSimpleProxyManager, se nota un abuso en el uso de atributos o métodos de una o varias clases externas, lo que indica que una porción de la lógica aplicada en estos métodos podría estar más adecuadamente situada en las clases de las que dependen.  

![imagen](https://github.com/user-attachments/assets/db875c43-4b5f-4bd1-973b-8783508afe50)



Este tipo de diseño suele incrementar el acoplamiento y reducir el encapsulamiento, provocando que las clases se vuelvan excesivamente vinculadas entre ellas y complicando su desarrollo autónomo. Sugerimos una redistribución de responsabilidades como posible mejora, promoviendo una estructura en la que cada clase administre su propia lógica y reduzca la interacción con otras clases al mínimo necesario.

![imagen](https://github.com/user-attachments/assets/0fbf31e1-fac8-477b-a2ad-ce7587d2e791)


## Conclusiones aplicaciones de identificación de defectos del grupo 4

Analizar la experiencia de identificación de defectos mediante herammientas y la necesidad de revisiones humanas por expertos para evitar falsos negativos.  




## Conclusión de general convergencia

Analizar los datos en común 