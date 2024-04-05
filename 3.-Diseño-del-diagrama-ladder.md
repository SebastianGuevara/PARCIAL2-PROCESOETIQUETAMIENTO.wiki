Inicialmente para empezar a realizar el diseño del diagrama ladder según los requerimientos planteados, ya sabiendo que variables vamos a utilizar partiremos paso a paso explicando cada parte del proceso.
Cabe aclarar que para el diseño del diagrama Ladder hay variables adicionales con el fin de poder controlar los pasos del proceso y otros procesos de temporizador y contador. A continuación, la tabla la cual define las variables adicionales:
| Nombre | Tipo |
|--------|------|
| IR1    | BOOL |
| IR2    | BOOL |
| IR3    | BOOL |
| IR4    | BOOL |
| IR5    | BOOL |

# Procesos principales
## Inicio del sistema
![image](https://github.com/SebastianGuevara/PARCIAL2-PROCESOETIQUETAMIENTO/assets/78441763/014ecb59-70ac-4d2b-a18c-70a868933c30)

La anterior imagen muestra la primera parte de nuestro diagrama Ladder, empezando con el contacto STOP, este esté negado ya que lo que queremos es hacer que cuando el operador le de al botón de emergencia todo el proceso pare. Luego esta el contacto START el cual iniciaría con todo el proceso cuando este verdadero. Luego esta el contacto negado IR3, encargado de iniciar nuevamente el proceso. Ahora bien, con el tema de las bobinas, en esta primera etapa se tiene que establecer la banda transportadora, start, IR1 y IR4, y reiniciar el motor de las etiquetas para asegurar que este se encuentre apagado al inicio del proceso. Además, el motivo para que IR1 se prenda es para que pueda seguir con la siguiente etapa.
## Detección de caja
![image](https://github.com/SebastianGuevara/PARCIAL2-PROCESOETIQUETAMIENTO/assets/78441763/bb93cae5-6518-4156-a79c-4a86cd164cec)

Ahora bien, en el diagrama podemos ver el mismo contacto STOP con la misma funcionalidad del punto anterior. Luego de este podemos ver dos contactos en paralelo IR1 y IR4, esto se hizo para controlar que primero tenga que pasar por la anterior etapa para que pueda continuar con esta etapa. Además, más adelante en esta etapa se reinicia IR1 por lo tanto se tiene IR4 que si queda prendido para que siga funcionando el INPUT0. Finalmente tenemos al contacto INPUT0 que sería el sensor, el cual este negado con valor inicial verdadero, ya que el sensor de proximidad que se utilizó en el prototipo funcional funciona con lógica negada, es decir cuando detecta un objeto cerca, el valor digital que devuelve es 0 y cuando no hay objeto devuelve 1. Es por esto que el contacto este negado, ya que necesitamos que el sensor devuelva 1 para que el contacto pueda activar las bobinas posteriores. Cuando las bobinas se activan se reinicia la banda transportadora, ya que, el motor de las etiquetas empieza a funcionar, tambien se prende IR2 con el fin de hacer que la siguiente etapa inicie y finalmente se reinicia IR1.
## Temporización de etiquetamiento
![image](https://github.com/SebastianGuevara/PARCIAL2-PROCESOETIQUETAMIENTO/assets/78441763/31b2c2aa-5f29-4240-aafb-64cd39c1ce68)

Continuando con el proceso, en esta etapa tambien iniciamos con el contacto negado STOP con la misma funcionalidad. Luego se puso IR2 el cual permite asegurarnos que la etapa actual no empiece sin que la anterior etapa haya terminado. Luego tenemos un temporizador que demora 5 segundos, tiempo suficiente para que el motor de las etiquetas despegue la etiqueta del rollo y lo pegue sutilmente en la caja. Cuando el tiempo termina se activan las bobinas, lo que hace que el motor de las etiquetas se apague, la banda transportadora empiece a funcionar, IR2 se resetee y IR3 se activa. Ahora bien, en este proceso IR3 ahora tiene dos funcionalidades, la primera es hacer que el siguiente proceso se active, pero al mismo tiempo activando el primer proceso, tal como se mencionó anteriormente.
## Contador de cajas etiquetadas
![image](https://github.com/SebastianGuevara/PARCIAL2-PROCESOETIQUETAMIENTO/assets/78441763/4829c7d9-ab9d-436b-83a8-a259c4d788b7)

Finalmente, este es la última etapa, básicamente empieza nuevamente con el contacto STOP. Luego sigue con IR3 el cual permite iniciar esta etapa después de la anterior. Ahora si, después de IR3 esta el contador el cual cuando se activa suma uno en uno hasta 2000, el cual es el número de cajas por día. Cuando el contador llega a 2000 activa las bobinas haciendo que START y IR4 se reinicie, provocando la parada del sistema por el día, se para la banda transportador y se asegura que el motor de las etiquetas quede apagado. Cabe aclarar que para que el contador se reinicie se le conecta un contacto START a su pin de R, con el fin de que cada vez que inicie el sistema cada día el contador inicie en 0.
# Procesos secundarios
## Activación de led de funcionamiento
![image](https://github.com/SebastianGuevara/PARCIAL2-PROCESOETIQUETAMIENTO/assets/78441763/8aa12ef4-c6d2-41f7-a636-134814305e5d)


Este proceso secundario únicamente sirve para prender el led indicador del funcionamiento del sistema, de tal forma que este encendido cuando IR4 este activo, pero STOP no este prendido.
## Activación de led de reposo
![image](https://github.com/SebastianGuevara/PARCIAL2-PROCESOETIQUETAMIENTO/assets/78441763/50020dbf-934f-4774-bc53-4c5df66b1a33)

Finalmente, este segundo proceso secundario, principalmente sirve para activar el led que indica que el sistema esta en reposo. Esto se hace mediante dos contactos en paralelos: IR4 y STOP, ya que se necesita asegurar que el sistema este apagado o que STOP este oprimido. Cuando alguna de las dos situaciones anteriores ocurre las bobinas se activan, haciendo que el led de reposo se active, se asegura que la banda transportadora, motor de etiquetado y IR4 se reinicien. Como comentario adicional en este proceso la razón por la cual se añadió IR5 a esta etapa es porque sin este el output 0 no se reiniciaba, no estamos seguros si es por un error del software o por otro motivo.

# Diagrama completo
Finalmente así quedaría todo el diagrama:

INSERTAR DIAGRAMA