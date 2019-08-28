
# Fortalezas y características de los protocolos OSPF & IGRP

### OSPF:
* Link State
* Métrica: Costo compuesto de cada router destino (100,000,000/ velocidad de la _interface_)
* Cuenta de saltos (Hop Count): Ninguna (Solo limitado por calidad de red)
* Longitud variable de máscaras subnet.
* Balance de carga por medio de 4 [Equal Cost Paths](https://www.techrepublic.com/article/how-to-configure-equal-cost-multi-path-in-ospf/)
* [Tipos de router y tipos de área](http://www.redescisco.net/sitio/2011/08/11/tipos-de-areas-en-ospf/): Internal, Backbone, ABR, ASBR, Stubby, Not-So-Stubby, Totally Stubby

Las interfaces que soporta el protocolo OSPF son:
 * Punto a Punto
 * Broadcast
 * Non-Broadcast
 * Punto a Multipunto
 * Loopback


### IGRP:
* Distance Vector
* Métrica: Ancho de banda, Delay, Confiabilidad, Carga, [MTU](https://www.lifewire.com/definition-of-mtu-817948)
* Cuenta de saltos (Hop Count): 100
* Máscaras de Subnet fijas
* Balance de carga por medio de 6 Equal or [Unequal Cost Paths](https://blog.ine.com/2009/05/01/understanding-unequal-cost-load-balancing) 

[👈 **Atrás**](https://github.com/csanchezsalas/Wiki---Protocolos-de-enrutamiento/wiki/Explicaci%C3%B3n-sobre-los-protocolos-de-enrutamiento-OSPF-&-IGRP) &nbsp; &nbsp; &nbsp; [**Adelante** 👉](https://github.com/csanchezsalas/Wiki---Protocolos-de-enrutamiento/wiki/Ejemplo-de-implementaci%C3%B3n-para-cada-algoritmo)