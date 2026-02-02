# Calendario de Contenido AO

## Objetivo de la app
Gestionar, organizar y analizar el contenido digital de la empresa por mes y plataforma, priorizando:

- Contenido publicado
- Claridad visual
- Métricas esenciales
- Simplicidad operativa para varios usuarios

La app tiene dos vistas principales:

- Calendario
- Análisis

Ambas vistas están controladas principalmente por:

- Mes activo
- Plataforma seleccionada

## Estructura general (global)

### Header fijo

- Ícono de calendario
- Título: **Calendario de Contenido AO**
- Subtítulo: **Gestión y análisis de contenido**
- A la derecha:
  - Botón **Calendario**
  - Botón **Análisis**
  - Solo una vista activa a la vez (toggle)

### Barra de navegación temporal (control maestro)
Ubicada debajo del header y afecta tanto **Calendario** como **Análisis**:

- Flecha izquierda (mes anterior)
- Nombre del mes y año (ej: Diciembre 2025)
- Flecha derecha (mes siguiente)

Este control define toda la información que se muestra en la app.

## Barra de acciones (solo vista Calendario)
Ubicada debajo del selector de mes:

- **Campañas** → gestión de campañas
- **Grabación** → días de grabación (no es contenido)
- **Importar** → carga masiva
- **Nuevo contenido** → crear publicación
- **Live** → botón independiente (no es contenido regular)

El **Live** no se mezcla con posts, reels o videos; es solo una programación.

## Vista Calendario
Función principal: planificar y visualizar contenido por día, priorizando lo ya publicado.

### Estructura del calendario

- Vista mensual
- 7 columnas (días de la semana)
- Cada celda representa un día

### Orden del contenido dentro de cada día

1. Contenido publicado (color verde) → **siempre arriba**
2. Contenido programado (azul)
3. Contenido borrador (amarillo)

Dentro de cada grupo:

- Ordenado por hora de publicación
- Formato 24h

### Comportamiento especial

- Si un contenido pasa a estado **Publicado**:
  - Cambia a color verde
  - Sube automáticamente al inicio del día
- El calendario solo muestra contenido del mes activo

### Indicadores visuales del día

- Punto de color si hay campaña activa
- Ícono si hay grabación
- Ícono si hay live programado

## Modal de contenido

### Campos clave

- Fecha
- Hora
- Título
- Plataforma(s)
- Tipo de contenido
- Estado: **Borrador / Programado / Publicado**

### Métricas (solo si está publicado)

- Likes
- Comentarios
- Compartidos
- Alcance
- Seguidores (opcional)
- Conversiones (principal)
