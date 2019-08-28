# Open Shortest Path First (OSPF): 
Particularmente es un protocolo de enrutamiento [link state](https://www.sciencedirect.com/topics/computer-science/link-state-routing-protocol), originalmente fue creado para superar algunas limitaciones presentadas por el protocolo [RIP](https://www.geeksforgeeks.org/routing-information-protocol-rip/), su antecesor. 

La idea general consiste en una serie de routers comunicándose entre ellos para intercambiar información sobre las rutas que conocen y el costo de llegar a ellas.
Cuando muchos routers OSPF son parte de la misma red, la información sobre todas las rutas son conocidas por todos ellos dentro de la red, a esto se le conoce como un **área**; cada router pasa dicha información a los routers OSPF adyacentes, llamados **vecinos**, los cuales se interconectan utilizando **paquetes Hello**.

Los routers OSPF necesitan establecer una relación con un vecino antes de intercambiar actualizaciones de enrutamiento, estos son dinámicamente descubiertos mediante los paquetes Hello desde las interfaces habilitadas en un router OSPF, los mismos son enviados a una dirección [IP multicast](https://www.netcraftsmen.com/protocols-ip-multicast/) (224.0.0.5). 

Los routers OSPF se apoyan en el **costo** para procesar el camino más corto a través de la red, este cálculo se realiza mediante el uso del algoritmo [Djikstra](https://www.sciencedirect.com/topics/computer-science/dijkstra-algorithms)

Por ejemplo el siguiente diagrama representa cinco routers OSPF, el protocolo determina que la ruta óptima para R3 conectar con R5 es a través de R4, ya que la ruta alterna (a través de R1) representa un vínculo extra ergo mayor costo.
![](https://github.com/csanchezsalas/Wiki---Protocolos-de-enrutamiento/blob/master/routersdiagram.JPG)

Inicialmente cuando los routers proveían menos capacidad de procesamiento, para mantener eficiencia y eficacia, cada área no se extendía a conectar más de 50 routers. En sistemas de redes modernos existen áreas que interconectan miles de routers en una sola área.

Aunque la escalabilidad no es la principal razón para implementar múltiples áreas, el concepto sigue siendo útil para establecer "limitaciones" administrativas en una organización, es decir, no todos los routers necesitan saber cada ruta disponible en una red interna ya que esto puede ser configurable.

Otro aspecto importante a destacar es el área 0, también conocido como la **columna vertebral (backbone)**, la misma representa un área que todas las áreas OSPF deben atravesar para llegar a otras áreas OSPF, la razón de este diseño es prevenir "_enciclar_" la comunicación.

![](https://github.com/csanchezsalas/Wiki---Protocolos-de-enrutamiento/blob/master/areasospf.JPG)

El siguiente [video](https://www.youtube.com/watch?v=ouBikCwymVg) explica a detalle el funcionamiento del algoritmo OSPF.


# IGRP (Interior Gateway Routing Protocol):

Particularmente es un protocolo de enrutamiento [distance vector](https://www.sciencedirect.com/topics/computer-science/distance-vector-protocol) desarrollado por sistemas Cisco, como su nombre lo indica utiliza distancia o números de saltos para determinar el mejor camino hacia una red destino, si bien es el mismo propósito básico de un protocolo link state, utiliza diferentes mecanismos para obtener la mejor ruta. Actualmente este protocolo ha quedado obsoleto por su sucesor [EIGRP](https://study-ccna.com/eigrp-overview/) que no es más que una versión optimizada.

Toda la información de enrutamiento y topología, al igual que el protocolo OSPF, se almacena en tres tablas: _Neighbour table, Topology table, Routing table_, además los siguientes campos deben ser completados e idénticos para que se pueda establecer una conexión con un vecino potencial: 
* ASN (autonomous system number)
* Número subnet
* K valores (componentes de métrica).

IGRP es un protocolo que permite [gateways](https://todo-redes.com/equipos-de-redes/gateway-puerta-de-enlace) o compuertas construir su _routing table_ intercambiando información con otras compuertas. Una compuerta inicializa con entradas para todas las redes que están directamente contectadas a ella, obtiene información de las compuertas adyacentes intercambiando la actualización de enrutamiento, entiéndase este término como la información actualizada que contiene cada router, los parámetros de interés están dados por el conjunto de métricas, estas compuertas determinarán la mejor manera de llegar a cada red destino, las métricas utilizadas para esta dinámica son:
* Delay topológico: Hace referencia a la cantidad de tiempo que debe tomar para llegar a 'x' destino a través de ese camino.
* Ancho de banda: Hace referencia a los bits por segundo del link más lento en la ruta.
* Ocupación del canal: Indica cuánto de ancho de banda está siendo utilizado actualmente.
* Confiabilidad: Cuantifica el margen de error, la fracción de paquetes que llegarán a su destino sin daños.

El siguiente [video](https://www.youtube.com/watch?v=QyymlFWDEgM) explica a detalle el funcionamiento del algoritmo EIGRP el cual, como se mencionó anteriormente, consiste en una clase mejorada del protocolo IGRP.

[👈 **Atrás**](https://github.com/csanchezsalas/Wiki---Protocolos-de-enrutamiento/wiki/Vocabulario-auxiliar-(marco-contextual)) &nbsp; &nbsp; &nbsp; [**Adelante** 👉](https://github.com/csanchezsalas/Wiki---Protocolos-de-enrutamiento/wiki/Fortalezas-de-los-algoritmos)