# UI Kit – Sistema de Control de Rescate y Adopción Animal

Biblioteca de componentes visuales reutilizables (Design System) desarrollada con **CSS3 puro**, sin frameworks.
Es la base visual del sistema de gestión de rescates y adopciones del refugio.

- **Autor:** Edison Erwin Salazar Ajila
- **Asignatura:** Desarrollo de Sistemas Informáticos – UTM
- **Unidad 3:** Estilo de un documento web y diseño adaptable
- **Rama de trabajo:** `feature/ui-kit` → fusionada en `develop`

## Archivos

| Archivo      | Contenido                                                        |
|--------------|------------------------------------------------------------------|
| `index.html` | Página de demostración con todos los componentes funcionando     |
| `style.css`  | Variables del Design System y estilos de cada componente         |
| `README.md`  | Esta guía de uso                                                 |

Para usar el kit en cualquier página del sistema, enlace la hoja de estilos dentro de `<head>`:

```html
<link rel="stylesheet" href="style.css">
```

## 1. Configuración del Design System

Todas las decisiones visuales están en variables dentro de `:root`. Cambiar un valor actualiza todos los componentes.

| Variable               | Valor     | Uso                                   |
|------------------------|-----------|---------------------------------------|
| `--color-primario`     | `#1f7a6d` | Acciones principales, enlaces, foco   |
| `--color-secundario`   | `#e07a2e` | Acentos, contorno de foco con teclado |
| `--color-exito`        | `#2e7d32` | Confirmaciones, urgencia baja         |
| `--color-error`        | `#c62828` | Errores, acciones peligrosas, urgencia alta |
| `--color-advertencia`  | `#b26a00` | Avisos, urgencia media                |

También hay variables de tipografía (`--fuente-base`, `--texto-base`…), espaciado (`--espacio-1` a `--espacio-7`),
radios de borde y sombras. Todo el documento usa `box-sizing: border-box`.

## 2. Componentes

### Botones

Clase base `.btn` + un modificador de color. Incluye estados `:hover`, `:focus`, `:active` y `:disabled`.

```html
<button class="btn btn--primario">Registrar rescate</button>
<button class="btn btn--secundario">Ver expediente</button>
<button class="btn btn--peligro">Eliminar caso</button>
```

Modificadores opcionales: `.btn--sm` (pequeño) y `.btn--bloque` (ancho completo).

### Formularios

Cada campo se envuelve en `.campo`. Los `input`, `select` y `textarea` usan `.campo__control`.

```html
<div class="campo">
  <label class="campo__etiqueta campo__etiqueta--requerido" for="especie">Categoría</label>
  <select class="campo__control" id="especie" required>
    <option value="">Seleccione una especie</option>
    <option value="perro">Perros</option>
  </select>
  <small class="campo__ayuda">Texto de ayuda opcional</small>
</div>
```

- Al recibir el foco, el campo muestra borde y anillo del color primario, y su etiqueta cambia de color (`:focus-within`).
- Los campos se marcan en rojo o verde según la validación nativa de HTML5 (`:invalid` / `:valid`).
- `.campo__etiqueta--requerido` añade un asterisco automáticamente con `::after`.
- Envuelva los campos en `.formulario` para un grid adaptable y use `.campo--completo` para ocupar todo el ancho.

### Tarjetas (Cards)

```html
<article class="card">
  <div class="card__media">🐕</div>
  <div class="card__cuerpo">
    <div class="card__encabezado">
      <h3 class="card__titulo">Canelo</h3>
      <span class="badge badge--alta">Alta</span>
    </div>
    <dl class="card__datos">
      <dt>Estado</dt><dd>Reportado</dd>
    </dl>
  </div>
  <div class="card__pie">
    <button class="btn btn--primario btn--sm">Asignar</button>
  </div>
</article>
```

Variantes: `.card__media--gato`, `.card__media--fauna` (color de cabecera) y `.card--indicador` (números del resumen).
Coloque varias tarjetas dentro de `.grid` para que se reacomoden según el ancho de pantalla.

### Alertas y badges

| Clase                  | Significado         |
|------------------------|---------------------|
| `.badge--alta`         | Urgencia alta (con punto animado) |
| `.badge--media`        | Urgencia media      |
| `.badge--baja`         | Urgencia baja       |
| `.badge--reportado`    | Estado: Reportado   |
| `.badge--rescatado`    | Estado: Rescatado   |
| `.badge--tratamiento`  | Estado: En tratamiento |
| `.badge--en-adopcion`  | Estado: En adopción |
| `.badge--adoptado`     | Estado: Adoptado    |
| `.badge--liberado`     | Estado: Liberado    |

```html
<span class="badge badge--alta">Alta</span>
<div class="alerta alerta--exito" role="status"><div><strong>Listo</strong>Caso guardado.</div></div>
```

Alertas en bloque: `.alerta--exito`, `.alerta--error`, `.alerta--advertencia`, `.alerta--info`.

## 3. Accesibilidad y diseño adaptable

- Enlace "Saltar al contenido" y contorno de foco visible (`:focus-visible`) para navegación con teclado.
- Área táctil mínima de 44 px en botones y campos.
- Los badges siempre incluyen texto: la información no depende solo del color.
- Se respeta `prefers-reduced-motion` (se desactivan animaciones y transiciones).
- Enfoque *mobile-first* con CSS Grid (`auto-fill` / `minmax`) y media queries en 576 px y 768 px.

## 4. Control de versiones

```text
master   ← producción
develop  ← integración (aquí se fusionó el UI Kit)
feature/ui-kit ← desarrollo de esta actividad
```
