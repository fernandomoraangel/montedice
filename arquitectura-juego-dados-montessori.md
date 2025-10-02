# Arquitectura del Juego de Dados Montessori

## Descripción General
Aplicación PWA educativa basada en las estrategias didácticas de María Montessori, diseñada para niños de 3-5 años. El juego promueve el aprendizaje a través de la manipulación, el autoaprendizaje y la progresión gradual, utilizando dados con diversos tipos de caras para desarrollar habilidades cognitivas, sensoriales y motoras.

## Requisitos Funcionales

### Tipos de Dados
- **Colores**: Dados con caras de colores primarios y secundarios.
- **Puntos**: Dados tradicionales con puntos (1-6).
- **Números**: Dados con dígitos del 1 al 6 o más.
- **Letras**: Dados con letras del alfabeto.
- **Vocales**: Dados enfocados en vocales (A, E, I, O, U).
- **Figuras Geométricas**: Dados con formas básicas (círculo, cuadrado, triángulo, etc.).
- **Palabras**: Dados con palabras simples relacionadas con el nivel.
- **Emojis**:
  - Cosas: Objetos cotidianos.
  - Acciones: Verbos representados gráficamente.
  - Animales: Animales comunes.
  - Expresiones Faciales: Emociones básicas.
- **Símbolos de Tránsito**: Señales de tráfico simples.
- **Texturas**: Dados con representaciones de texturas (peluda, con ladrillos, lisa, suave, rugosa, etc.).

### Formas de Dados
- **Por defecto**: Cubos (6 caras).
- **Otras figuras**: Tetraedros (4 caras triangulares), octaedros (8 caras), dodecaedros (12 caras), etc., seleccionables por el usuario.

### Niveles Progresivos
1. **Nivel 1 - Introducción Sensorial**: Lanzar dados y reconocer caras (colores, puntos, formas).
2. **Nivel 2 - Comparación**: Comparar resultados de dos dados (igual/diferente, mayor/menor).
3. **Nivel 3 - Asociación**: Asociar caras con conceptos (números con cantidades, letras con sonidos).
4. **Nivel 4 - Operaciones Básicas**: Suma/resta simple con números.
5. **Nivel 5 - Lectura Inicial**: Reconocimiento de palabras y vocales.
6. **Nivel 6 - Creatividad**: Combinar tipos de caras para historias simples.

### Modalidad de Juego Libre
- El usuario elige:
  - Cantidad de dados (1-8).
  - Forma de cada dado.
  - Tipo de caras para cada dado (mezcla posible).
- Mecánicas: Revolver, lanzar, observar resultados.
- Enfoque Montessori: Autoexploración sin corrección externa.

### Características Generales
- **Belleza y Atracción**: Interfaz colorida, animaciones suaves, sonidos agradables.
- **Diversión**: Feedback positivo, elementos lúdicos.
- **Progresión**: Dificultad creciente, desbloqueo de niveles.
- **Accesibilidad**: Navegación simple, soporte para touch y mouse.
- **Controles Móviles**: Revolver dados agitando el dispositivo, lanzar tocando la pantalla.
- **Modo Oscuro**: Opción para cambiar a tema oscuro para reducir fatiga visual.

## Especificaciones Técnicas

### Plataforma
- **PWA (Progressive Web App)**: Instalable, funciona offline, actualizaciones automáticas.
- **Responsive**: Compatible con móviles, tablets y desktops.

### Tecnologías
- **Framework**: React 18+ con Hooks.
- **Build Tool**: Vite para desarrollo rápido.
- **Bibliotecas**:
  - **Físicas**: Matter.js para simulación realista de lanzamiento de dados.
  - **Gráficos**: Pixi.js para renderizado 2D con texturas y animaciones.
  - **Animaciones**: Framer Motion para transiciones fluidas.
  - **PWA**: Workbox para service worker y caching.
- **APIs del Navegador**: DeviceOrientationEvent para detección de agitación en móviles, prefers-color-scheme para modo oscuro automático.
  - **Estado**: Zustand o React Context para gestión de estado.
  - **Persistencia**: localStorage para progreso offline.
- **Estilos**: CSS Modules o Styled Components, con diseño responsive.

### Requisitos No Funcionales
- **Performance**: Carga rápida (<3s), animaciones suaves (60fps).
- **Accesibilidad**: WCAG 2.1 AA, navegación por teclado.
- **Seguridad**: Sin datos sensibles, offline-first.
- **Compatibilidad**: Navegadores modernos (Chrome, Firefox, Safari, Edge).

## Arquitectura de la Aplicación

### Estructura de Carpetas
```
src/
├── components/
│   ├── common/          # Componentes reutilizables (Button, Modal)
│   ├── game/            # Componentes del juego (Dice, DiceGame)
│   ├── levels/          # Componentes específicos de niveles
│   └── ui/              # UI elements (Header, Footer)
├── hooks/               # Custom hooks (useGameState, usePhysics)
├── stores/              # Estado global (Zustand stores)
├── utils/               # Utilidades (diceTypes, physicsHelpers)
├── assets/              # Imágenes, sonidos, texturas
├── types/               # TypeScript types
└── config/              # Configuraciones (PWA, constantes)
```

