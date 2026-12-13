![](../images/Pasted%20image%2020261212165923.png)

### 1)
1) **Programacion concurrente**: consiste en diseñar un programa compuesto por dos o mas procesos secuenciales que interactuan entre si (comunicandose y sincronizandose) para resolver un problema en comun. Se puede ejecutar tanto en un procesador (usando time-slicing y context switch) como en multiples procesadores. <br>**Programacion paralela**: Implica la ejecucion simultanea y real de esos procesos concurrentes en distintos procesadores o nucleos fisicos al mismo tiempo, con el objetivo principal de reducir el tiempo total de ejecucion
2) **Sincronizacion** es el conocimiento que posee un proceso sobre el estado o las acciones de otro procesa para coordinar sus actividades y restringir el orden de ejecucion. Los tipos de sincronizacion son:
	- **Por exclusion mutua**: Garantiza que, en un instante dado, a los sumo un proceso ejecuta una secuencia de instrucciones sobre un recurso compartido, haciendo que esas acciones se comporten como atomicas
	- **Por condición**: Retrasa o bloquea la ejecución de un procesos hasta que el estado del programa cumpla una condición lógica determinada
	Un ejemplo en donde se usen ambos tipos de sincronizacion puede ser un sistema con un buffer limitado compartido entre productores y consumidores. Se utiliza exclusión mutua para que dos procesos no modifiquen simultáneamente los indices o posiciones del buffer al insertar o extraer elementos, y sincronizacion para que un productor espere si el buffer esta lleno y un consumidor espera si el buffer esta vacio
3) **Comunicación entre procesos** en el intercambio de información y datos entre procesos concurrentes para poder cooperar y coordinar su ejecución
	- **Memoria compartida**: Los procesos comparten un mismo espacio de direcciones y se comunican leyendo y escribiendo variables globales/compartidas
	- **Pasaje de mensajes**: Los procesos no comparten memoria, intercambian datos enviando y recibiendo mensajes a través de canales o redes de comunicación
4) **Programacion distribuida** es aquella en la que los procesos de un programa concurrente no comparten espacio de direcciones y se comunican unicamente mediante el pasaje de mensajes, pensada para ejecutarse sobre arquitecturas donde cada procesador posee su propia memoria local. Las diferencias frente a la memoria compartida son:
	- Medio de interacción: Usa canales y mensajes en lugar de variables globales y compartidas
	- Exclusión mutua y consistencia: Al no existir memoria común, la exclusión mutua sobre los datos locales es implícita y no existen problemas de inconsistencia de cache/memoria compartida
	- Latencia: La transmision de datos a traves de una red de comunicacion suele ser mas lenta que el acceso directo a memoria compartida
### 2)
1) Las 4 propiedades son:
	1) **Exclusion mutua**: En cualquier instante de tiempo, a los sumo un proceso puede estar ejecutando su seccion critica.
		Varios procesos accedan y modifiquen una variable compartida sin sincronizacion atomica. Por ejemplo pueden leer la misma variable en true y entrar a la seccion critica
	2) **Ausencia de deadlock**: Si dos o mas procesos intentan entra a sus secciones criticas al mismo tiempo, al menos uno de ellos debe lograr entrar en un tiempo finito.
		Dos procesos que necesitan dos recursos compartidos para entrar cada uno toma uno distinto primero y espera indefinidamente a que el otro libere el suyo
	3) **Ausencia de demora innecesaria**: Si un proceso intenta entrar a su seccion critica y ningun otro proceso esta dentro ni intentando entrar, el primer proceso no debe ser impedido ni demorado para ingresar
		Un proceso controlado por un temporizador fijo que obliga a esperar antes de habilitar la entrada a la SC
	4) **Eventual entrada**: Todo proceso que intenta entrar a su SC tiene garantizado que, en algun momento fijo, podra ingresar
		Un coordinador que atiende pedidos por prioridad le llegan continuamente pedidos de prioridad alta y el pedido de prioridad baja nunca es atendido
