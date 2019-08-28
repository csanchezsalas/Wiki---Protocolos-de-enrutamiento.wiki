**OSPF:** Consiste en un protocolo de enrutamiento link-state, es decir significa que los routers intercambian información con sus vecinos más cercanos. Este protocolo utiliza el algoritmo de dijkstra que ayuda a encontrar la mejor ruta entre un punto a otro, es decir, desde una fuente a un router destino. Este es usualmente utilizado en el transporte de paquetes dentro de largos sistemas autónomos, es muy conocido a nivel industrial y prácticamente todos los enrutadores de nivel empresarial lo admiten.

![El protocolo OSPF trabaja por áreas.](https://wiki.onosproject.org/download/attachments/4164968/image2016-1-5%2013%3A11%3A43.png?version=1&modificationDate=1451950903825&api=v2)

**IGRP:** Este al igual que OSPF funciona perfectamente en sistemas autónomos extensos y en la web hay una extensa discusión de cuál de los dos es mejor sin embargo el IGRP es propiedad de cisco por lo que se restringe mucho más su uso, a diferencia de OSPF que es más open source.

![Trabaja por vecinos](https://www.cisco.com/c/dam/en/us/support/docs/ip/enhanced-interior-gateway-routing-protocol-eigrp/13677-19a.gif)