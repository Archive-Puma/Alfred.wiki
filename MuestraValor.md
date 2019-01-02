La instrucción **Muestra el valor de** permite imprimir por pantalla el contenido de una variable.

#### Formato

```alf
Muestra el valor de [nombre]
```

#### Características

El nombre de la variable puede contener cualquier tipo de caracter.

El nombre de la variable no distingue entre mayúsculas y minúsculas.

El contenido de la variable se muestra según el tipo de ésta:

- *Numero*: Se muestran sin niguna modificación.
- *Caracter*: Se muestra sin estar entrecomillado.
- *Texto*: Se muestra sin estar entrecomillado.
- *Booleano*: Se muestra `True` o `False` según su valor.
- *Lista*: Se muestra con todos sus elementos entrecomillados, independientemente del tipo.

#### Modo por voz

En el `modo por voz` no cambia el funcionamiento de esta instrucción.

#### Ejemplos

```alf
Define x como 5
Muestra el valor de x
```
> 5

```alf
Define los primeros pares como [2,4,6,8]
Muestra el valor de los primeros pares
```
> ["2","4","6","8"]

#### Bugs

Si ponemos uno o más espacios después de la instrucción sin especificar ningún nombre, Alfred mostrará el valor de una variable sin nombre.

```alf
Muestra el valor de 
```
> "Muestra el valor de "