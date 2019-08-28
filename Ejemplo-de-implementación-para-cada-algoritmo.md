**OSPF:** Este protocolo puede dividirse en sub dominios llamados áreas, un enrutador dentro de un área debe mantener una base de datos topológica para el área a la que pertenece y su vez este no tiene información detallada sobre la red topologica fuera de su área, por lo que el tamaño de la base de datos disminuye considerablemente. El algoritmo Dijkstra va a elegir las rutas que vayan generando el menor costo dentro de cada una de las áreas.

![El protocolo OSPF trabaja por áreas.](https://wiki.onosproject.org/download/attachments/4164968/image2016-1-5%2013%3A11%3A43.png?version=1&modificationDate=1451950903825&api=v2)

**IGRP:** A diferencia del protocolo anterior, IGRP funciona más como un árbol donde puede realizar hasta 255 saltos de router, este protocolo es capaz de distinguir entre los diferentes tipos de medios de conexión y los costes asociados a cada uno de ellos y siempre intenta buscar el camino que signifique el menor costo.

![Trabaja por vecinos](https://www.cisco.com/c/dam/en/us/support/docs/ip/enhanced-interior-gateway-routing-protocol-eigrp/13677-19a.gif)

En la imagen anterior el algoritmo para llegar del router E al A, elige la ruta ECA al ser la que tiene el menor peso.

[👈 **Atrás**](https://github.com/csanchezsalas/Wiki---Protocolos-de-enrutamiento/wiki/Fortalezas-de-los-algoritmos) &nbsp; &nbsp; &nbsp; [**Adelante** 👉 ](https://github.com/csanchezsalas/Wiki---Protocolos-de-enrutamiento/wiki/Posibles-usos-para-cada-protocolo)