### 3)
La **comunicacion** en monitores se realiza a traves de los procedures publicos de un monitor y a traves del acceso a variables permanentes internas del monitor. <br>La **sincronizacion por exclusion mutua** es implicita y automatica en la entrada y ejecucion de los procedimientos del monitor (solo un proceso a la vez puede estar usando el monitor). <br>La **sincronizacion por condicion** se programa mediante variables condcion (cond vc), las cuales representan colas FIFO de procesos demorados. Cuando un proceso dentro del monitor no debe seguir su ejecucion, ejecuta wait(vc), encolandose en la cola de vc y liberando el monitor. Cuando otro proceso ejecute signal(vc) despierta al primero de la cola y si ejecuta signal_all(vc) a todos los proceso dormidos en vc.<br>**Signal and wait (S&W)**: Cuando un proceso ejecuta un signal(vc) y hay al menos un proceso dormido en vc, el proceso despertador cede inmediatamente el control del monitor al proceso despertado y pasa a esperar para volver a entrar al monitor con los demas.<br>**Signal and continue(S&C)**: Cuando un proceso ejecuta signal(vc) conserva el control del monitor y continua ejecutando hasta salir del mismo o dormirse en un wait. El proceso despertado pasa a competir en la cola de entrada del monitor para reingresar
### 4)
**PMA**: Utiliza canales de tipo mailbox y unidireccionales. Cada canal funciona como una cola FIFO ilimitada de mensajes enviados y aun no recibidos. El envio de mensaje es no bloqueante y la recepcion es bloqueante<br>**PMS**: Utiliza canales implicitos tipo link punto a punto y sin almacenamiento intermedio. Envio y recepcion son bloqueantes<br>**Sentencias**:
- PMA:
	- chan nombre(tipoDato): Declara el canal con el tipo de datos que soporta
	- send nombreCanal(dato): Operacion no bloqueante y atomica que encola una copia del dato al final de la cola de nombreCanal
	- receive nombreCanal(variable): Operacion bloqueante y atomica que extrae el primer mensaje de nombreCanal y asigna sus valores a la variable indicada
	- empty(nombreCanal): Funcion booleana que retorna true si la cola del canal esta vacia y false en caso contrario
- PMS
	- Destino ! puerto(dato): sentencia de salida, bloqueante, dirigida al proceso destino a un puerto x.
	- Fuente ? puerto(variable): sentencia de entrada, bloqueante, en la que el proceso receptor espera en el puerto x un mensaje del proceso fuente
- Además PMS y PMA tienen comunicacion guardada (condicion; comunicacion -> sentencias) dentro de estructuras if o do para evitar bloqueos innecesarios cuando se espera comunicación de múltiples fuentes
### 5)
Las caracteristicas comunes entre RPC y Rendezvous son:
- Ambos son mecanismo de comunicacion bidireccional y sincronica
- El proceso llamador invoca una operacion mediante un call y queda bloqueado hasta que la operacion se ejecuta y se devuelven los resultados
- Combinan una interfaz de tipo procedural con pasaje de mensajes implícito, ocultando detalles de red o canal<br>
Las diferencias son:
- Como se atiende la llamda: En RPC cada invocacion remota a un procedimiento exportado por un modulo suele ser atendida por un nuevo proceso servidor creado para servir ese llamado. En Rendezvous, la invocacion es atentida por un proceso servidor ya existente mediante sentencias de entrada que procesa las llamadas de a una por vez
- Sincronizacion interna: RPC es unicamente un mecanismo de comunicacion, si dentro de un modulo hay varios procesos que comparten variables o recursos, hay que programar aparte la exclusion mutua y la sincronizacion por condicion. Rendezvous integra comunicacion y sincronizacion, el encuentro (rendezvous) entre llamador y servidor sincroniza a ambos durante la ejecucion del cuerpo aceptado.<br>
Los elementos de la comunicacion guardada de Rendezvous "conceptual" que no tiene ADA son:
- En el Rendezvous conceptual, las alternativas de espera/aceptacion pueden incluir expresiones de scheduling (por ejemplo, para ordenar o seleccionar pedidos segun prioridad o criterios sobre los datos) y referenciar parametros formales de las llamadas dentro de las guardas
- El select de ADA no soporta expresiones generales de scheduling sobre las colas de entrada ni permite evaluar condiciones en funcion de los parametros formales de la llamadas antes de aceptarla
### 6)
La sincronizacion en Pthreads:
- Por exclusion mutua: Se maneja mediante variables mutex que actuan como cerrojos con dos estados (locked y unlocked). Para entrar a una SC, el hilo ejecuta pthread_mutex_lock(&mutex) y al salir pthread_mutex_unlock(&mutex). Tambien permite semaforos semaphore.h con las sentencias sem_wait y sem_post
- Sincronizacion por condicion: Se maneja mediante variables de condicion (pthread_cond_t), que permiten suspender un hilo hasta que una condicion logica sobre variables compartidas se vuelva verdadera. Se utiliza principalmente con pthread_cond_wait(&cond, &mutex) para dormirse y con pthread_cond_signal(&cond) (despierta uno) o pthread_cond_broadcast(&cond) (despierta a todos) para notificar cambios de estado<br>
La relacion se da ya que en Pthreads no existen los monitores como tal, sino que hay que emularlos combinando un mutex (que protege la exclusion mutua sobre los datos compartidos) con una o mas variables condicion (pthread_cond_t), implementando disciplina de señalizacion signal and continue

