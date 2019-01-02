La instrucción **Escribe** permite mostrar mensajes por pantalla.

#### Formato

```alf
Escribe [mensaje]
```

#### Características

No se parsearán caracteres especiales como `\b`, `\n`, `\t` o comillas.

Después de la ejecución del comando, una nueva línea será añadida.

#### Modo por voz

En el `modo por voz`, esta instrucción deja de ser **Escribe** y pasa a llamarse **Di**.

#### Ejemplos

```alf
Escribe Hola Mundo
```
> Hola mundo

```alf
Escribe "Me llamo Alfred"
```
> "Me llamo Alfred"

```alf
Escribe Buenos días, Sr. Wayne.
Escribe Espero que se lo esté pasando bien.
```
> Buenos días, Sr. Wayne.

> Espero que se lo esté pasando bien.

**Modo por voz**
```alf
Di Alfred sabe escuchar
```
> Alfred sabe escuchar

#### Bugs

De momento no hay ningún bug conocido.