A continuación se mencionan otros puntos importantes a tener en cuenta:

* Cada endpoint del backend (mapper) realizado tiene una cache de 10 minutos, para evitar pegadas innecesarias

* Se tuvieron que consumir otras APIs para obtener ciertos datos que no estaban en las de resultados y detalles. Estas son: la de categorías, la del precio y la de la descripción

* Se tuvieron que agregar algunos campos a los endpoints requeridos. Estos campos son: la localidad del vendedor en la página de resultados (ya mencionado anteriormente) y las categorías en la página de detalle para poder armar el breadcrumb del ítem

* En el caso del servicio de currency se decidió almacenar la respuesta de la misma en un mapa, para evitar pegadas innecesarias a dicho servicio. Esto se hizo ya que se necesitaba la currency de cada resultado en la página de resultados y generalmente todos estos productos tienen la misma currency. Por lo tanto, mejora notablemente la performance almacenar este resultado en memoria y solamente ir nuevamente al servicio cuando la currency es diferente