### 7)
- **Send bloqueante sin buffering**: El proceso emisor queda dormido esperando hasta que el receptor ejecute el receive correspondiente
- **Send bloqueante con buffering**: El proceso emisor se bloquea unicamente esperando mientras se copia el valor del mensaje en un buffer intermedio del sistema, una vez copiado, el emisor retorna su ejecucion sin esperar que el receptor haga el receive
- **Send no bloqueante sin buffering**: El emisor inicia el send y continua ejecutando inmediatamente sin esperar al receptor ni copiar a un buffer, mientras el receptor no realize el receive el dato en memoria del emisor esta "inseguro"
- **Send no bloqueante con buffering**: El emisor hace el send y sigue ejecutando de inmediato sin bloquearse mientras el sistema copia el mensaje a un buffer intermedio, el dato solo esta "inseguro" durante el breve instante en que se realiza la copia al buffer
### 8)
- Cada proceso P[i,j] comienza con un valor local incial v, por lo que le max y el min conocidos son v
- Como cada proceso se comunica en cada ronda con sus 8 vecinos, la informacion viaja de a una fila y/o columna
- La distancia maxima entre 2 celdas opuestas es n-1 (si se pudiera comunicar con sus 4 vecinos en lugar de 8 seria 2(n-1))
- Se utiliza PMA para evitar interbloqueos, ya que cada proceso primero envia sus valores actuales a todos sus vecinos y luego recibe los mensajes de cada uno de ellos
~~~

chan valores[N,N](int,int);

process Nodo[i: 1..N; j: 1..N]{
	int minLocal = v, maxLocal = v;       //valor inicial del pixel (i,j)
	int minRec, maxRec;
	bool vecinos[N,N];                    //true si es vecino del Nodo actual
	
	for[r=0; r<N-1; r++]{
		for[f=1 to N; c=1 to N st vecinos[f,c]] send valores[f,c](minLocal,maxLocal);
		for[f=1 to N; c=1 to N st vecinos[f,c]]{
			receive valores[i,j](minRec,maxRec);
			if(minRec < minLocal) minLocal = minRec;
			if(maxRec > maxLocal) maxLocal = maxRec; 
		}
	}
} 

