## Parcial 1 (sin fecha)

Resolver con **_SEMÁFOROS_** el siguiente problema. En un restorán trabajan _C cocineros_ y _M mozos_. De forma repetida, los cocineros preparan un plato y lo dejan listo en la bandeja de platos terminados, mientras que los mozos toman los platos de esta bandeja para repartirlos entre los comensales. Tanto los cocineros como los mozos trabajan de a un plato por vez. Modele el funcionamiento del restorán considerando que la bandeja de platos listos puede almacenar hasta P platos. No es necesario modelar a los comensales ni que los procesos terminen. <br>NOTA: es el problema de productores/consumidores con tamaño de buffer limitado visto en la página 14 de la teoría 4.
~~~

cola bandeja;
sem aviso = 0;
sem mutex = 1;
sem espacio = P;

process cocinero[id: 0..C-1]{
	while(true){
		Plato p = prepararPlato();
		P(espacio);
		P(mutex);
		bandeja.push(p);
		V(mutex);
		V(aviso);
	}
}

process mozo[id: 0..M-1]{
	while(true){
		P(aviso);
		P(mutex);
		Plato p = bandeja.pop();
		V(espacio);
		V(mutex);
		entregarPlato(p);
	}
}

~~~
Resolver con **MONITORES** el siguiente problema. En una planta verificadora de vehículos existen _5 estaciones de verificación_. Hay _75 vehículos_ que van para ser verificados, cada uno conoce el número de estación a la cual debe ir. Cada vehículo se dirige a la estación correspondiente y espera a que lo atiendan. Una vez que le entregan el comprobante de verificación, el vehículo se retira. Considere que en cada estación se atienden a los vehículos de acuerdo con el orden de llegada. <br>_**Nota:**_ maximizar la concurrencia.
~~~

process vehiculo[id: 0..74]{
	int numEstacion = ...;
	Comprobante c;
	
	estacionGestion.atencion(c);
}

Monitor estacionGestion[id: 1..5]{
	cond espera;
	cond trabajar;
	int esperando = 0;
	Comprobante co;
	cond terminado;
	
	procedure atencion(c: OUT Comprobante){
		esperando++;
		signal(trabajar);
		wait(espera);
		c = co;
		signal(terminado);
	}
	
	procedure siguiente(){
		if(esperando == 0) wait(trabajar);
		esperando--;
	}
	
	procedure dejarComprobante(c: IN comprobante){
		co = c;
		signal(espera);
		wait(terminado);
	}
}

process estacion[id: 1..5]{
	estacionGestion[id].siguiente();
	atender();
	estacionGestion[id].dejarComprobante(GenerarComprobante());
}

~~~
Resolver con Pasaje de Mensajes Sincrónicos (**PMS**) el siguiente problema. En un torneo de programación hay _1 organizador_, _N competidores_ y _S supervisores_. El organizador comunica el desafío a resolver a cada competidor. Cuando un competidor cuenta con el desafío a resolver, lo hace y lo entrega para ser evaluado. A continuación, espera a que alguno de los supervisores lo corrija y le indique si está bien. En caso de tener errores, el competidor debe corregirlo y volver a entregar, repitiendo la misma metodología hasta que llegue a la solución esperada. Los supervisores corrigen las entregas respetando el orden en que los competidores van entregando. <br>_**Nota:**_ maximizar la concurrencia y no generar demora innecesaria.
~~~

process Organizador{
	Desafio d;
	int id;
	for i=0; i<N; i++{
		competidor[*] ? pedido(id);
		competidor[id] ! enviarDesafio(d);
	}
}

process competidor[id: 0..N-1]{
	Resolucion r;
	boolean respuesta = false;
	
	organizador!pedido(id);
	organizador?enviarDesafio(Desafio d);
	while(not respuesta){
		r = hacerDesafio(d);
		admin ! enviarResolucion(r,id);
		supervisor[*] ? correcion(respuesta);
	}
}

process admin{
	cola resoluciones;
	Resolucion r;
	int idAux,idAuxSupervisor;
	
	do competidor[*] ? enviarResolucion(r,idAux) -> 
		resoluciones.push(r,idAux);
	[] if(not resoluciones.isEmpty()); supervisor[*] ? siguiente(idAuxSupervisor) ->
		supervisor[idAuxSupervisor] ! recibir(resoluciones.pop());
	od
}

