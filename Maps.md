Un map encuentra los datos por **equals**

**Clave : Valor**

Link: https://prnt.sc/Th-jtTXOuAiJ

Las claves son únicas.
Los valores se pueden repetir

Ejemplo: `DNI : Persona`

### Clases
* HashMap
* * No Ordenación 
* * Eficiente
* LinkedHashMap
* * Ordenado por inserción
* * Permite ordenación por uso
* * Eficiente lectura
* * Poca eficiente escritura
* TreeMap
* * Ordenado por clave
* * Poco eficiente en todas sus operaciones
* EnumMap
* * Permite enum como claves
* * Muy eficiente
* WeakHashMap
* * Utilizado para crear elementos que vaya borrando el sistema si no se utilizan
* * Muy poco eficiente
* HashTable
* * Considerado obsoleto
* * Utilizado en operaciones de concurrencia
* ConcurrentHashMap
* * Utilizado en concurrencia
* * No permite nulos

IMPORTANTE: la clase con la que se defina es muy importante, ya que determina algo muy importante como el orden de aparición.
IMPORTANTE: el tipo de dato no puede ser primitivo, por ejemplo, si se coloca int da error, habría que colocar Integer.


Link: https://prnt.sc/z-k0lczCMzYt
### Crear un mapa
HashMap<key, value> nombreMapa = new HashMap<key, value>();

Ejemplo: `HashMap<String, Empleado> personal = new HashMap<String, Empleado>();`

### Introducir datos(k, v)

Se hace usando el método **put(k, v)**
Ejemplo: `nombreMapa.put(k, v)`


### Obtener un valor

Se usa el método **get(Objecto key)**

### Modificar un valor

Para ello se sobrescribe el mapa que se quiere modificar, como si se creara por primera vez

https://prnt.sc/qXhJY8id_QUT

### Eliminar map

Se hace con el método **remove()**
Ejemplo: `nombreMapa.remove(key);`





