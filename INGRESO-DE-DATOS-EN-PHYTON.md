**CONSULTA**

_**Ingreso de datos por teclado en Python**_

**¿Cómo ingresar datos por teclado en Python?**

La entrada de datos en Python es bastante simple  esta se realiza por medio de la función input() que permite obtener texto escrito por teclado. Al llegar a la función, el programa se detiene esperando que se escriba algo y se pulse la tecla (Intro) para mostrar: 
![Captura de pantalla (2)](https://user-images.githubusercontent.com/115740484/204373827-0e6ab83d-594d-4033-8dbd-4eee38ed5c2e.png)
En el ejemplo de la imagen, el usuario escribe su respuesta en una línea distinta a la pregunta porque Python añade un salto de línea al final de cada print().

Si se prefiere que el usuario escriba su respuesta a continuación de la pregunta, se podría utilizar el argumento opcional (end) en la función print(), que indica el carácter o caracteres a utilizar en vez del salto de línea. Para separar la respuesta de la pregunta se ha añadido un espacio al final de la pregunta.
![Captura de pantalla (4)](https://user-images.githubusercontent.com/115740484/204374597-a863d11e-ce4c-4633-af3b-97d7d4807fc2.png)


**Entrada por teclado de un valor numérico**

Ya conocemos la función input() que lee una cadena por teclado. Su único inconveniente es que debemos transformar el valor a numérico si deseamos hacer operaciones con él:
![Captura de pantalla (5)](https://user-images.githubusercontent.com/115740484/204376492-a333ce58-9061-4ae6-8ad4-7421574f9c39.png)