process supervisor[id: 0..S-1]{
	Resolucion r;
	int idAux;
	
	while(true){
		admin ! siguiente(id);
		admin ? recibir(r,idAux);
		boolean respuesta = corregir(d);
		competidor[idAux] ! correccion(respuesta);
	}
}

~~~
Resolver con **ADA** el siguiente problema. Una empresa de venta de calzado cuenta con S sedes. En la oficina central de la empresa se utiliza un sistema que permite controlar el stock de los diferentes modelos, ya que cada sede tiene una base de datos propia. El sistema de control de stock funciona de la siguiente manera: dado un modelo determinado, lo envía a las sedes para que cada una le devuelva la cantidad disponible en ellas; al final del procesamiento, el sistema informa el total de calzados disponibles de dicho modelo. Una vez que se completó el procesamiento de un modelo, se procede a realizar lo mismo con el siguiente modelo. <br>Nota: suponga que existe una función `DevolverStock(modelo, cantidad)` que utiliza cada sede donde recibe como parámetro de entrada el modelo de calzado y retorna como parámetro de salida la cantidad de pares disponibles. Maximizar la concurrencia y no generar demora innecesaria.
~~~

task central is
	entry pedido(modelo: OUT string);
	entry respuesta(cantidad: IN integer);
end central

task type sede;
Vsede: array(0..S-1) of sede;

body type central is
	string m:= ...;
	integer total = 0;
	
	for integer i=0; i<S*2; i++ loop
		SELECT
			accept pedido(modelo: OUT string) do
				modelo:= m;
			end pedido;
		OR
			accept respuesta(cantidad: IN integer) do
				total:= total + cantidad;
			end respuesta;
		end SELECT;
	end loop;
end centeal;

body type sede is
	integer cantidad;
	string modelo;
	
	central.pedido(modelo);
	DevoverStock(modelo,cantidad);
	cantral.respuesta(cantidad);
end sede;

~~~

## Parcial 13-12-22
Resolver con **_SEMÁFOROS_** el siguiente problema. En una fábrica de muebles trabajan _50 empleados_. Al llegar, los empleados forman 10 grupos de 5 personas cada uno, de acuerdo al orden de llegada (los 5 primeros en llegar forman el primer grupo, los 5 siguientes el segundo grupo, y así sucesivamente). Cuando un grupo se ha terminado de formar, todos sus integrantes se ponen a trabajar. Cada grupo debe armar M muebles (cada mueble es armado por un solo empleado); mientras haya muebles por armar en el grupo los empleados los irán resolviendo (cada mueble es armado por un solo empleado). <br>_**Nota**:_ Cada empleado puede tardar distinto tiempo en armar un mueble. Sólo se pueden usar los procesos _“Empleado”_, y todos deben terminar su ejecución. Maximizar la concurrencia.**Nota:** maximizar concurrencia.
~~~

int grupoGeneral = 0;
int empleados = 0;
sem mutex = 1;
sem barrera[10] = (*,0);
sem mutexGrupo[10] = (*,1);
int cantidad[10];

process empleado[id: 0..49]{
	int grupo;
	
	P(mutex);
	grupo = grupoGeneral;
	empleados++;
	if(empleados == 5){
		for i=0; i<4; i++{
			V(barrera[grupo]);
		}
		empleados = 0;
		V(mutex);
	}
	else{
		V(mutex);
		P(barrera[grupo]);
	}
	P(mutexGrupo[grupo]);
	while(cantidad[grupo] < M){
		cantidad[grupo]++;
		V(mutexGrupo[grupo]);
		hacerMueble();
		P(mutexGrupo[grupo]);
	}
	V(mutexGrupo[grupo]);
}

~~~
Resolver con **MONITORES** el siguiente problema. En un comedor estudiantil hay un horno microondas que debe ser usado por _**E estudiantes**_ de acuerdo con el orden de llegada. Cuando el estudiante accede al horno, lo usa y luego se retira para dejar al siguiente. _**Nota:**_ cada Estudiante una sólo una vez el horno; los únicos procesos que se pueden usar son los _“estudiantes”_.
~~~

