## Previamente

- He participado en el desarrollo de proyectos web usando diversas tecnologías (java, php, nodejs)
- La forma de resolverlos ha sido **centrada en el resultado**
  - Es decir, visionar el producto terminado e ir tras esa visión
  - Al no desarrollar un proceso formal para llegar al producto, un nuevo participante se ve obligado a descubrir el proceso usado por el anterior
    - Dificulta incorporar nueva ayuda
    - Dificulta el mantenimiento
    - Dificulta la extensión
  - Al no tener que explicar el por qué de cada feature, se desarrollan muchos features innecesarios
  - Al no documentar los features, no están todos los requeridos, ni todos los que están han sido requeridos
- Me parece que sería mejor **centrar el desarrollo en el proceso**
  - Es decir, ir formando el proceso necesario para producir el producto de manera sostenible
  - Al desarrollar un proceso formal, cada nuevo participante empieza sobre los hombros de los anteriores
    - Facilita incorporar nueva ayuda
    - Facilita el mantenimiento
    - Facilita la extensión
  - Al explicar el por qué de cada feature, se alienta la discusión crítica y se desarrollan los features realmente necesarios
  - Al documentar los features, están todos los queridos, y todos los que están han sido requeridos
- Cuando el desarrollo es en solitario, se suele avanzar rápidamente hasta cierto nivel de complejidad.
- Cuando el desarrollo es en equipo, una organización trivial permite avanzar hasta cierto nivel de complejidad.
  - Es necesario desarrollar la organización del equipo para poder manejar mayores niveles de complejidad.
    - Por ejemplo, el uso de control de versiones para integrar las contribuciones de código
    - Por ejemplo, el uso de standups meetings para ayudar a difundir el status de los participantes
- Cómo se podría hacer un proceso de desarrollo sostenible?

## Ideas

- Que el desarrollo sea un proceso iterativo, donde se empiece por un núcleo que se va extendiendo agregando capas sucesivas.
- El modelado de la solución podria formar un núcleo lógico que se pueda conectar a diversos contextos de uso usando adaptadores.
  - Adaptadores para test/spec
  - Adaptadores para consola
  - Adaptadores para web
- El modelado de una solución puede empezar por la anotación de los eventos
- Desde los eventos se puede ir hacia procedural, objetos o tablas
- Usar un estilo TDD puede forzar a documentar el proceso

## Este proyecto

- Explora ideas para un proceso de desarrollo
  - que permita manejar la complejidad progresivamente, según se vaya requiriendo
  - que permita extender con facilidad un producto