~~~
### 9)
1) Dentro de los for hay un producto, una suma y una asignacion. Los 3 for van de 1 a N.<br>En secuencial (1 procesador) hay n^3 vueltas, osea n^3 productos, n^3 asignaciones y n^3 sumas. 640^3 = 262.144.000 * 3 = 786.432.000 <br>En paralelo con 8 procesadores 786.432.000 / 8 = 98.304.000
2) Por definicion de la catedra para correr un programa de manera secuencial se corre con el procesador mas rapido que haya, asi que se correra con el P7 o P8 (tardan en hacer una vuelta 7 unidades de tiempo), osea tardaran 7 * 640^3 = 1.835.008.000<br>Para el tiempo paralelo todos arrancan al mismo tiempo haciendo n^3/8 vueltas cada uno, osea 32.768.000 vuelatas. P1 y P2 tardan 32.768.000 * 14 = 458.753.000 UT. P3,P4,P5,P6 tardan 32.768.000 * 28 = 917.504.000 UT. P7 y P8 tardan 32.768.000 * 7 = 229.376.00 UT. El tiempo total va a estar dado por el procesador mas lento, osea seria 917.504.000 UT
3) El calculo de speedup dice cuantas veces mas rapido fue el paralelo respecto del secuencial, por lo tanto la cuenta seria TSecuencial/TParalelo (1.835.008.000 / 917.504.000 = 2) <br>Para el calculo de la eficiencia se necesita el speedup optimo, que se calcula haciendo la suma de i= 1 hasta P de potenciaCalculo(i)/PotenciaCalculo(mejor), para este caso tomamos como mejor procesador a, por ejemplo, P7 con potencia 1. Sabiendo esto speedup optimo = 1 * 2 + 1/2 * 2 + 1/4 * 4 = 2 + 1 + 1 = 4. <br>La eficiencia se calcula haciendo speedUp / speedUp optimo = 2/4 = 0,5

![](../images/Pasted%20image%2020261213002157.png)
### 1)
1) Las 4 propiedades necesarias son:
	- Exclusion mutua: A lo sumo un proceso puede estar ejecutando su SC al mismo tiempo. Puede generar inconsistencia/corrupcion de datos compartidos, ya que varios procesos leen y modifican simultaneamente los mismo recursos
	- Ausencia de DeadLock: Si dos o mas procesos intentan entrar a sus SC, alguno de ellos debe lograr ingresar eventualmente. Si no se cumple el sistema se congela
	- Ausencia de demora innecesaria: Si ningun proceso esta ejecutando su SC y hay procesos que desean entrar a ella, la decision de quien entra no puede postergarse indefinidamente ni depender de procesos que esten en su SNC. Si no se cumple puede generar que proceso que quieren entrar a la SC queden bloqueados sin motivo real
	- Entrada eventual: Todo proceso que solicita entrar a su SC debe poder hacerlo en un tiempo finito. Si no se cumple le genera inanicion a un proceso
2) 
	- El ejemplo 1 no cumple con la exclusion mutua (ademas la variable libre es inutil). Admin no espera a que Worker termine su SC para darle paso al siguiente Worker. 
	- El ejemplo 2 no cumple con entrada eventual. Si el worker llega a poner aviso[i] en true antes de que el admin evalue while(not aviso[i]) siempre, nunca incrementa i por lo tanto siempre pasa el mismo worker
	- El ejemplo 3 esta correcto
### 2)
1) Las 3 formas de usar AWAIT son:
	- **Bloqueo condicional <await (B);>**
		- Espera atomicamente hasta que la expresion booleana B sea verdadera, una vez se cumple continua.
		- <await (contador == 0);>
	- **Accion atomica incondicional <S;> o <await (true) S;>**
		- Ejecuta la secuencia de sentencias S en exclusion mutua, sin condicion de espera previa
		- <suma = suma + x;>
	- **Espera condicional + accion atomica <await (B) S;>**
		- Espera hasta que la condicion B sea verdadera y, en el mismo paso atomico en que B se cumple, ejecuta S
		- <await (cant > 0) cant = cant - 1;>
2) La diferencia entre semaforos generales y semaforos binarios es que un semaforo general puede tomar cualquier valor entero no negativo, se utiliza para controlar el acceso a recursos con multiples instancias o para contar eventos pendientes. Un semaforo binario solo puede tomar los valores 0 y 1, se utiliza principalmente para exclusion mutua o señalizacion de eventos unicos. DEFINICION MEDIANTE SENTENCIAS AWAIT:
	- Semaforo general:
		- P(s): <await (s>0) s = s - 1;>
		- V(s): <s = s + 1;>
	- Semaforo binario:
		- P(b): <await (b>0) b = b - 1;>
		- V(b): <await (b<1) b = b + 1:>
