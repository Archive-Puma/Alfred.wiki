La instrucción **Muestra** permite imprimir por pantalla el tipo y el contenido de una variable.

#### Formato

```alf
Muestra [nombre]
```

#### Características

El nombre de la variable puede contener cualquier tipo de caracter.

El nombre de la variable no distingue entre mayúsculas y minúsculas.

El tipo de la variable puede ser:

- Numero
- Caracter
- Texto
- Booleano
- Lista

#### Modo por voz

En el `modo por voz`, esta instrucción no está disponible.

#### Ejemplos

```alf
Define x como 5
Muestra x
```
> Numero 5

```alf
Define los primeros pares como [2,4,6,8]
Muestra los primeros pares
```
> Lista [Numero 2,Numero 4,Numero 6,Numero 8]

#### Bugs

Si ponemos uno o más espacios después de la instrucción sin especificar ningún nombre, Alfred mostrará el tipo y valor de la variable sin nombre.

```alf
Muestra  
```
> "Muestra "

---

Si ejecutamos la instrucción **Muestra el valor de**, se evaluará el comando **Muestra** con el nombre de variable `el valor de`.