process estudiante[id: 0..E-1]{
	horno.acceder();
	usarHorno();
	horno.salir();
}

monitor horno{
	int esperando = 0;
	cond espera;
	boolean libre = true;
	
	procedure acceder(){
		if(not libre){
			esperando++;
			wait(espera);
		}
		else{
			libre = false;
		}
	}
	
	procedure salir(){
		if(esperando == 0){
			libre = true;
		}
		else{
			signal(espera);
			esperando--;
		}
	}
}

~~~

Resolver con **Pasaje de Mensajes Sincrónicos (PMS)** el siguiente problema. En un comedor estudiantil hay un horno microondas que debe ser usado por _**E estudiantes**_ de acuerdo con el orden de llegada. Cuando el estudiante accede al horno, lo usa y luego se retira para dejar al siguiente. <br>_**Nota:**_ cada Estudiante una sólo una vez el horno.
~~~

process estudiante[id: 0..E-1]{
	admin ! llegue(id);
	horno ? paso();
	usarHorno();
	horno ! salgo();
}

process horno{
	int id;
	
	while(true){	
		admin ! siguiente(id);
		estudiante[id] ! paso();
		estudiante[id] ? salgo(); 
	}
}

process admin{
	cola c;
	int idAux
	
	do
		estudiante[*] ? llegue(idAux) ->
			c.push(id);
		[] if(not c.isEmpty()); horno ? siguiente(id) ->
			id = c.pop();
	od
}

~~~
Resolver con **ADA** el siguiente problema. Se debe controlar el acceso a una base de datos. Existen _**L procesos Lectores**_ y _**E procesos Escritores**_ que trabajan indefinidamente de la siguiente manera:
-  _Escritor:_ intenta acceder para escribir, si no lo logra inmediatamente, espera 1 minuto y vuelve a intentarlo de la misma manera.
- _Lector:_ intenta acceder para leer, si no lo logro en 2 minutos, espera 5 minutos y vuelve a intentarlo de la misma manera.<br>
Un proceso Escritor podrá acceder si no hay ningún otro proceso usando la base de datos; al acceder escribe y sale de la BD. Un proceso Lector podrá acceder si no hay procesos Escritores usando la base de datos; al acceder lee y sale de la BD. Siempre se le debe dar prioridad al pedido de acceso para escribir sobre el pedido de acceso para leer.
~~~

task base is
	entry escribir();
	entry leer();
	entry saleLector();
	entry saleEscritor();
end base;

task type escritor;
Vescritor: array(0..E-1) of escritor;

task type lector;
Vlector: array(0..L-1) of lector;

