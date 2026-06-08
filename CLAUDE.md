# Encuestas Kampaoh

## Qué es este proyecto
Formulario de satisfacción para las 70 propiedades de Kampaoh.
Diseño interactivo paso a paso (slide by slide), multidioma y con lógica condicional para redirigir a Google Reviews.

## Cómo funciona
- **Un solo archivo**: `index.html`
- **URL por propiedad**: `index.html?camp=isla-cristina`
- El parámetro `?camp=` se lee automáticamente y aparece en la pantalla de bienvenida
- Los datos se enviarán a **Google Sheets** via Google Apps Script (pendiente de conectar)

## Estructura del formulario (6 pasos)
1. Bienvenida (muestra el nombre del camping)
2. Satisfacción general — estrellas grandes (1-5)
3. Valoración de la tienda — matriz: Limpieza, Comodidad, Equipamiento, Personal
4. Valoración de instalaciones — matriz: Localización, Limpieza, Servicios, Personal
5. ¿Recomendarías Kampaoh? — estrellas grandes (1-5)
6. Comentarios libres — textarea
7. Pantalla de gracias (+ CTA Google si puntuación 5★ en pasos 2 y 5)

## Lógica condicional importante
- Si el usuario marca **5 estrellas** en "satisfacción general" Y en "recomendarías", aparece el bloque de Google Reviews al final
- El botón "Continuar" está bloqueado en los pasos de estrellas hasta que se selecciona una valoración

## Idiomas disponibles
ES · FR · EN · PT · IT
El sistema de traducciones está en el objeto `T` dentro del `<script>` del index.html.

## Diseño
- Fondo: #faf8f4 (arena suave)
- Verde principal: #2d6a4f
- Verde claro: #52b788
- Estrellas activas: #f4a61d
- Fuente: Segoe UI / system-ui
- Sin librerías externas, todo vanilla HTML/CSS/JS

## Pendiente
- [ ] Conectar envío de datos con Google Apps Script → Google Sheets
- [ ] Añadir logo real de Kampaoh (sustituir emoji 🏕)
- [ ] Sustituir `TU_PLACE_ID` por el Place ID real de Google de cada propiedad
- [ ] Subir a hosting de Kampaoh
- [ ] Crear listado oficial de los 70 slugs de propiedades

## Slugs de propiedades (por definir)
Formato recomendado: nombre-del-lugar (minúsculas, guiones, sin tildes)
Ejemplo: isla-cristina, tarifa, conil-de-la-frontera, zahara-de-los-atunes

## Archivos
```
kampaoh-survey/
├── index.html       ← todo el proyecto está aquí
└── CLAUDE.md        ← este archivo
```

## Contacto del proyecto
- victorarias@kampaoh.com
