# IndexSlW - Diccionario de Comandos Linux & Windows

Una página web estática innovadora que presenta un diccionario interactivo de comandos para sistemas Linux y Windows con diseño pixel art y efectos neón.

## Características

- **Diseño Innovador**: Tipografía pixel art con efectos neón y animaciones
- **Búsqueda Inteligente**: Busca comandos por nombre, descripción o sintaxis
- **Filtros por SO**: Filtra comandos por Linux, Windows o ver todos
- **Responsive**: Optimizado para dispositivos móviles y escritorio
- **Sin Backend**: Página estática que no requiere base de datos
- **Deploy en Netlify**: Configurado para despliegue automático

## Estructura del Proyecto

```
IndexSL/
├── index.html          # Estructura HTML principal
├── styles.css          # Estilos CSS con efectos pixel art
├── script.js           # Funcionalidad JavaScript
├── netlify.toml        # Configuración de Netlify
├── _redirects          # Reglas de redirección
└── README.md           # Este archivo
```

## Comandos Incluidos

### Linux
- Gestión de archivos: ls, cd, pwd, mkdir, rm, cp, mv
- Búsqueda: find, grep
- Permisos: chmod, chown
- Procesos: ps, kill, top
- Sistema: df, du, tar, wget, curl

### Windows
- Gestión de archivos: dir, cd, md, rd, del, copy, xcopy, move, ren
- Visualización: type
- Búsqueda: find, findstr
- Procesos: tasklist, taskkill
- Sistema: systeminfo, ipconfig, ping, netstat, sfc, chkdsk

## Despliegue en Netlify

1. Conecta tu repositorio Git a Netlify
2. La configuración está en `netlify.toml`
3. El sitio se desplegará automáticamente desde la rama principal

## Tecnologías Utilizadas

- HTML5 semántico
- CSS3 con Grid y Flexbox
- JavaScript ES6+ (vanilla)
- Google Fonts (Press Start 2P)
- Netlify para hosting

## Características Técnicas

- **Performance**: CSS optimizado con animaciones GPU
- **SEO**: Metadatos y estructura semántica
- **Seguridad**: Headers de seguridad configurados
- **Accesibilidad**: Contraste y navegación por teclado
- **Progressive Enhancement**: Funciona sin JavaScript