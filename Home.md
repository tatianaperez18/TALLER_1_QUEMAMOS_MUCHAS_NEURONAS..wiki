# TALLER_1_QUEMAMOS_MUCHAS_NEURONAS.

<a href='https://postimg.cc/LnZBsNmk' target='_blank'><img src='https://i.postimg.cc/LnZBsNmk/Sustainable-Badge-Logo.png' border='0' alt='Sustainable-Badge-Logo'/></a>     GRUPO: DEPORTIVO_TAPITAS                            
NOMBRES: Heidy Tatiana Perez, David Andrei Joya Reinel

### bueno empezamos con este repo:b

1. Realice el quiz Python Beginner Quiz (20 preguntas) y adjunte pantallazo con el resultado (mínimo 90% bien).

[![IMG-20230924-WA0005.jpg](https://i.postimg.cc/WbM3Q3JF/IMG-20230924-WA0005.jpg)](https://postimg.cc/nChpmn2p)

2. Realice un programa que lea tres números reales y determine cuál es el mayor.
* para este programa comence con la funcion float() para indicar que estos sean reales, luego con el funcion input(), para que el usuario ingrese el dato en este caso numeros.
* luego, con el condicional if verifica si el primer numero es el mayor respecto a los otros, con el condicional elif para comprobar la siguiente condición si la primera es falsa verifica si el segundo número es el mayor, de lo contrario el número mayor seria el numero 3 imprimiendo el mensaje para cada uno, para que el usuario verifique cual fue el numero mayor.

```pseudocode
print("programa para verificar si dados dos numeros reales el primero es multiplo del segundo")
#Entradas
n_1 = float(input("ingrese el primer numero: "))
n_2 = float(input("ingrese el segundo numero: "))
# proceso
if n_1 % n_2== 0:
    print("el primero es multiplo del segundo")
else:
    print("el primero nunca podria ser multiplo del segundo")
```

[![punto1.png](https://i.postimg.cc/Ssz7qyyX/punto1.png)](https://postimg.cc/R64nLxJ9)

3. Realice un programa que lea un número enteros y determine si es par o impar.

* para este, solo puse el entero que se desea leer y verificar con el condicional if para ver si este número es divisible entre 2 este será para de lo contrario será un número impar y se imprimirá su resultado.

```pseudocode
X = 388

If x%2 == 0:
   Print(x, "es par.")
Else:
   Print(x, "es impar.")
```

[![IMG-20230924-WA0006.jpg](https://i.postimg.cc/285ctqtT/IMG-20230924-WA0006.jpg)](https://postimg.cc/bdK9Dvp2)

4. Realice un programa que lea dos números reales y determine si el primero es múltiplo del segundo.

* para este programa empeze igual con la funcion float(), para determinar que sean reales y la funcion input() para que el usuario ingrese el valor de los dos numeros.
* con siguiente a esto, hallando el modulo del primer numero con el segundo, se puede verificar, si el primer numero es multiplo del segundo, ya que, para que un numero sea multiplo de otro debe ser divisible por ese numero sin dejar un residuo.

```pseudocode
print("programa para leer tres numeros reales y verificar cual de ellos es el mayor")
#Entradas
n_1 = float(input("ingrese el primer numero: "))
n_2 = float(input("ingrese el segundo numero: "))
n_3 = float(input("ingrese el tercer numero: "))
#Proceso
if n_1 >= n_2 and n_1 >= n_3:
    print("el numero mayor es el primer numero que ingresaste")
elif n_2 >= n_1 and n_2 >= n_3: 
    print("el numero mayor es el segundo numero que ingresaste")
else:
    print("el numero mayor es el tercer numero que ingresaste")
```

[![punto2.png](https://i.postimg.cc/pX1f9hp9/punto2.png)](https://postimg.cc/WhgFC4mj)

5. Realice un programa que lea tres números reales y determine si la suma de los dos primeros es mayor, menor o igual que el tercer número.

* En este, le pedí al usuario que ingresará los tres números con la función float para establecer que estos sean reales 
* Declare la variable x para sumar el primero número con el segundo 
* con los condicionales if, elif verifique que la suma sea o menor, mayor o igual al tercer número, luego solo imprimí el resultado del condicional dado. 

```pseudocode
n_1 = float(input("ingrese el primer número: "))
n_2 = float(input("ingrese el segundo número: "))
n_3 = float(input("ingrese el tercer número: "))

X = float(float(n_1)+float(n_2))

If float(x)<float(n_3):
   Print("la suma de", float(n_1), "y", float(n_2), "es menor que", float(n_3))
Else float(x)>float(n_3):
   Print("la suma de", float(n_1), "y", float(n_2), "es mayor que", float(n_3))
Else float(x)==float(n_3):
   Print("la suma de", float(n_1), "y", float(n_2), "es igual que", float(n_3))
```

[![IMG-20230924-WA0007-1.jpg](https://i.postimg.cc/D0ptN1Pk/IMG-20230924-WA0007-1.jpg)](https://postimg.cc/YLgnGGPb)


6. Escriba un programa que solicite al usuario una letra y determine si es una vocal o una consonante.

* para este punto utilice solo la funcion input() ya que no se necesitaban numeros, y solicite al usuario que escribiera la letra para verificarla.
* luego, le indico un método lower() a la letra para que se ejecute siempre en minúscula, así, el usuario lo escriba en mayúscula,  consiguiente a esto, creo la variable if y elif para establecer cada una de las vocales y establezca si esta letra es vocal, si no es así, se comprobara que es consonante. con la "f" dentro de las paréntesis de print la utilice para indicar una cadena y que esta incluyera la variable 'letra' y así, la imprimiera en el texto.

```pseudocode
print("programa para verificar si una letra es vocal o consonante")
#Entradas
letra = input("ingrese la letra para verificarla: ")
letra = letra.lower()
#Proceso
if letra == 'a':
    print(f"{letra} es una vocal.")
elif letra == 'e':
    print(f"{letra} es una vocal.")
elif letra == 'i':
    print(f"{letra} es una vocal.")
elif letra == 'o':
    print(f"{letra} es una vocal.")
elif letra == 'u':
    print(f"{letra} es una vocal.")
else:
    print(f"{letra} es una consonante.")
```
[![punto3.png](https://i.postimg.cc/WbgPfrgr/punto3.png)](https://postimg.cc/vcYj44PH)

```mermaid
graph TD;
  A(inicio) --> B[Ingrese la letra];
  B --> C[letra.lower];
  C --> D(lista de vocales);
  D --> E{la letra se encuentra en la lista de vocales?};
  E --Sí--> F[la letra es una vocal];
  E --No--> G[la letra es una consonante];
  G --> H;
  F --> H(Fin);
```
7. Escriba un programa que pida 5 números reales y calcule las siguientes operaciones:

* El promedio
* La mediana
* El promedio multiplicativo (multiplica todos y luego calcula la raíz de la cantidad de operandos)
* Ordenar los números de forma ascendente
* Ordenar los números de forma descendente
* La potencia del mayor número elevado al menor número
* La raíz cúbica del menor número

* para este punto el usuario dio los 5 numeros y  con esto cree una lista para resolver los puntos dados
* para hallar el promedio sume la lista de los numeros y luego dividi con la funcion len(), determine la cantidad de los elementos de la lista.
* para hallar la mediana primero oreden la lista con la funcion numeros.sort y este me organizo la lista. Luego, si la cantidad de numeros es impar, la mediana sera dada por el valor central de lo contrario la mediana sera el promedio de los dos valores centrales .
* para hallar el promedio multiplicativo solo hice la variables producto multiplicando todos los numeros luego, cree otra variable del promedio_multiplicativo para elevar el producto por la raiz quinta para hallar la raiz del producto transformandolo con la regla matematica del exponente fraccionario.
* para ordenar los numeros de forma ascendente solo utilice la funcion sorted() para que esta me devuelva una lista ordenada 
* para hallar los numeros en forma descendente realice la misma funcion que para la forma ascendente pero le añadi el argumento reverse=True para que este la ordene de manera desendente
* para calcular la potencia  del mayor numero elevada con el menor numero solo declare dos variables para hayar estos numeros con la funcion max y min con la lista dada de esta manera solo halle la potencia con estas dos.
* en ultima instancia para hallar la raiz cubica del menor numero solo utilice la variable ya declara de min y lo eleve a 1/3 de acuerdo a la ley del exponente fraccionario de las leyes de la potenciacion.
* en ultima instancia imprimi todos los valores dados con cadena de f.string para dar el resultado de las variables.
```pseudocode
print("programa para calcular el tiempo dada una distancia con difentes tipos de velocidades")
#Entrada
n_1 = float(input("ingrese el primer numero: "))
n_2 = float(input("ingrese el segundo numero: "))
n_3 = float(input("ingrese el tercer numero: "))
n_4 = float(input("ingrese el cuarto numero: "))
n_5 = float(input("ingrese el quinto numero: "))
numeros = [n_1, n_2, n_3, n_4, n_5]
#proceso
promedio = sum(numeros)/ len(numeros)
numeros.sort()
if len(numeros) % 2 == 0:
    mediana = (numeros[len(numeros) // 2 - 1] + numeros[len(numeros) // 2]) / 2
else:
    mediana = numeros[len(numeros) // 2]
producto = n_1 * n_2 * n_3 * n_4 * n_5 
promedio_multiplicativo = producto ** 1/5
ascendente = sorted(numeros)
descendente = sorted(numeros, reverse=True)
mayor = max(numeros)
menor = min(numeros)
potencia = mayor ** menor
raiz_cubica = menor ** 1/3
print(f"El promedio es {promedio}")
print(f"La mediana es {mediana}")
print(f"El promedio multiplicativo es {promedio_multiplicativo}")
print(f"Los números ordenados de forma ascendente son {ascendente}")
print(f"Los números ordenados de forma descendente son {descendente}")
print(f"Potencia del mayor número elevado al menor número es {potencia}")
print(f"Raíz cúbica del menor número es {raiz_cubica}")
```
[![IMG-20230924-WA0008.jpg](https://i.postimg.cc/FK8tGypM/IMG-20230924-WA0008.jpg)](https://postimg.cc/v1rSZ6ph)

```mermaid
graph TD;
 A(INICIO) --> B[escriba el n_1];
B --> C;
C[escriba el n_2] --> D[escriba el n_3];
D --> E;
E[escriba el n_4] --> F[escriba el n_5];
F --> G;
G[promedio = suma de los números/la cantidad de números] --> H[ordenar los números];
H --> I;
I{la cantidad de números es par?} -- Si --> J;
I -- No --> K[promedio de los dos valores centrales];
J[el numerito del centro] --> L[producto = multiplicar todos los números. ];
K --> L;
L --> M[el promedio multiplicativo = producto ** 1/5];
M --> N;
N[ordenar los números de forma ascendente] --> O[ordenar los números de forma descendente];
O --> P;
P[Hallar número mayor] --> Q[Hallar el número menor];
Q --> R;
R[potencia.mayor = al número mayor ** el número menor] --> S[raíz.cubica.menor = número menor ** 1/3];
S --> T(Fin)
```

8. Escriba un programa al que se le ingrese la frecuencia de una onda en hz y como salida arroje en que parte del espectro electromagnético se encuentra

* Para este punto hice que el usuario pusiera el valor en Hertz (hz) con la funcion float() para que este tambien lo digitara en decimales, luego, le dije al usuario que pusiera el exponente de su numero para asi poder hallar la region del espectro electromagnetico.
* consiguiente a esto declare una variable que multiplicara la frecuencia por 10 y la elevara al numero que indico el usuario.
* luego en el procedimiento con el condicional if y elif verifique que este numero estuviera dentro del rango de cada parte en la que se encuentra el espectro electromagnetico y imprimiera el resultado. 

```pseudocode
print("programa para verificar la frecuencia de una onda en Hertz como entrada y determine en que parte del aspecto electromagnetismo se encuentra")
#Entradas
frecuencia = float(input("ingrese la frecuencia en hertz (hz): "))
exponente = int(input("ingrese el exponente de la frecuencia: "))
exponente_freq = frecuencia * 10 ** exponente
#Proceso
if 3 * 10 ** 4 <=  exponente_freq and 3 * 10 ** 8 >= exponente_freq:
    print(f"la frecuencia de {frecuencia} se encuentra en la region del espectro electromagnetico de la radiofrecuencia.")
elif 3 * 10 ** 8 <  exponente_freq and 3 * 10 ** 11 >= exponente_freq:
    print(f"la frecuencia de {frecuencia} se encuentra en la region del espectro electromagnetico del microondas.")
elif 3 * 10 ** 11 <  exponente_freq and 120 * 10 ** 12 >= exponente_freq:
    print(f"la frecuencia de {frecuencia} se encuentra en la region del espectro electromagnetico de infrarrojos.")
elif 120 * 10 ** 12 <  exponente_freq and 384 * 10 ** 12 >= exponente_freq:
    print(f"la frecuencia de {frecuencia} se encuentra en la region del espectro electromagnetico de la luz visible.")
elif 384 * 10 ** 12 <  exponente_freq and 1.5 * 10 ** 15 >= exponente_freq:
    print(f"la frecuencia de {frecuencia} se encuentra en la region del espectro electromagnetico de ultravioleta.")
elif 1.5 * 10 ** 15 < exponente_freq and 3 * 10 ** 16 >= exponente_freq:
    print(f"la frecuencia de {frecuencia} se encuentra en la region del espectro electromagnetico de los rayos x.")
else:
    print(f"la frecuencia de {frecuencia} se encuentra en la region del espectro electromagnetico de los rayos gama.")
```
[![punto4.png](https://i.postimg.cc/vTbVRxb3/punto4.png)](https://postimg.cc/bDVJkJGt)

9. Escriba un programa que reciba el nombre en minúsculas de un país de América y retorne la ciudad capital, si el país no pertenece al continente debe arrojar país no identificado.

10. Escriba un programa que dada una distancia calcule:

* El tiempo que le tomaría a la luz recorrer la distancia.
* El tiempo que le tomaría al sonido (en el aire) recorrer la distancia.
* El tiempo que le tomaría al vehiculo comercial más veloz recorrer la distancia.
* El tiempo que le tomaría a Bolt recorrer la distancia.

* para este punto indique al usuario que pusiera la distancia en metros e indiqué la velocidad de sonido, luz, vehiculo comercial tome como referencia el Bugatti y la velocidad de Usain Bolt todo en metros por segundo.
* luego halle el tiempo con la formula de la velocidad que es velocidad = distancia/tiempo solo reemplace variables y despeje el tiempo hice la formula para calcular el tiempo de cada uno.
* lo indique con la variable float en todos los tiempos y en la velocidad de Bolt debido a que la indique en decimal para que me pueda arrojar resultados reales de los tiempos.
* en ultimos, solo imprimí el mensaje para cada uno con la cadena f'strings para que incluyera el resultado de la variable de cada uno.

```pseudocode
print("programa para calcular el tiempo dada una distancia con diferentes tipos de velocidades")
#Entradas
distancia = float(input("ingrese la distancia en metros: "))
velocidad_luz = 299792458
velocidad_sonido = 343  
velocidad_vehiculo_comercial = 116
velocidad_bolt = 10.06
velocidad_bolt : float
tiempo_luz : float
tiempo_sonido : float
tiempo_vehiculo_comercial : float
tiempo_bolt : float 
#Proceso
tiempo_luz = distancia / velocidad_luz
tiempo_sonido = distancia / velocidad_sonido   
tiempo_vehiculo_comercial = distancia / velocidad_vehiculo_comercial
tiempo_bolt = distancia / velocidad_bolt   

print(f"El tiempo que le tomaría a la luz es de {tiempo_luz} segundos")
print(f"El tiempo que le tomaría al sonido en el aire es de {tiempo_sonido} segundos")
print(f"El tiempo que le tomaría al vehículo comercial más rápido es de {tiempo_vehiculo_comercial} segundos")
print(f"El tiempo que le tomaría a Usain Bolt es de {tiempo_bolt} segundos")
```
[![punto5.png](https://i.postimg.cc/mZNNgBc0/punto5.png)](https://postimg.cc/XXqy2Mk8)

