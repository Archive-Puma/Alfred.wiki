La instrucción **Define** permite inicializar variables junto a su respectivo valor.

#### Formato

```alf
Define [nombre] como [valor]
```

#### Características

El nombre de la variable puede contener cualquier tipo de caracter.

El nombre de la variable no distingue entre mayúsculas y minúsculas.

El nombre de la variable se termina de definir una vez encontrada la palabra *como*, por lo que todo lo que haya después de ésta será parte de su valor.

El tipo de la variable puede ser:

- Numero
- Caracter
- Texto
- Booleano
- Lista

El tipo de la variable es asignado automáticamente por Alfred en función de sus características.

#### Modo por voz

En el `modo por voz`, esta instrucción se realiza en dos iteraciones:

- Declarar el nombre de la variable.
- Definir el valor de la variable.

La instrucción es invocada a partir del comando **Define la variable**.

Todas las variables definidas en este modo son consideradas como Texto.

#### Ejemplos

```alf
Define x como 5
Muestra el valor de x
```
> 5

```alf
Define los primeros pares como [2,4,6,8]
Muestra los primeros pares
```
> Lista [Numero 2,Numero 4,Numero 6,Numero 8]

**Modo por voz**
```alf
Define la variable X
```
> ¿A qué valor va a ser igual la variable X?
```alf
5
```
> La variable X igual a 5 ha sido correctamente definida.

#### Bugs

Si ponemos dos espacios entre *define* y *como*, Alfred declarará una variable sin nombre.

```alf
Define  como "Un bug"
```

Este bug no se encuentra en el `modo por voz`.

---

No se pueden definir *Listas* dentro de otras listas:

```alf
Define una excepción como [1,2,[3]]
```

---

Tampoco se pueden definir textos entrecomillados dentro de otros:

```alf
Define otra excepción como "Esto genera un "pequeño" error".
```
La forma de evitar este *bug* es usando diferente entrecomillado:

```alf
Define la solución como "Esto ya no da 'pequeños' errores"
```

