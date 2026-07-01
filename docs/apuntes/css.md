# CSS - Apuntes de estudio

## Objetivo

Este documento reúne los conceptos, propiedades, buenas prácticas y aprendizajes de CSS que voy adquiriendo durante mi formación como Analista de Desarrollo de Software y aplicando en el proyecto **Jonex Web**.

---

# Índice

1. Introducción a CSS
2. Fundamentos de una regla CSS
3. Modelo de caja (Box Model)
4. Flexbox
5. Responsive Design
6. Pseudo clases
7. CSS Grid
8. Buenas prácticas
9. Lecciones aprendidas

---

# 1. Introducción a CSS

## ¿Qué es CSS?

CSS (*Cascading Style Sheets*) es el lenguaje encargado de definir la apariencia visual de una página web.

Mientras HTML estructura el contenido, CSS controla aspectos como:

- Colores
- Tipografía
- Márgenes
- Espaciado
- Bordes
- Distribución de los elementos
- Animaciones
- Diseño adaptable (Responsive Design)

### Relación entre HTML, CSS y JavaScript

HTML → Estructura

CSS → Presentación

JavaScript → Comportamiento

---

# 2. Fundamentos de una regla CSS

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

## 2.1 Selector

El **selector** indica qué elemento del HTML será modificado.

Es la forma que tiene CSS de localizar un elemento para aplicarle estilos.

Ejemplo:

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

## 2.2 Propiedad

La **propiedad** indica qué característica del elemento será modificada.

Es la instrucción que recibe el navegador.

Ejemplo:

```css
color:
```

La propiedad es:

```css
color
```

Significa:

> "Voy a cambiar el color del texto."

### Algunas propiedades aprendidas

| Propiedad | Función |
|-----------|---------|
| color | Cambia el color del texto. |
| background-color | Cambia el color de fondo. |
| font-size | Cambia el tamaño del texto. |
| margin | Agrega espacio por fuera del elemento. |
| padding | Agrega espacio dentro del elemento. |
| border | Crea un borde. |
| border-radius | Redondea las esquinas. |
| box-shadow | Agrega una sombra. |
| display | Define cómo se distribuye un elemento. |
| gap | Agrega espacio entre elementos Flex o Grid. |
| transition | Hace que un cambio ocurra suavemente. |
| transform | Permite mover, girar o escalar un elemento. |

---

## 2.3 Valor

El **valor** indica cómo será aplicada la propiedad.

Ejemplo:

```css
color: blue;
```

La propiedad es:

```css
color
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

## Relación entre selector, propiedad y valor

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

## Ejemplo completo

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

**Propiedades**

```text
background-color
padding
border-radius
```

**Valores**

```text
#f8fafc

20px

8px
```

---

## Forma sencilla de recordarlo

Siempre puedes hacerte estas tres preguntas:

### Selector

> ¿A quién voy a modificar?

### Propiedad

> ¿Qué le voy a cambiar?

### Valor

> ¿Cómo quiero que quede?

---

# 3. Modelo de caja (Box Model)

**Estado:** Pendiente por desarrollar.

---

# 4. Flexbox

## ¿Qué es?

Flexbox es un sistema de distribución de elementos en una sola dimensión.

Puede organizar elementos:

- Horizontalmente.
- Verticalmente.

Es ideal para:

- Menús.
- Formularios.
- Tarjetas.
- Botones.
- Barras de navegación.

---

## Propiedades principales

- display: flex;
- flex-direction
- justify-content
- align-items
- flex-wrap
- gap
- flex

---

## Ejemplo

```css
.contenedor {
    display: flex;
    gap: 20px;
    flex-wrap: wrap;
}
```

---

## ¿Dónde lo utilicé en Jonex Web?

- Menú principal.
- Tarjetas de servicios.
- Organización responsive.
- Formulario de contacto.

---

## Lo que aprendí

- Flexbox trabaja en una sola dimensión.
- Facilita la creación de diseños adaptables.
- Es suficiente para muchos componentes de una página.

---

# 5. Responsive Design

## ¿Qué es?

Es una técnica que permite que una página web se adapte correctamente a diferentes tamaños de pantalla.

### Conceptos aprendidos

- Media Queries
- Breakpoints
- Mobile
- Screen Width
- Flexbox Responsive

---

## Ejemplo

```css
@media (max-width: 600px){

}
```

---

## ¿Dónde lo utilicé en Jonex Web?

- Menú de navegación.
- Hero.
- Botón principal.
- Tarjetas.
- Formulario.
- Footer.

---

# 6. Pseudo clases

Las pseudo clases permiten aplicar estilos cuando ocurre un determinado estado.

### Aprendidas

#### :hover

Aplica estilos cuando el cursor pasa sobre un elemento.

Ejemplo:

```css
.servicio:hover{
    transform: translateY(-5px);
}
```

---

#### :focus

Aplica estilos cuando un campo recibe el foco.

Ejemplo:

```css
input:focus{
    border-color: blue;
}
```

---

## ¿Dónde las utilicé?

- Tarjetas de servicios.
- Campos del formulario.

---

# 7. CSS Grid

## ¿Qué es?

CSS Grid es un sistema de diseño que organiza elementos utilizando filas y columnas.

Está pensado para trabajar en dos dimensiones.

---

## Diferencia entre Flexbox y Grid

| Flexbox | CSS Grid |
|----------|-----------|
| Una dimensión | Dos dimensiones |
| Filas o columnas | Filas y columnas |
| Ideal para componentes | Ideal para layouts completos |

---

## Unidad `fr`

La unidad **fr** (*fraction*) representa una fracción del espacio disponible.

Ejemplo:

```css
grid-template-columns: 1fr 2fr;
```

La segunda columna ocupará el doble del espacio de la primera.

---

## ¿Lo utilicé en Jonex Web?

No.

---

## ¿Por qué?

Después de analizar la estructura del proyecto concluí que Flexbox continúa siendo la mejor opción porque:

- El menú está organizado en una sola dirección.
- Las tarjetas funcionan correctamente con `flex-wrap`.
- El formulario se organiza en una sola columna.

En este momento CSS Grid no aporta una ventaja real.

---

## ¿Cuándo lo utilizaré?

Cuando el proyecto incluya:

- Dashboard.
- Panel administrativo.
- Galería de proyectos.
- Diseños complejos con filas y columnas.

---

# 8. Buenas prácticas

- Utilizar nombres claros para las clases.
- Mantener una buena indentación.
- Agrupar estilos relacionados.
- Evitar repetir código.
- Comentar bloques importantes.
- Utilizar Flexbox cuando una dimensión sea suficiente.
- Utilizar Grid únicamente cuando el diseño realmente lo requiera.

---

# 9. Lecciones aprendidas

## Lección 1

No siempre debo utilizar una tecnología nueva solo porque la conozco.

Primero debo analizar si realmente mejora el proyecto.

---

## Lección 2

Flexbox y CSS Grid no compiten.

Cada uno resuelve problemas diferentes.

---

## Lección 3

Un código sencillo suele ser más fácil de mantener que uno innecesariamente complejo.

---

## Aplicación en Jonex Web

Todo concepto estudiado debe cumplir uno de estos dos objetivos:

- Ser aplicado en el proyecto cuando aporte valor.
- Quedar documentado para utilizarlo en futuras versiones del proyecto.

De esta manera, Jonex Web no solo será mi primer proyecto profesional, sino también la evidencia de mi proceso de aprendizaje y crecimiento como desarrollador.