## Nombres:
_*Jonathan Sangurima*_

### ¿Cuál es la principal diferencia entre next() y nextLine()?
Mi objetivo principal es el de leer la totalidad del texto utilizando una Scanner que puede ser «conectado» a cualquier fuente
Yo siempre prefiero leer la entrada con nextLine() y, a continuación, analizar la cadena.

Utilizando next() sólo devolverá lo que viene antes de un espacio. nextLine() se mueve automáticamente el escáner hacia abajo después de regresar de la línea actual.

Una herramienta útil para analizar los datos de nextLine() sería str.split("\\s+").

String data = scanner.nextLine();

String[] pieces = data.split("\s+");

next() puede leer la entrada sólo hasta el espacio. No puede leer dos palabras separadas por un espacio. También, next() coloca el cursor en la misma línea después de leer la entrada.

nextLine() lee de entrada, incluyendo el espacio entre las palabras (que es, lee hasta el final de la línea de \n). Una vez que la entrada es leer, nextLine() coloca el cursor en la línea siguiente.


Un Scanner rompe su entrada en fichas utilizando un patrón delimitador, que por defecto coincide con el espacio en blanco.
next(): Busca y devuelve el siguiente token completo de este escáner.
nextLine(): Los avances de este escáner pasado de la línea actual y devuelve la entrada que se ha omitido.

Lo que he notado aparte de next() sólo el análisis hasta el espacio donde como nextLine() explora la línea de todo es que siguiente espera hasta que se obtiene un token completo donde como nextLine() no espere a que token completo, cuando nunca ‘\n’ se obtiene(i.e cuando usted presione la tecla entrar) el escáner cursor se mueve a la siguiente línea y devuelve la línea anterior se omiten. No se comprueba para el si usted ha dado completa o no, incluso se tomará una cadena vacía donde como next() no tomar cadena vacía.

next() Devuelve el siguiente token si coincide con el modelo construido a partir de la cadena especificada.
nextLine() los Avances de este escáner pasado de la línea actual y devuelve la entrada que se ha omitido.

En resumen: si usted está ingresando a una matriz de cadena de longitud t, entonces Escáner#nextLine() espera que las líneas t, cada entrada en la matriz de cadena se diferencia de los otros con la tecla enter.Y Escáner#next() seguirá tomando las entradas hasta que pulse enter, pero las tiendas de cadena(palabra) dentro de la matriz, la cual es separada por espacios en blanco.

**nextLine ejemplo:**

import java.util.Scanner;

class TestRevised {

    public void menu() {

        Scanner scanner = new Scanner(System.in);


        System.out.print("Enter a sentence:\t");

        String sentence = scanner.nextLine();


        System.out.print("Enter an index:\t");

        int index = scanner.nextInt();


        System.out.println("\nYour sentence:\t" + sentence);

        System.out.println("Your index:\t" + index);

    }

}


**next ejemplo:**


import java.util.*;

class MyStudentDetails{

    public static void main (String args[]){

        Scanner s = new Scanner(System.in);

        System.out.println("Enter Your Name: ");

        String name = s.next();

        System.out.println("Enter Your Age: ");

        int age = s.nextInt();

        System.out.println("Enter Your E-mail: ");

        String email = s.next();

        System.out.println("Enter Your Address: ");

        String address = s.next();


        System.out.println("Name: "+name);

        System.out.println("Age: "+age);

        System.out.println("E-mail: "+email);

        System.out.println("Address: "+address);

    }

}



