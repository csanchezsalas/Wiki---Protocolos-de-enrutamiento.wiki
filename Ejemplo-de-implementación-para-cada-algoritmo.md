**OSPF:** Este protocolo puede dividirse en sub dominios llamados áreas, un enrutador dentro de un área debe mantener una base de datos topológica para el área a la que pertenece y su vez este no tiene información detallada sobre la red topologica fuera de su área, por lo que el tamaño de la base de datos disminuye considerablemente. El algoritmo Dijkstra va a elegir las rutas que vayan generando el menor costo dentro de cada una de las áreas.

![El protocolo OSPF trabaja por áreas.](https://wiki.onosproject.org/download/attachments/4164968/image2016-1-5%2013%3A11%3A43.png?version=1&modificationDate=1451950903825&api=v2)