3) Signal and continue, al hacer un signal, conserva el control exclusivo del monitor y continua ejecutando hasta salir del procedimiento o dormirse en un wait, ademas cuando se despierta a un proceso dormido pasa a la cola de entrada del monitor para volver a competir por su uso. El signal and wait, al hacer un signal, cede inmediatamente el control al monitor y pasa a esperar en la cola de entrada al monitor, el proceso despertado comienza a ejecutar dentro del monitor inmediatamente a partir de la instruccion siguiente al wait
### 3)
Las diferencias entre PMA y PMS son:
- **Comportamiento del send**: En PMA el send es no bloqueante mientras que en PMS el send es bloqueante
- **Buffering**: PMA supone canales con colas de mensajes donde se almacenan los mensajes enviados y aun no recibidos mientras que en PMS no se posee un buffer de mensajes en los canales, la transferencia ocurre directamente entre emisor y receptor cuando ambos se sincronizan
- **Grado de concurrencia y riesgo de DeadLock**: En PMA ofrece mayor grado de concurrencia al desacoplar tiempos entre emisor y receptor mientras que PMS reduce la concurrencia y presenta mayor probabilidad de deadlock si los pares send/receive no hacen matching en orden adecuado
**La principal ventaja de PMS sobre PMA** es que requiere menos memoria (no tiene colas de almacenamiento de mensajes) y provee sincronizacion p2p implicita.<br>**La principal caracteristica en comun de RPC y Rendezvous que los diferencia de pasaje de mensajes** es que combinan una interfaz procedural (tipo monitor con operaciones exportadas invocadas mediante un call) con comunicacion bidireccional sincronica, el cliente invoca una operacion y queda bloqueado hasta que el servidor la procesa y le devuelve los resutlados por el mismo canal logico
### 4)
Dentro del for Y hay una suma, un producto y dos asignaciones. El for externo se ejecuta 1000/P veces y el interno 1000 veces.
1) Secuencialmente se hacen  1000/1 iteraciones del for externo y 1000 del interno, osea se entra al for interno 1.000.000 de veces, por lo tanto hay 1M sumas, 1M productos y 2M asignaciones<br>Paralelamente con 10 procesadores se hacer 1000/10 iteraciones del for externo y 1000 del interno, osea se entra al for interno 100 * 1000 veces, dando como resultado 100K sumas, 100K productos y 200K asignaciones por cada procesador
2) 
	- P1, P2, P3 y P4 tienen un tiempo total de 2+2+4+8 = 16 UT por vuelta
	- P5, P6, P7 y P8 tienen la mitad de potencia que los anteriores, osea 32 UT por vuelta
	- P9 y P10 son el doble de potentes que los primeros, osea 8 UT por vuelta
	Secuencialmente se toma al procesador mas rapido, por lo tanto se toma a, por ejemplo, P9 y se multiplica por el total de vueltas secuenciales, osea 1.000.000 * 8UT = 8.000.000 UT <br>Paralelamente cada procesador ejecuta la misma carga (100K de vueltas). Dando como resultados de P1 a P4 1.6M de UT, de P5 a P8 3.2M de UT y para P9 y P10 800K de UT. El tiempo total esta determinado por el procesador mas lento, por lo tanto es 3.2M de UT
3) Speedup = Tsecuencial / Tparalelo = 8.000.00 / 3.200.000 = 2.5<br>Speedup optimo = suma de i=1 hasta P de potenciaCalculo(i)/PotenciaCalculo(mejor). Dando como resultado 1 * 2 + 1/2 * 4 + 1/4 * 4 = 5 <br>Eficiencia = speedup / speedup optimo = 2.5 / 5 = 0.5
4) El problema actual es que los procesadores mas rapidos quedan esperando a que los mas lentos terminen, para solucionar eso se podria aplicar un balanceo de carga proporcional a la potencia. Ya que nuestro speedup optimo es 5, dividimos las 1000 columnas por 5 lo que nos da 200 filas, eso le asignaremos a cada unidad de potencia de cada procesador. De P1 a P4 tendrán 100 filas asignadas, de P5 a P8 50 y P9 y P10 tendrán 200.<br>El nuevo calculo seria = filas * columnas * UT :
	- De P1 a P4 = 100 * 1000 * 16 = 1.600.000 UT
	- De P5 a P8 = 50 * 1000 * 32 = 1.600.000 UT
	- P9 y P10 = 200 * 1000 * 8 = 1.600.000 UT<br>El nuevo speedup seria 8.000.00 / 1.6000.000 = 5 y la eficiencia seria speedup (5) / speedup optimo (5) = 1 <- Eficiencia ideal 
