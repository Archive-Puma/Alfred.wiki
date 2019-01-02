La instrucción **Define el momento** permite señalar lugares del código a los que poder saltar.

#### Formato

```alf
Define el momento [nombre]
```

#### Características

El nombre del momento puede contener cualquier tipo de caracter.

El nombre del momento no distingue entre mayúsculas y minúsculas.

Las instrucciones de definición de momentos se eliminan después del preprocesado del código fuente.

#### Modo por voz

En el `modo por voz`, esta instrucción no está disponible.

#### Ejemplos

```alf
Vete a "Un gran momento"
Escribe Esto no lo va a leer nadie
Define el momento "Un gran momento"
Escribe No hay nadie como Batman
```
> No hay nadie como Batman


```alf
Define el momento Inicio
Escribe Esto es un bucle infinito
Salta a Inicio
```
> Esto es un bucle infinito (repetido infinitas veces)

#### Bugs

De momento no hay ningún bug conocido.