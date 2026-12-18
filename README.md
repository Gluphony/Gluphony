<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/gluphony.jpg">
  <img src="./assets/gluphony.gif" width="100%" alt="Gluphony. Un viaje en tren con audífonos y la ciudad iluminada al fondo.">
</picture>

## Qué onda, soy Chris

A veces abro **Luma** para escuchar música y termino abriendo **VS Code**. Como aquella vez que puse *Si Veo a Tu Mamá* de Bad Bunny y mi propio reproductor me recomendó *Reflections* de The Neighbourhood.

<a href="https://github.com/Gluphony1/lol">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="./assets/luma-tape.jpg">
    <img align="right" width="28%" src="./assets/luma-tape.gif" alt="Ver Luma en GitHub. Un gato duerme sobre una casetera en marcha.">
  </picture>
</a>

### [Luma Music](https://github.com/Gluphony1/lol)

Luma es el reproductor que estoy haciendo para web y Android. Uso **Next.js, React y TypeScript** en la web. En [la app de Flutter](https://github.com/Gluphony1/lol/tree/main/luma-music/flutter_app) metí el servicio de **Python** dentro del APK para poder apagar la compu y seguir escuchando música.

El botón **Anterior** me dio más trabajo del que esperaba. Si escucho tres canciones, vuelvo a la primera y agrego otra a la cola, ¿qué pasa con las dos que seguían?

Primero suena la que agregué. Las otras dos siguen ahí, en el mismo orden. [Así lo pruebo en el código](https://github.com/Gluphony1/lol/blob/ef6112470e7f20567576c4b5f4e4870e1d3d9c67/luma-music/features/music/lib/playback-sequence.test.mjs#L72-L78).

Algún día quiero mezclar dos pistas en Luma y subir el resultado desde la misma app.

### Otros proyectos

- **[Mi primera IA](https://github.com/Gluphony/mi_primera_ia)** busca respuestas en los documentos de la Universidad de Managua con FastAPI, Ollama y Chroma.
- **[Taller Mecánico](https://github.com/Gluphony/taller-mecanico-api-react-native)** conecta una app de React Native con una API en ASP.NET Core para consultar el historial de cada vehículo.
- **[YuNet](https://github.com/Gluphony/YuNet/tree/rama_de_intento_de_Reporte)** es un proyecto en equipo. Trabajamos con C# y SQL Server para llevar el inventario, las compras y los pedidos.

### Cómo uso los agentes de IA

Estoy aprendiendo a trabajar con **Codex**. Le paso una captura, le cuento qué toqué y qué esperaba que pasara. Me ayuda a rastrear el fallo y a escribir una prueba. Después reviso el cambio y vuelvo a intentar romper la app de la misma forma.

<details>
  <summary>Ver las tecnologías que he usado</summary>

- **Web** · TypeScript, JavaScript, React, Next.js, Vite, HTML, CSS y Tailwind
- **Móvil** · Dart, Flutter, React Native y Expo
- **Backend** · Python, FastAPI, C#, ASP.NET Core y Node.js
- **Datos e IA** · SQL Server, PostgreSQL, Chroma y Ollama
- **Desarrollo local** · Git y [Docker Compose en Luma](https://github.com/Gluphony1/lol/blob/main/luma-music/compose.yaml)

</details>