![](../images/Pasted%20image%2020261213153250.png)
### 1)
1) 
	- **Concurrencia** es un concepto de software que permite especificar dos o mas programas secuenciales que pueden ejecutarse simultáneamente
	- **Paralelismo** se asocia directamente con la ejecución física simultanea de múltiples tareas en múltiples procesadores, con el objetivo de reducir el tiempo de ejecución total
2) La **sincronizacion** es la posesion de informacion sobre el estado o acciones de otro proceso con el fin de coordinar actividades entre ellos. Los 2 tipos existentes son:
	- **Sincronizacion por exclusion mutua**: Asegura que a lo sumo un unico proceso tenga acceso a un recurso compartido o SC en un instante de tiempo dado
	- **Sincronizacion por condicion**: Permite demorar la ejecucion de un proceso hasta que se cumpla una determinada condicion o estado del programa generado por otro proceso
### 2)
1) Las propiedades son:
	- **Exclusion mutua**: A lo sumo 1 proceso puede estar su SC en un instante de tiempo
	- **Ausencia de DeadLock**: Garantiza que en el sistema no existe un estado alcanzable en el cual dos o mas procesos queden esperando mutuamente de forma indefinida la liberación de recursos o el cumplimiento de condiciones que solo pueden pasar si los propios procesos son liberados
	- **Eventual Entrada**: Garantiza que todos proceso que intenta entrar a su SC, eventualmente lograra hacerlo, evitando que sufra inanicion
	- **Ausencia de demora innecesaria**: Si un proceso intenta entrar a su SC y los demas procesos estan en sus SNC o terminaron, el primer proceso no debe ser impedido de entrar
2) 
	- Ejemplo 1: INCORRECTO. No cumple con la ausencia de deadlock. Los procesos al poner aviso en true pueden llegar al while con todo el vector en true y quedar esperando que alguna posicion del vector cambia, nunca pasara.
	- Ejemplo 2: INCORRECTO. No cumple con exclusion mutua ni ausencia de deadlock. Al trabaja con una cola compartida hay que tener excluir el uso de la misma, ya que el push no es atomico y pueden perderse valores, por lo tanto top(c) no devolvera todos los valores posibles y alguno proceso nunca pasaran de ese while. Ademas el pop tambien puede hacer que mas procesos nunca pasen del while ya que desencolaria su id antes que estos lo puedan leer
	- Ejemplo 3: INCORRECTO. No cumple con la ausencia de demora innecesaria ni con la eventual entrada. En admin la primera instuccion es poner act en 0, esto hace que si los primeros workers son rapidos y siempre piden entrar a la SC los ultimos workers nunca puedan acceder a la suya, esto provoca inanicion y demora innecesaria en caso de que, por ejemplo, no haya workers pidiendo paso hasta el numero 100
	- Ejemplo 4: INCORRECTO. No cumple con la demora innecesaria. Si el ultimo worker llega primero y el primero worker llega ultimo al while, este se quedara esperando para entrar a su SC innecesariamente mucho tiempo
	- Ejemplo 5: INCORRECTO. No cumple con la exclusion mutua. Muchos procesos pueden leer al mismo tiempo que ocupado esta en false y pasar a la SC todos juntos, habria que excluir la lectura de esa variable y la asignacion de la misma
### 3)
1) Los **semaforos generales** pueden tomar valores enteros mayores al 0 y se usan para administrar recursos con multiples instancias o contabilizar eventos, mientras que los **binarios** solo toman 1 o 0 y se usan para exclusion mutua o sincronizacion.
	- Generales:<br>    P(s): <await (s>0) s = s - 1;> <br>    V(s): <s = s + 1;>
	- Binarios: <br>   P(b): <await (b>0) b = b - 1;> <br>   V(b): <await (b<1) b = b + 1;>
