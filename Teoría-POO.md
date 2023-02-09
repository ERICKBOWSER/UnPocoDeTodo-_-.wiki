### Constructor
Es un método especial que tiene el mismo nombre que la clase y que se encarga de darle un estado inicial a nuestros objetos

***

### Clase
Modelo donde se redactan las características comunes de un grupo de objetos.

La clase define las características comunes de los objetos.

![](https://a.ccdn.es/cnet/contents/media/resources/2013/8/1032876.jpg//937x624cut/)


***

### Objeto
Ejemplar perteneciente a una clase.

Se pueden crear diferentes objetos que pertenezcan a la misma clase.

https://creatividadcodificada.com/wp-content/uploads/2019/07/clase-objeto.jpg


***

### Pseudocódigo
Acceder a propiedades de objeto desde código

Mitad lenguaje humano, mitad lenguaje de programación

Acceder a propiedades:
> `nombreObjeto.propiedad = valor`

Acceder a métodos:
> `nombreObjeto.metodo()`

***

**Instanciar** consiste en la creación de un nuevo objeto a partir de una clase ya existente.

Ejemplo:
> `Coche Ford = new Coche()`

***

### Campos static
De forma normal se crea una copia de cada instancia, esto hace que se pueda almacenar el mismo dato en varias instancias, pero si se necesita que un dato sea único hay que colocar la palabra **static** al momento de crear la variable en la que se va a almacenar el dato. De esta forma hacemos que las instancias compartan esa misma variable.

Se diferencia del resto de variables yendo en cursiva

Ejemplo: `private static tipo nombre = dato`

https://prnt.sc/f2b_jUzllx0a

IMPORTANTE: Para modificar la variable hay que poner el nombre de la clase, ya que la variable pertenece a la clase no al objeto de la clase. No se puede ni llamar ni crear un objeto para llamar a la variable estática. Esto también se aplica a los métodos estáticos.

### Métodos static

Se convierte en un método de clase por lo que no necesita una instancia perteneciente a la clase en la que es definida.

A tener en cuenta: 
* No actúan sobre objetos.

* No acceden a campos de ejemplar(variables/constantes declaradas en la clase), a menos que estas sean también static.

* Modo de uso: `nombreClase.nombreMetodo()`

***

### Sobrecarga de constructores

Consiste en tener varios constructores de la misma clase.

IMPORTANTE: no puede haber 2 constructores a los que se les pase los mismo parámetros. 

https://prnt.sc/bCcWFY0KbZol

***

### this

Cuando se usa dentro de otro constructor, llama a otro constructor de la clase con el que coincida el número de parámetros que se le esta pasando.
Ejemplo: `this(parametro1, parametro2, parametro3)`
https://prnt.sc/0GO1bzqhagDe

### Constructor por defecto

Tiene el mismo nombre que la clase y esta vacío

### toString()

No recibe parámetros.

Muestra los datos, si no se coloca no se muestra nada.

IMPORTANTE: al pasar los datos si se hace con textblock tiene que ser con el especificador **%s**

Link: https://prnt.sc/TB2yX8WmqlD8