task body base is
	integer: escritores:= 0;
	
	loop
		SELECT
			WHEN (escritores == 0); accept escribir() ->
				accept saleEscritor();
			end escribir;
		OR
			WHEN (escribir'count == 0); accept leer() ->
				lectores++;
			end leer;
		OR
			accept saleLector() ->
				lectores--;
			end saleLector;
		end SELECT;
	end loop;
end body

task body escritor is
	loop
		SELECT
			base.escribir();
			// escribe
			base.saleEscritor();
		ELSE 
			DELAY 60
		end SELECT;
	end loop;
end escritor;

task body lector is
	loop
		SELECT
			base.leer();
			// lee;
			base.saleLector();
		OR DELAY 120
			DELAY 300;
		end SELECT;
	end loop;
end lector;

~~~

## Parcial 15-12-25
Implemente una solución para el siguiente problema usando **SEMÁFOROS**. Se debe simular el procesamiento de un sistema clasificador de 365 datasets meteorológicos. Todos los datasets se encuentran ya cargados en una estructura de datos. Para procesarla, el sistema dispone de 5 workers que trabajan colaborativamente procesando los datasets de a uno por vez. Cada procesamiento toma exactamente el mismo tiempo y para realizarlo los workers disponen de la función _Procesar(d)_, la cual retorna como resultado un booleano que indica si los datos corresponden a un clima tropical (true) o no (false). De acuerdo con el resultado, cada worker inserta el dataset en una cola de _"tropicales"_ o de _"no-tropicales"_. <br>**Nota:** maximizar concurrencia.
~~~

dataset[365] vector;
cola tropical;
cola noTropical;
sem mutexTropical = 1;
sem mutexNoTropical = 1;

process worker[id: 0..4]{
	dataset d;
	
	parte = 365 / 5;
	extra = 0;
	inicio = id*parte;
	if(id == 4){
		extra = 365 MOD 5; 
	}
	for(i=inicio ;i<parte+extra ; i++){
		d = vector[i];
		boolean ok = Procesar(d);
		if(ok){
			P(mutexTropical);
			tropical.push(d);
			V(mutexTropical);
		}
		else{
			P(mutexNoTropical);
			noTropical.push(d);
			V(mutexNoTropical);
		}
	}
}    


~~~

En el comedor de un establecimiento laboral asisten C comensales. Cada comensal lleva su propio almuerzo y lo calienta usando el único microondas disponible para todos los comensales. El microondas es usado en forma exclusiva por cada comensal de acuerdo con el orden de llegada. Implemente una solución utilizando **SEMÁFOROS** que sólo emplee procesos Comensales. <br>**Nota:** la función _UsarMicroondas()_ le permite calentar el almuerzo al comensal.
~~~

boolean libre = true;
int esperando = 0;
cola c;
sem mutex = 1;
sem paso[C] = (*,0);

proces comensal[id: 0..C-1]{
	P(mutex);
	if(not libre){
		c.push(id);
		esperando++;
		V(mutex);
		P(paso[id]);
	}
	else{
		libre = false;
		V(mutex);
	}
	UsarMicroondas();
	P(mutex);
	if(esperando > 0){
		esperando--;
		V(paso[c.pop()]);
	}
	else{
		libre = true;
	}
	V(mutex);
}

~~~
En un cine se utiliza una terminal para el canje de entradas vendidas en forma anticipada por la web. Existen N asistentes que deben usar la terminal y un Empleado del cine que administra el acceso de acuerdo con el orden dado por la edad (cuando la terminal está libre, deja pasar al de mayor edad de entre los que están esperando por usarla). La terminal sólo puede ser usada por una persona a la vez. Implemente una solución al problema con **MONITORES** utilizando procesos para representar a los Asistentes y al Empleado. <br>**Notas:** existe la función _CanjearEntrada()_ que representa el uso de la terminal; cada asistente conoce su edad mediante la función _obtenerEdad()_.
~~~

process asistente[id: 0..N-1]{
	int edad = obtenerEdad();
	
	admin.llegue(edad,id);
	CanjearEntrada();
	admin.salgo();
}

monitor admin{
	colaOrdenada c;
	cond espera[N];
	cond trabajar;
	cond salio;
	
	procedure llegue(int edad, id){
		c.push(edad,id) //pushea id ordenado segun la edad
		signal(trabajar);
		wait(espera[id]);
	}
	
	procedure salgo(){
		signal(salio);
	}
	
	procedure siguiente(){
		if(c.isEmpty) wait(trabajar);
		signal(espera[c.pop]);
		wait(salio);
	}
}

process empleado{
	int id;
	
	for i=0; i<N; i++{
		admin.siguiente();
	}
}

~~~
En un estadio de fútbol se dará un recital al que asistirán P personas. Para ello, cada asistente debe retirar su entrada en la boletería del estadio presentando su DNI (cada persona retira una única entrada). Los asistentes son atendidos por orden de llegada por un empleado del club que atiende en la boletería. Implemente una solución al problema usando **PMA**, considerando que el empleado realiza tareas administrativas por 15 minutos cuando no hay asistentes para atender. <br>**Notas:** cada persona conoce su DNI mediante la función _obtenerDNI()_; existe la función _obtenerEntrada(dni)_ que le retorna al empleado la entrada para el DNI provisto por argumento; existe la función _realizarTareasAdmin()_ que representa las tareas administrativas que el empleado realiza por 15 minutos.
~~~

chan pedido(integer,integer);
chan respuesta[P](Entrada);

process persona[id: 0..P-1]{
	int DNI = obtenerDNI();
	Entrada e;
	
	send pedido(DNI,id);
	receive respuesta[id](e);
}

process empleado{
	Entrada e;
	int dni,id;
	
	while(true){
		if(empty(pedido)){
			realizarTareasAdmin();
		}
		else{
			receive pedido(dni,id);
			e = obtenerEntrada(dni);
			send respuesta[id](e);
		}
	}
}

~~~
En un estadio de fútbol se dará un recital al que asistirán P personas. Para ello, cada asistente debe retirar su entrada en alguna de las 5 boleterías del estadio presentando su DNI (cada persona retira una única entrada). Los asistentes son atendidos por orden de llegada por alguno de los 5 empleados del club (cada uno atiende una boletería). Implemente una solución usando **PMS**. <br>**Notas:** maximizar la concurrencia. Cada persona conoce su DNI mediante la función _obtenerDNI()_; la función _obtenerEntrada(dni)_ le retorna al empleado la entrada para el DNI provisto por argumento.
~~~

process persona[id: 0..P-1]{
	int DNI = obtenerDNI();
	Entrada e;
	
	admin ! pedido(DNI,id);
	empleado[*] ? respuesta(e);
}

process empleado[id: 0..4]{
	Entrada e;
	int dni,idAux;
	
	while(true){
		admin ! siguiente(id);
		admin ? respuesta(dni,idAux);
		e = obtenerEntrada(dni);
		persona[idAux] ! respuesta(e);
	}
}

process admin{
	cola c;
	int dni,idC,idE
	
	do
		persona[*] ? pedido(dni,idC) ->
			c.push(dni,idC);
		[] if(not c.isEmpty); empleado[*] ? siguiente(idE) ->
			empleado[idE] ! respuesta(c.pop());
	od
}

~~~
Se requiere modelar el acceso a un servidor de procesamiento de alto rendimiento que cuenta con 128 núcleos computacionales. Las tareas se dividen en livianas, medias y pesadas, requiriendo 1, 2, y 3 núcleos computacionales, respectivamente. Suponga que hay una cantidad conocida de tareas (T1 livianas, T2 medias y T3 pesadas) que se ejecutan una única vez. El servidor sólo puede ejecutar una tarea si tiene núcleos computacionales disponibles. Implemente una solución en **ADA** considerando que las tareas medias tienen prioridad sobre las pesadas, y las livianas sobre todas las demás.
~~~

task type liviana;
Vliviana: array(0..T1-1) of liviana;

task type mediana;
Vmediana: array(0..T2-1) of mediana;

task type pesada;
Vpesada: array(0..T3-1) of pesada;

task servidor is
	entry entraLiviana();
	entry entraPesada();
	entry entraMediana();
	entry sale(peso: IN integer);
end servidor

task body servidor is
	integer: restante:= 128;
	
	loop
		SELECT
			WHEN(restante - 1 > -1); accept entraLiviana() do
				restante:= restante -1;
			end entraLiviana;
		OR
			WHEN(restante - 2 > -1 and entraLiviana'count == 0); accept entraMediana do
				restante:= resntate - 2
			end entraMediana;
		OR
			WHEN(restante - 3 > -1 and entraLiviana'count == 0 and entraMediana'count == 0); accept entraPesada do
				restante:= restante - 3;
			end entraPesada;
		OR
			accept sale(peso: IN integer) do
				restante + peso;
			end sale;
		end SELECT
	end loop;
end servidor;

task body liviana is
	servidor.entraLiviana();
	// ejecuta
	servidor.sale(1);
end liviana;

task body mediana is
	servidor.entraMediana();
	// ejecuta
	servidor.sale(2);
end mediana;

task body pesada is
	servidor.entraPesada();
	// ejecuta
	servidor.sale(3);
end pesada;
~~~

## Parcial 1-12-25
Una empresa de software cuenta con un sistema de compilación distribuida para acelerar el procesamiento de proyectos grandes. El sistema dispone de N workers, donde cada worker procesa exactamente un módulo. La compilación de cada módulo es independiente de las demás y la puede realizar cada worker en forma local. Una vez compilado, el worker debe subir su archivo objeto a un servidor de almacenamiento compartido (esta acción tarda un tiempo considerable). Este servidor solo puede ser usado por un worker a la vez, respetando el orden de llegada. La última etapa del proceso (enlace final) solo puede ejecutarse cuando todos los workers ya subieron su archivo al servidor. Una vez que todos los archivos fueron subidos, uno de los workers se ocupa de enlazar el proyecto para generar el ejecutable final (puede ser cualquiera de ellos, pero sólo uno). Implemente una solución al problema con **SEMÁFOROS** utilizando únicamente los procesos worker. <br>**Notas:** maximizar la concurrencia; existe la función _compilarModulo()_ que compila el módulo del worker que la invoca retornando un archivo objeto como resultado; existe la función _subirArchivoObjeto(ao)_ sube el archivo objeto recibido como argumento al servidor compartido; la función _enlazarProyecto()_ retorna el ejecutable final que debe guardarse en una variable compartida llamada _eje_.
~~~

sem mutex = 1;
sem espera[N] = (*,0);
cola esperando;
boolean libre = true;
int terminados = 0;
sem mutexCant = 1;

process worker[id: 0..N-1]{
	archivoObjeto ao = compilarModulo();
	P(mutex);
	if(not libre){
		esperando.push(id);
		V(mutex);
		P(espera[id]);
	}
	else{ 
		libre = false;
		V(mutex);
	}
	subirArchivoObjeto(ao);
	P(mutex);
	terminados++;
	if(not esperando.isEmpty()) V(espera[c.pop]);
	else libre = true;
	V(mutex);
	P(mutexCant);
	terminados++;
	if(termiandos == N) Eje eje = enlazarProyecto();
	V(mutexCant);
}

~~~
En un banco se utiliza un cajero automático para realizar operaciones bancarias. Existen N Clientes que deben usarlo y un Empleado de seguridad que administra el acceso de acuerdo con el orden dado por la edad (cuando el cajero está libre, deja pasar al de mayor edad de entre los que están esperando por entrar). El cajero automático solo puede ser usado por una persona a la vez. Implemente una solución al problema con **MONITORES** utilizando procesos para representar a los Clientes y al Empleado. **Notas:** existe la función _UsarCajero()_ que representa el uso del cajero; cada cliente conoce su edad mediante la función _obtenerEdad()_.
~~~

process cliente[id: 0..N]{
	int edad = obtenerEdad();
	
	admin.paso(id,edad);
	UsarCajero();
	admin.salgo();
}

process empleado{
	
	for i=0; i<N; i++{
		admin.sig();
	}
}

monitor admin{
	colaOrdenada c;
	cond trabajar;
	
	procedure paso(int in id, int in edad){
		c.push(id,edad); //se pushea ordenado segun la edad
		signal(trabajar);
		wait(miTurno[id]);
	}
	
	procedure salgo{
		signal(termino);
	}
	
	procedure sig(){
		if(c.isEmpty) wait(trabajar);
		signal(miTurno[c.pop]);
		wait(termino);
	}
}

~~~
En un estadio de fútbol se dará un recital al que asistirán P personas. Para ello, cada asistente debe retirar su entrada por alguna de las 5 boleterías del estadio presentando su DNI (cada persona retira una única entrada). Los asistentes son atendidos por orden de llegada por alguno de los 5 empleados del club (cada uno atiende una boletería). Implemente una solución al problema usando **PMA**, considerando que los empleados realizan tareas administrativas por 15 minutos cuando no hay asistentes para atender. **Notas:** cada persona conoce su DNI; existe la función _obtenerEntrada(DNI)_ que le retorna al empleado la entrada para el DNI provisto por argumento; existe la función _realizarTareasAdmin()_ que representa las tareas administrativas que el empleado realizad por 15 minutos.
~~~

chan llegada(integer,integer);
chan respuesta[P](Entrada);

process persona[id: 0..P-1]{
	int dni = ...;
	Entrada e;
	
	send llego(dni,id);
	receive respuesta[id](e);
}

process admin{
	int idP, idB, dni;
	cola c;
	
	do
		receive llego(dni,idP) ->
			c.push(idP,dni);
		[] if(not c.isEmpty()); receive sig(idB) ->
			send trabajo[idB](c.pop);
		[] if(c.isEmpty()) receive sig(idB) ->
			send trabajo[idB](-1,-1);
	od
}

process boleteria[id: 0..4]{
	int idAux,dni;
	Entrada e;
	
	while(true){
		send sig(id);
		receive trabajo[id](idAux,dni);
		if( idAux <> -1){
			e = obtenerEntrada(dni);
			send respuesta[idAux](e);
		}
		else realizarTareasAdmin;
	}
}

~~~
Se desea modelar un sistema de recomendaciones para una plataforma de comercio electrónico. El sistema cuenta con 10 motores de recomendación, cada uno de ellos implementando un algoritmo distinto y operando sobre su propio conjunto de datos. Además, existe un Coordinador que genera solicitudes de recomendación y las procesa de manera indefinida. Cada vez que el coordinador genera una solicitud, la envía en paralelo a los 10 motores. Cada motor, al recibir la solicitud, ejecuta la función _Recomendar(solicitud, producto, puntaje)_, la cual retorna el producto recomendado para la solicitud ingresada y un puntaje numérico (de 0 a 100) que indica la relevancia de la recomendación generada. Cuando los 10 motores terminan, el Coordinador debe seleccionar el producto cuya recomendación tenga el mayor puntaje entre todas las recibidas. Luego de decidir la recomendación final, el Coordinador continúa inmediatamente procesando la siguiente solicitud. Implementar una solución de problema en **ADA**. <br>**Notas:** maximizar concurrencia; la función _generarSolicitud()_ genera la siguiente solicitud que se debe procesar; considere que la función Recomendar utilizada por los motores tarda un tiempo considerable.
~~~

task sistema is
	entry solicitar(string: OUT solicitud);
	entry termindo(string: IN producto; integer: IN puntaje);
	entry sig();
end sistema;

task type motor;
Vmotor: array(0..9) of motor;

task body sistema is
	solicitud: s;
	string p,mejorP;
	integer pu,masPu:= -1;
	
	while(true) loop
		s:= generarSolicitud();
		for(i=0; i<20; i++) loop
			SELECT
				accept solicitar(string: out solicitud) do
					solicitud:= s;
				end solicitar;
			OR
				accept terminado(string: IN producto; integer: IN puntaje) do
					p:= producto;
					pu:= puntaje;
					if(pu > masPu) then
						masPu:= pu;
						mejorP:= p;
					end if;
				end terminado;
			end SELECT;
		end loop;
		informar(mejorP); //simulo que guarda/informa el mejor producto para la recomendacion
		for(i=0; i<10; i++) loop
			accept sig();
		end loop;
	end loop;
end sistema;

task body motor is
	solicitud: s;
	string p;
	integer pu;
	
	while(true){
		sistema.solicitar(s);
		Recomendar(s,p,pu);
		sistema.terminado(p,pu);
		sistema.sig();
	}
end motor;

~~~

## Parcial 18-12-23
Resolver con **SEMÁFOROS** el siguiente problema. Se debe simular el uso de una máquina expendedora de gaseosas con capacidad para 100 latas por parte de U usuarios. Además existe un repositor encargado de reponer las latas de la máquina. Los usuarios usan la máquina según el orden de llegada. Cuando les toca usarla, sacan una lata y luego se retiran. En el caso de que la máquina se quede sin latas, entonces le debe avisar al repositor para que cargue nuevamente la máquina en forma completa. Luego de la recarga, saca una lata y se retira. <br>**Nota:** maximizar la concurrencia; mientras se reponen las latas se debe permitir que otros usuarios puedan agregarse a la fila.
~~~

int latas  = ..;
sem sinLatas = 0;
cola c;
int esperando = 0;
sem mutex = 1;
sem seguir = 0;
boolean libre = true

process repositor{
	while(true){
		P(sinLatas);
		latas = 100;
		latas--; // entiendo que el repositor saca una lata cuando termina¿
		V(seguir);
	}
}

process usuario[id: 0..U-1]{
	P(mutex);
	if(not libre){
		c.push(id);
		V(mutex);
		P(espera[id]);
	}
	else{
		libre = false;
		V(mutex);
	}
	if(latas == 0){
		V(sinLatas);
		P(seguir);
	}
	latas--
	P(mutex);
	if(not c.isEmpty) V(espera[c.pop()]);
	else libre = true;
	V(mutex);
}

~~~
Resolver el siguiente problema con **MONITORES**. En una montaña hay 30 escaladores que en una parte de la subida deben utilizar un único paso de a uno a la vez y de acuerdo al orden de llegada al mismo. **Nota:** sólo se pueden utilizar procesos que representen a los escaladores; cada escalador usa sólo una vez el paso.
~~~

process escalador[id: 0..29]{
	admin.llegue(id);
	paso();
	admin.sali();
}

monitor admin{
	boolean libre = true;
	int esperando = 0;
	cond espera[30];
	
	procedure llegue(id){
		if(not libre){
			esperando++;
			wait(espera);
		}
		else{
			libre = false;
		}
	}
	
	procedure sali(){
		if(esperando > 0){
			signal(espera);
			esperando--;
		}
		else{
			libre = true;
		}
	}
}

~~~

Resolver con **PASAJE DE MENSAJES ASINCRÓNICO (PMA)** el siguiente problema. En un negocio de cobros digitales hay P personas que deben pasar por la única caja de cobros para realizar el pago de sus boletas. Las personas son atendidas de acuerdo con el orden de llegada, teniendo prioridad aquellos que deben pagar menos de 5 boletas de los que pagan más. Adicionalmente, las personas embarazadas tienen prioridad sobre los dos casos anteriores. Las personas entregan sus boletas al cajero y el dinero de pago; el cajero les devuelve el vuelto y los recibos de pago.
~~~

chan aviso();
chan embarazadas(Boletas,integer);
chan menosBoletas(Boletas,integer);
chan masBoletas(Boletas,integer);
chan respuesta[P](integer,Recibo);

process persona[id: 0..P-1]{
	boolean embarazada = ...;
	int d,cantBoletas = ...;
	Boletas b;
	Recibo r;
	
	if(embarazada) send embarazadas(b,d,id);
	else if(cantBoletas < 5) send menosBoletas(b,d,id);
	else send masBoletas(b,d,id);
	send aviso();
	receive rta[id](d,r);
}

process cajero{
	int d,id;
	Boletas b;
	Recibo r;
	
	for i=0; i<P; i++{
		receive aviso()
		if(not empty(embarazadas)) -> 
			receive embarazadas(b,d,id);
		[] if(empty(embarazadas) and not empty(menosBoletas)) -> 
			receive menosBoletas(b,d,id);
		[] if(empty(embarazadas) and empty(menosBoletas) and not empty(masBoletas)) -> 
			receive masBoletas(b,d,id);
		fi
		procesar(d,b,r);
		send respuesta[id](dinero,r);
	}
}

~~~
Resolver con **ADA** el siguiente problema. La oficina central de una empresa de venta de indumentaria debe calcular cuántas veces fue vendido cada uno de los artículos de su catálogo. La empresa se compone de 100 sucursales y cada una de ellas maneja su propia base de datos de ventas. La oficina central cuenta con una herramienta que funciona de la siguiente manera: ante la consulta realizada para un artículo determinado, la herramienta envía el identificador del artículo a cada una de las sucursales, para que cada uno de éstas calcule cuántas veces fue vendido en ella. Al final del procesamiento, la herramienta debe conocer cuántas veces fue vendido en total, considerando todas las sucursales. Cuando ha terminado de procesar un artículo comienza con el siguiente (suponga que la herramienta tiene una función _generarArtículo_ que retorna el siguiente ID a consultar). <br>**Nota:** maximizar la concurrencia. Supongo que existe una función _ObtenerVentas(ID)_ que retorna la cantidad de veces que fue vendido el artículo con identificador ID en la base de datos de la sucursal que la llama.
~~~

task central is
	entry pedido(integer: OUT identificador);
	entry termine(integer: IN cantidad);
	entry sig;
end central

task type sucursal;
Vsucursal: array(0..99) of sucursal;

task body central is
	integer: total,id,c;
	
	loop
		id = generarArticulo();
		total:= 0;
		for i=0; i<200; i++ loop
			SELECT
				accept pedido(integer: OUT identificador) do
					identificador = id;
				end pedido;
			OR
				WHEN(pedido'count == 0) -> accept termine(integer IN cantidad) do
					total:= total + cantidad;
				end termine;
			end SELECT;
		end loop;
		for i=0; i<100; i+loop
			accept sig;
		end loop;
	end loop;
end central;

task sucursal is{
	integer id;
	integer cantidad;
	
	loop
		central.pedido(id);
		cantidad = ObtenerVentas(id);
		central.termine(cantidad);
		central.sig;
	end loop;
}

~~~