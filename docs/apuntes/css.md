# Fundamentos de una regla CSS

Toda regla CSS está formada por tres elementos principales:

```css
selector {
    propiedad: valor;
}
```

Ejemplo:

```css
h1 {
    color: blue;
}
```

En este ejemplo podemos identificar tres partes.

---

# 1. Selector

El **selector** indica **qué elemento del HTML será modificado**.

Es la forma que tiene CSS de localizar un elemento para aplicarle estilos.

En el ejemplo:

```css
h1 {
```

El selector es:

```css
h1
```

Significa:

> "Busca todas las etiquetas `<h1>` del documento y aplícales los siguientes estilos."

### Otros ejemplos

Seleccionar todas las etiquetas `<p>`:

```css
p {
}
```

Seleccionar una clase:

```css
.servicio {
}
```

Seleccionar un identificador:

```css
#contacto {
}
```

---

# 2. Propiedad

La **propiedad** indica **qué característica del elemento será modificada**.

Es la instrucción que le damos al navegador.

Ejemplo:

```css
color:
```

La propiedad es:

```css
color
```

Le dice al navegador:

> "Voy a cambiar el color del texto."

### Algunas propiedades aprendidas

| Propiedad        | Función                                     |
| ---------------- | ------------------------------------------- |
| color            | Cambia el color del texto.                  |
| background-color | Cambia el color de fondo.                   |
| font-size        | Cambia el tamaño del texto.                 |
| margin           | Agrega espacio por fuera del elemento.      |
| padding          | Agrega espacio dentro del elemento.         |
| border           | Crea un borde.                              |
| border-radius    | Redondea las esquinas.                      |
| box-shadow       | Agrega una sombra.                          |
| display          | Define cómo se distribuye un elemento.      |
| gap              | Agrega espacio entre elementos Flex o Grid. |
| transition       | Hace que un cambio ocurra suavemente.       |
| transform        | Permite mover, girar o escalar un elemento. |

---

# 3. Valor

El **valor** indica **cómo será aplicada la propiedad**.

En el ejemplo:

```css
color: blue;
```

El valor es:

```css
blue
```

Significa:

> "El color del texto será azul."

Otro ejemplo:

```css
margin: 20px;
```

La propiedad es:

```css
margin
```

El valor es:

```css
20px
```

Significa:

> "El elemento tendrá un margen de 20 píxeles."

---

# Relación entre selector, propiedad y valor

Podemos representarlo así:

```text
Selector
    │
    ▼
¿Qué elemento voy a modificar?

↓

Propiedad
    │
    ▼
¿Qué característica quiero cambiar?

↓

Valor
    │
    ▼
¿Cómo quiero que quede esa característica?
```

---

# Ejemplo completo

```css
.servicio {
    background-color: #f8fafc;
    padding: 20px;
    border-radius: 8px;
}
```

En este código:

**Selector**

```css
.servicio
```

Selecciona todos los elementos que tengan la clase `servicio`.

---

**Propiedades**

```css
background-color
padding
border-radius
```

Indican qué características serán modificadas.

---

**Valores**

```css
#f8fafc

20px

8px
```

Indican el resultado que tendrá cada propiedad.

---

# Forma sencilla de recordarlo

Puedes hacerte siempre estas tres preguntas:

**1. Selector**

> ¿A quién voy a modificar?

**2. Propiedad**

> ¿Qué le voy a cambiar?

**3. Valor**

> ¿Cómo quiero que quede?