### Componentes Principales
- **App**: Contenedor principal, routing.
- **LevelSelector**: Pantalla de selección de niveles.
- **DiceGame**: Componente principal del juego.
- **Dice**: Componente individual para renderizar dados.
- **ResultDisplay**: Muestra resultados y feedback.
- **FreeModeConfigurator**: Configurador para modo libre.

### Gestión de Estado
- **Local State**: useState para estado de componentes.
- **Global State**: Zustand para nivel actual, progreso, configuración de dados.
- **Persistencia**: localStorage para guardar progreso entre sesiones.

### Arquitectura de Físicas y Gráficos
- **Matter.js**: Maneja simulación física (gravedad, colisiones).
- **Pixi.js**: Renderiza dados con texturas, maneja animaciones.
- **Integración**: Canvas de Pixi.js superpuesto sobre Matter.js para visualización.

### PWA
- **Manifest**: Define iconos, nombre, colores del tema.
- **Service Worker**: Cachea assets, permite funcionamiento offline.
- **Instalación**: Prompt automático en navegadores compatibles.

## Diagrama de Flujo de Niveles

```mermaid
graph TD
A[Inicio App] --> B[Seleccionar Nivel]
B --> C{Nivel Libre?}
C -->|Sí| D[Configurar Dados: Cantidad, Formas, Tipos de Caras]
D --> E[Lanzar Dados]
C -->|No| F[Nivel Progresivo]
F --> E
E --> G[Simulación Física]
G --> H[Mostrar Resultados]
H --> I[Feedback Montessori: Autoevaluación]
I --> J{Progreso?}
J -->|Sí| K[Desbloquear Siguiente Nivel]
J -->|No| L[Repetir con Sugerencias]
K --> B
L --> E
```

## Wireframes

### Pantalla de Inicio
- Logo Montessori central.
- Grid de botones para niveles (6 niveles + Modo Libre).
- Barra de progreso visual.

### Selector de Nivel
- Ilustraciones temáticas para cada nivel.
- Descripciones simples del objetivo.
- Indicadores de desbloqueo.

### Pantalla de Juego
- Área central: Canvas para dados 3D/animados.
- Controles móviles: Agitar dispositivo para revolver dados.
- Toggle modo oscuro en configuración.
- Botón "Lanzar" prominente.
- Panel lateral: Instrucciones del nivel.
- Controles: Pausa, reinicio.

### Modo Libre - Configurador
- Sliders para cantidad de dados (1-8).
- Selectores para forma de cada dado.
- Checkboxes para tipos de caras (múltiples selecciones).
- Botón "Empezar".

### Pantalla de Resultados
- Dados caídos animados.
- Lista de caras visibles.
- Campo de texto para descripción del niño.
- Feedback: Animaciones positivas, sonidos.

## Plan de Implementación

### Fase 1: Setup y Base (1-2 semanas)
- Configurar proyecto React + Vite + PWA.
- Implementar estructura de carpetas.
- Crear componentes básicos (App, LevelSelector).
- Configurar routing y navegación.

### Fase 2: Dados Básicos (1 semana)
- Implementar componente Dice estático.
- Definir tipos de dados y caras.
- Crear utilidades para generación de dados.

### Fase 3: Físicas y Gráficos (2 semanas)
- Integrar Matter.js para simulación física.
- Implementar Pixi.js para renderizado.
- Crear animaciones de lanzamiento y caída.

### Fase 4: Niveles Progresivos (2 semanas)
- Implementar lógica de cada nivel.
- Crear componentes específicos por nivel.
- Sistema de desbloqueo y progreso.

### Fase 5: Modo Libre (1 semana)
- Configurador dinámico de dados.
- Lógica flexible para múltiples combinaciones.

### Fase 6: UI/UX y Polishing (2 semanas)
- Diseño responsive completo.
- Animaciones, sonidos y feedback.
- Testing de accesibilidad.

### Fase 7: Testing y Optimización (1 semana)
- Pruebas unitarias e integración.
- Optimización de performance.
- Testing en dispositivos reales.

### Fase 8: Despliegue (1 semana)
- Configuración de CI/CD.
- Despliegue en hosting PWA.
- Monitoreo y mantenimiento inicial.

## Consideraciones Montessori
- **Autoaprendizaje**: El niño explora sin corrección externa.
- **Manipulación**: Interacción directa con dados virtuales.
- **Progresión**: Dificultad aumenta gradualmente.
- **Ambiente Preparado**: Interfaz limpia, colores calmantes.
- **Corrección Propia**: Feedback permite al niño evaluar su comprensión.

## Riesgos y Mitigaciones
- **Performance en Dispositivos Móviles**: Optimización de físicas, uso de WebGL.
- **Compatibilidad PWA**: Fallbacks para navegadores antiguos.
- **Accesibilidad**: Testing con usuarios reales, ajustes basados en feedback.
- **Engagement**: Iteraciones basadas en testing con niños.

## Métricas de Éxito
- Tiempo de engagement por sesión >5 minutos.
- Tasa de completación de niveles >80%.
- Feedback positivo de padres y educadores.
- Compatibilidad en >95% de dispositivos objetivo.