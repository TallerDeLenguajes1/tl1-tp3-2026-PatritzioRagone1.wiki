# **_¿Qué es una wiki?_**

Una wiki es un espacio de documentación que permite crear y editar páginas con información organizada sobre un proyecto. En GitHub, sirve para ampliar la documentación más allá del archivo README.

***


# **_¿Para qué suele usarse?_**

Se usa para documentar proyectos, dejar guías de uso, explicar decisiones de diseño, guardar teoría, preguntas frecuentes y cualquier información extensa que convenga separar en páginas.

***


# _**MEMORIA DINAMICA Y ESTATICA (DIFERENCIAS): **_

### Memoria Estatica: El tamaño ya esta fijado de antemano, se reserva automaticamente(no se necesita malloc ni free), no es regulable durante la ejecución del programa. 
-Ejemplo: 
char *V[5]

### Memoria Dinamica: Memoria que se reserva durante la ejecución del programa (se utiliza malloc para reservarla y además free para liberarla). Permite adaptarse a la cantidad real de datos, se utiliza cuando no sabemos de antemano cuantos datos habrá. 
-Ejemplo: 
char **V;
V = malloc(cantPersonas * sizeof(char *));

La reserva de memoria depende de la cantida de personas ingresada por el usuario.