2) Con **signal and wait** el proceso que hace el signal se duerme inmediatamente en la cola de entrada al monitor y compite con el resto de procesos para entrar y el proceso despertado continua su ejecucion en la instuccion posterior al wait. Mientras que con el **signal and continue** el proceso que se durmio en un wait queda compitiendo en la cola del wait, una vez llamado pasa competir por el uso del monitor junto al resto de procesos que quieren usarlo, el proceso que hace el signal continua su ejecucion hasta que termina de usar el monitor o se duerme en un wait
### 4)
1) La caracteristica prinicpal que diferencia a rendezvous y RPC del pasaje de mensajes es que combinan una interfaz procedural con comunicacion bidireccional sincronica. <br>Las cosas de la comunicacion guardada de Rendezvous "conceptual" que no se tienen en ADA son:
	- Las guardas en ADA no pueden referenciar a los parametros formales del entry
	- No se puede ordenar o priorizar automáticamente las llamadas pendientes segun una expresion con clausula de scheduling
2) 
~~~

chan valores[N,N](int);

process Nodo[i: 1..N; j: 1..N]{
	int maxLocal = v;       //valor inicial del pixel (i,j)
	int maxRec;
	bool vecinos[N,N];      //true si es vecino del Nodo actual
	
	for[r=0; r<2*(N-1); r++]{
		for[f=1 to N; c=1 to N st vecinos[f,c]] send valores[f,c](maxLocal);
		for[f=1 to N; c=1 to N st vecinos[f,c]]{
			receive valores[i,j](maxRec);
			if(maxRec > maxLocal) maxLocal = maxRec; 
		}
	}
} 

~~~
### 5)
Sabemos que n = 1000, P = 5. P0-P1 tardan 2 mins en la funcion ProcesarDato, P2 1 min y P3-P4 4 mins.<BR>La funcion procesarDato se ejecuta 200 * 5 (for externo, columnas) * 1000 (for interno, filas) = 1.000.000 veces 
1) TSecuencial = tiempo que tarda el procesador mas rapido = 1min * 1.000.000 = 1.000.000 mins<br>Para calcular el tiempo paralelo sabemos que hay 5 procesadores, por lo tanto cada uno ejecutaria procesarDato 200 * 1000 veces = 200.000. Ahora tomamos el tiempo del procesador mas lento y lo multiplicamos = 200.000 * 4 mins = 800.00 mins 
2) SpeedUp = Tsecuencial / Tparalelo = 1.000.000 / 800.000 = 1,25<br>Para la eficiencia precisamos saber el SpeedUp optimo que se calcula dandole una potencia de relativa de 1 al procesador mas potente, osea los tiempos quedarian asi: P2 = 1, P0-P1 = 1/2 y P3-P4 = 1/4. ahora sumamos esos tiempos para obtener el speedUp optimo 1 + 1/2 * 2 + 1/4 * 2 = 2,5. Ahora para calcular la eficiencia hacemos speedUp / speedUp optimo = 1,25 / 2,5 = 0,5
3) Sabemos que nuestro speedUp optimo es 2,5 que corresponden a 1000/2,5 = 400 filas por procesador. Ahora le asignamos la cantidad de filas correspondiente a cada procesador:<br>P0-P1 = 400 * 1/2 = 200 filas cada uno <br>P2 = 400 * 1 = 400 filas<br>P3-P4 = 400 * 1/4 = 100 filas cada uno<br>Ahora calculamos los nuevos tiempos paralelos con la formula filas * columnas * unidades de tiempo<br>P0-P1 = 200 * 1000 * 2mins = 400.000 mins<br>P2 = 400 * 1000 * 1min = 400.000 mins<br>P3-P4 = 100 * 1000 * 4mins = 400.000 mins <br>Calculamos nuestro nuevo speedUp = 1.000.000 / 400.000 = 2,5<br>Ahora nustro nueva eficiencia = 2,5 / 2,5 = 1 <- eficiencia perfecta 