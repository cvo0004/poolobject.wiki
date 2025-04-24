En este apartado se presentan un conjunto de entidades de código con defectos identificadas. 
Para la identificación de defectos se utilizan herramientas específicas (InCode y PMD), herramientas de medición y valores umbrales (SourceMeter y RefactorIT) e inspecciones de código manual.

Por cada instancia del defecto identificada se debe crear una fila con la siguiente información:
C1: Nombre del defecto.
C2: Tipo de la entidad [subsistema|clase|método].
C3: Nombre único (cualificado) de la entidad anómala. Un mismo defecto puede involucrar varias entidades, una fila por cada una. 
C4: Rango de líneas de código donde aparece e hiperenlace al código fuente de la entidad del repositorio público  
C5: Conjunto de métricas e intervalos utilizados para su identificación si existen.
C6: Otras consultas aplicadas para la detección.

                         
### Clases con defectos


**Defectos dentro de clases -  Large Class**

| Nombre entidad         | Tipo de entidad   | Nombre único cualificado                                        | Enlace al código                                                                                                                                                     | Métricas utilizadas   | Fórmula de detección            |
|:-----------------------|:------------------|:----------------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------|:--------------------------------|
| Metadata               | Clase             | org.apache.stormcrawler.Metadata                                | [código fuente](https://github.com/apache/incubator-stormcrawler/blob/main/core/src/main/java/org/apache/stormcrawler/Metadata.java)                                | NM = 26.0, NOA = 0.0  | NM + NOA > 20 → 26.0 + 0.0 > 20 |
| JSoupParserBolt        | Clase             | org.apache.stormcrawler.bolt.JSoupParserBolt                    | [código fuente](https://github.com/apache/incubator-stormcrawler/blob/main/core/src/main/java/org/apache/stormcrawler/bolt/JSoupParserBolt.java)                    | NM = 12.0, NOA = 1.0  | NM + NOA > 20 → 12.0 + 1.0 > 20 |
| SimpleFetcherBolt      | Clase             | org.apache.stormcrawler.bolt.SimpleFetcherBolt                  | [código fuente](https://github.com/apache/incubator-stormcrawler/blob/main/core/src/main/java/org/apache/stormcrawler/bolt/SimpleFetcherBolt.java)                  | NM = 12.0, NOA = 1.0  | NM + NOA > 20 → 12.0 + 1.0 > 20 |
| SiteMapParserBoltTest  | Clase             | org.apache.stormcrawler.bolt.SiteMapParserBoltTest              | [código fuente](https://github.com/apache/incubator-stormcrawler/blob/main/core/src/test/java/org/apache/stormcrawler/bolt/SiteMapParserBoltTest.java)              | NM = 26.0, NOA = 1.0  | NM + NOA > 20 → 26.0 + 1.0 > 20 |
| BasicURLNormalizerTest | Clase             | org.apache.stormcrawler.filtering.BasicURLNormalizerTest        | [código fuente](https://github.com/apache/incubator-stormcrawler/blob/main/core/src/test/java/org/apache/stormcrawler/filtering/BasicURLNormalizerTest.java)        | NM = 25.0, NOA = 0.0  | NM + NOA > 20 → 25.0 + 0.0 > 20 |
| ParseFilters           | Clase             | org.apache.stormcrawler.parse.ParseFilters                      | [código fuente](https://github.com/apache/incubator-stormcrawler/blob/main/core/src/main/java/org/apache/stormcrawler/parse/ParseFilters.java)                      | NM = 18.0, NOA = 4.0  | NM + NOA > 20 → 18.0 + 4.0 > 20 |
| CookieConverterTest    | Clase             | org.apache.stormcrawler.util.CookieConverterTest                | [código fuente](https://github.com/apache/incubator-stormcrawler/blob/main/core/src/test/java/org/apache/stormcrawler/util/CookieConverterTest.java)                | NM = 21.0, NOA = 0.0  | NM + NOA > 20 → 21.0 + 0.0 > 20 |
| BasicURLNormalizer     | Clase             | org.apache.stormcrawler.filtering.basic.BasicURLNormalizer      | [código fuente](https://github.com/apache/incubator-stormcrawler/blob/main/core/src/main/java/org/apache/stormcrawler/filtering/basic/BasicURLNormalizer.java)      | NM = 12.0, NOA = 3.0  | NM + NOA > 20 → 12.0 + 3.0 > 20 |
| HttpProtocol           | Clase             | org.apache.stormcrawler.protocol.httpclient.HttpProtocol        | [código fuente](https://github.com/apache/incubator-stormcrawler/blob/main/core/src/main/java/org/apache/stormcrawler/protocol/httpclient/HttpProtocol.java)        | NM = 15.0, NOA = 2.0  | NM + NOA > 20 → 15.0 + 2.0 > 20 |
| HttpProtocol           | Clase             | org.apache.stormcrawler.protocol.okhttp.HttpProtocol            | [código fuente](https://github.com/apache/incubator-stormcrawler/blob/main/core/src/main/java/org/apache/stormcrawler/protocol/okhttp/HttpProtocol.java)            | NM = 12.0, NOA = 2.0  | NM + NOA > 20 → 12.0 + 2.0 > 20 |



**Defectos dentro de clases -  BadSmell 2**

|Nombre del defecto|Tipo de la entidad|Nombre único (cualificado)|Hiperenlace al código|Conjunto de métricas (si existen)|Fórmula aplicada|
|------------------|------------------|--------------------------|---------------------|---------------------------------|----------------|
|            	   |          		  |            				 |         			   |         		                 |                |
|            	   |          		  |            				 |         			   |         		                 |                |
|            	   |          		  |            				 |         			   |         		                 |                |
|            	   |          		  |            				 |         			   |         		                 |                |
|            	   |          		  |            				 |         			   |         		                 |                |
|            	   |          		  |            				 |         			   |         		                 |                |



**Defectos dentro de clases -  Data class**

|Nombre del defecto |Tipo de la entidad |Nombre único (cualificado)                         |Hiperenlace al código				  																												      |Herramienta utilizada         |
|-------------------|-------------------|---------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------|
|SCProxy            |Clase             |org.apache.stormcrawler.proxy.SCProxy               |[código fuente](https://github.com/apache/incubator-stormcrawler/blob/master/core/src/main/java/org/apache/stormcrawler/proxy/SCProxy.java)              |Incode                        |
|Outlink            |Clase             |org.apache.stormcrawler.parse.Outlink               |[código fuente](https://github.com/apache/incubator-stormcrawler/blob/master/core/src/main/java/org/apache/stormcrawler/parse/Outlink.java)              |Incode                        |
|ProtocolResponse   |Clase             |org.apache.stormcrawler.protocol.ProtocolResponse   |[código fuente](https://github.com/apache/incubator-stormcrawler/blob/master/core/src/main/java/org/apache/stormcrawler/protocol/ProtocolResponse.java)  |Incode                        |



### Métodos con defectos


**Defectos dentro de métodos -  Long Parameter List**

| Nombre entidad    | Tipo de entidad | Nombre único cualificado                                                            | Enlace al código                         | Métricas utilizadas   | Fórmula de detección   |
|:------------------|:----------------|:------------------------------------------------------------------------------------|:-----------------------------------------|:----------------------|:-----------------------|
| handleException   | Método          | org.apache.stormcrawler.bolt.JSoupParserBolt.handleException                        | [código fuente](https://github.com/apache/incubator-stormcrawler/blob/main/core/src/main/java/org/apache/stormcrawler/bolt/JSoupParserBolt.java#L432) | NUMPAR = 6.0          | NUMPAR > 5 → 6.0 > 5   |
| SCProxy           | Método          | org.apache.stormcrawler.proxy.SCProxy.SCProxy                                       | [código fuente](https://github.com/apache/incubator-stormcrawler/blob/main/core/src/main/java/org/apache/stormcrawler/proxy/SCProxy.java#L88)         | NUMPAR = 9.0          | NUMPAR > 5 → 9.0 > 5   |
| buildCookieString | Método          | org.apache.stormcrawler.util.CookieConverterTest.buildCookieString                  | [código fuente](https://github.com/apache/incubator-stormcrawler/blob/main/core/src/test/java/org/apache/stormcrawler/util/CookieConverterTest.java#L316)| NUMPAR = 6.0          | NUMPAR > 5 → 6.0 > 5   |
| FilteredProtocol  | Método          | org.apache.stormcrawler.protocol.DelegatorProtocol$FilteredProtocol.FilteredProtocol| [código fuente](https://github.com/apache/incubator-stormcrawler/blob/main/core/src/main/java/org/apache/stormcrawler/protocol/DelegatorProtocol.java#L116) | NUMPAR = 6.0         | NUMPAR > 5 → 6.0 > 5   |






**Defectos dentro de métodos -  Switch Statements**

Ver comentario sobre las métricas obtenidas en la página de conclusiones.

| Nombre entidad           | Tipo de entidad   | Nombre único cualificado                                                                                                                                                             | Enlace al código                                                                                                                                                         | Métricas utilizadas   | Fórmula de detección   |
|:-------------------------|:------------------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------|:-----------------------|
| execute                  | Método            | org.apache.stormcrawler.bolt.JSoupParserBolt.execute(LTuple;)V                                                                                                                       | [código fuente](https://github.com/apache/incubator-stormcrawler/blob/main/core/src/main/java/org/apache/stormcrawler/bolt/JSoupParserBolt.java#L167)                       | CC = 786026           | CC > 10 → 786026 > 10  |
| execute                  | Método            | org.apache.stormcrawler.bolt.SimpleFetcherBolt.execute(LTuple;)V                                                                                                                     | [código fuente](https://github.com/apache/incubator-stormcrawler/blob/main/core/src/main/java/org/apache/stormcrawler/bolt/SimpleFetcherBolt.java#L241)                     | CC = 724138           | CC > 10 → 724138 > 10  |
| filter 				   | Método            | org.apache.stormcrawler.jsoup.LinkParseFilter.filter(LString;[BLorg.jsoup.nodes.Document;LParseResult;)V                                                                             | [código fuente](https://github.com/apache/incubator-stormcrawler/blob/main/core/src/main/java/org/apache/stormcrawler/jsoup/LinkParseFilter.java#L60)                       | CC = 552885           | CC > 10 → 552885 > 10  |
| testRedirects            | Método            | org.apache.stormcrawler.protocol.HttpRobotRulesParserRedirectTest.testRedirects()V                                                                                                   | [código fuente](https://github.com/apache/incubator-stormcrawler/blob/main/core/src/test/java/org/apache/stormcrawler/protocol/HttpRobotRulesParserRedirectTest.java#L106)  | CC = 271132           | CC > 10 → 271132 > 10  |
| run                      | Método            | org.apache.stormcrawler.bolt.FetcherBolt$FetcherThread.run()V                                                                                                                        | [código fuente](https://github.com/apache/incubator-stormcrawler/blob/main/core/src/main/java/org/apache/stormcrawler/bolt/FetcherBolt.java#L471)                           | CC = 694789           | CC > 10 → 694789 > 10  |







**Defectos dentro de métodos -  Feature Envy**

|Nombre del defecto     |Tipo de la entidad|Nombre único (cualificado)                                                                     |Hiperenlace al código                                                                                     |Herramienta utilizada |
|-----------------------|------------------|-----------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|----------------------|
|testSimpleProxyManager |Método            |core.src.test.java.org.apache.stormcrawler.proxy.SingleProxyManagerTest.testSimpleProxyManager | [código fuente](https://github.com/apache/incubator-stormcrawler/blob/main/core/src/test/java/org/apache/stormcrawler/proxy/SingleProxyManagerTest.java#L26) |Incode |
|testProxyConstructor   |Método            |core.src.test.java.org.apache.stormcrawler.proxy.SCProxyTest                                   | [código fuente](https://github.com/apache/incubator-stormcrawler/blob/main/core/src/test/java/org/apache/stormcrawler/proxy/SCProxyTest.java#L25)            |Incode |

