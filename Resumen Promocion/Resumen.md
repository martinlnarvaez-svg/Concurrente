## Clase 1

### Concurrencia
- La concurrencia es hacer mas de una tarea simultáneamente, se encuentra tanto en la vida real como en las computadoras
- La concurrencia es necesaria para aprovechar mejor los procesadores multicore. Además pueden mejorar la performance incluso en procesadores monocore. Algunos problemas tienen una solución mas sencilla si lo pensas con concurrencia a que si lo pensaras con una solución secuencial.
### No determinismo
- El determinismo significa que dada una entrada, siempre se va a obtener la misma salida. Por otro lado el NO determinismo significa que de una misma entrada se pueden obtener diferentes salidas
### Objetivos de los sistemas concurrentes
- Ajustar la arquitectura al problema a resolver
- Aumentar la perfomance de los programas
### Procesamiento secuencial, concurrente y concurrente con paralelismo
#### Secuencial
- Se hace una cosa atras de otra. Hasta que N no finaliza, N + 1 no puede realizarse. Establece un orden estricto temporal
#### Concurrente
- Dedica una parte del tiempo a cada tarea, aprovechando tiempos muertos. Todo esto en un solo core. Basicamente compartir tiempo de CPU de un mismo core entre N tareas, por ejemplo via time slicing y los context switch
#### Concurrente con paralelismo
- Hay un multicore. Todos los cores trabajan al mismo tiempo de forma concurrente haciendo cada uno una tarea. El objetico principal es reducil el tiempo de ejecucion
#### Concurrencia
- Se puede decir que es un concepto de software que se puede adaptar a cualquier arquitectura. Un programa concurrente puede ser ejecutado en un monocore o en un multicore
### Programa concurrente
- Un programa concurrente es uno que se compone de 2 o mas procesos que actuan al mismo tiempo para resolver un mismo problema. 
- Los procesos que forman parte de un programa suelen interactuar entre si y comunicarse o sincronizarse
- Son NO determinísticos, lo cual dificulta el debugging
#### Comportamiento de los procesos
- **Independencia**: Pueden ser independientes entre si y no interactuar nunca
- **Cooperacion**: Por el contrario, pueden cooperar entre si, comunicarse y sincronizarse para resolver una tarea comun
- **Competencia**: Pueden competir por uno o mas recursos compartidos
Estas formas pueden combinarse de cualquier manera en un programa concurrente
### Procesos VS Hilos
- Un proceso es un pedazo de una cosa mas grande. Cada proceso tiene su propio espacio de direcciones y recursos. Las bilbiotecas de memoria distribuida trabajan con procesos
- Los hilos son pedazos de un proceso que tienen su propio contador de programa y su pila de ejecución, pero comparten el mismo espacio de direcciones y recursos que su proceso padre. Las bibliotecas de memoria compartida trabajan con hilos
### Memoria Compartida VS Distribuida
- Compartida: Los proceso tienen acceso a un lugar de memoria que comparten. Para evitar pisarse, pueden bloquear o liberar posiciones de memoria. Solo se puede usar en un procesador monocore
- Distribuida: Los procesos están en procesadores separados. Se establece un canal lógico o físico para la transmisión de datos. Los procesos deben saber cuando tienen mensajes para leer y cuando deben enviar mensajes. Se puede usar tanto en un procesador monocore como en un multicore
### Sincornizacion
Sincronización significa conocer información de un proceso para coordinar actividades. Hay 2 formas, un programa concurrente puede usar ambas sin problemas
- Por exclusión mutua: Un proceso bloquea el acceso a un recurso hasta que el termina de utilizarlo. Se utiliza para resolver secciones criticas
- Por condición: Un proceso se duerme hasta que una condición es verdadera
### Interferencia
- Un proceso hace algo que invalida las suposiciones que hizo otro. Casi siempre ocurre por no respetar las secciones criticas utilizando exclusion mutua o sincornizacion por condicion. DEBE EVITARSE SIEMPRE
### Prioridad a un proceso
- Si un proceso tiene mayor prioridad que otro, puede causar la suspensión de otro proceso. También puede obligar a otro proceso a liberar un recurso para el poder usarlo
### Granularidad de una aplicación
- Grano fino: Procesos que se comunican mucho pero realizan pocas actividades cada uno. Se adapta mucho mejor a una arquitectura con muchos cores
- Grano grueso: Pocos procesos que se comunican poco pero realizan actividades grandes cada uno. Se adapta mucho mejor a una arquitectura con pocos cores
### Manejo de recursos compartidos
- Incluye asignación, métodos de acceso, bloqueo, liberación, seguridad y consistencia
- Fairness: Que todos los procesos logren acceder al recurso compartido en forma equitativa, es decir aproximadamente la misma cantidad de tiempo cada uno
### Deadlock
Ocurre cuando hay un bloque, donde 2 o mas procesos se quedan esperando a que el otro libere el recurso compartido, quedando en un loop infinito. Puede ocurrir cuando:
- Existen secciones criticas en la solución
- Los procesos mantienen los recursos que ya adquirieron mientras esperan adquirir mas recursos
- Nadie puede sacarle un recurso a un proceso excepto el mismo
- Existe un ciclo tal que cada proceso tiene un recurso que su sucesor esta esperando acceder
### Problemas asociados a la programacion concurrente
- La necesidad de utilizar mecanismos de exclusión mutua y sincronización agregan complejidad a los programas
- El NO determinismo dificulta en debugging
- El overhead de context switch puede reducir la performance
- Mayor tiempo de desarrollo y puesta a punto. Sobre todo si estamos tratando de paralelizar un algoritmo secuencial
- Dificultad al alinear la solución (grano fino o grueso) a la arquitectura que poseemos
### Concurrencia a nivel de hardware
Debido a que la concurrencia esta limitada a la velocidad del nucleo surgieron los multicore, los cuales incrementan la performance drasticamente
#### Multicores de memoria compartida
- Esquema UMA vs NUMA
- Poseen problemas de sincronizacion y consistencia
#### Multicore de memoria distribuida
- N procesadores conectados entre si via una red
- Cada uno posee su propia memoria, evitando problemas de consistencia
- Los procesadores interactúan entre si solo via pasaje de mensajes