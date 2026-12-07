# AugmentedLingo

Aplicación web interactiva estilo Duolingo para aprender y practicar los principios y patrones de **Augmented Coding Patterns**, inspirada en [Augmented Coding Patterns](https://lexler.github.io/augmented-coding-patterns/).

## Características

- **Aprendizaje gradual:** módulos y lecciones progresivas para aplicar la IA en el desarrollo de software con criterio.
- **Mecánica de juego:** sistema de vidas, racha, XP y desbloqueo de resumen rápido (*Cheat Sheet*).
- **Persistencia local:** progreso guardado en el navegador con opción de exportar e importar datos en JSON.
- **Sin dependencias complejas:** funciona en local abriendo `index.html` o alojado en GitHub Pages.

## Estructura del repositorio

```text
AugmentedLingo/
├── .gitignore
├── README.md
└── index.html
```

## Uso en local

1. Clona el repositorio privado:
   ```bash
   git clone https://github.com/ddreamsp1/AugmentedLingo.git
   cd AugmentedLingo
   ```
2. Abre `index.html` directamente en tu navegador o sirve la carpeta con un servidor local:
   ```bash
   npx serve .
   # o con Python
   python3 -m http.server 8080
   ```

## Despliegue en GitHub Pages

1. Entra en **Settings → Pages** dentro del repositorio.
2. En **Build and deployment**, selecciona la rama `main` y la carpeta `/ (root)`.
3. Guarda los cambios. *(Nota: en GitHub, publicar un repositorio privado mediante GitHub Pages requiere un plan compatible como GitHub Pro, Team o Enterprise).*

## Fuente de referencia

- Principios y patrones base: [https://lexler.github.io/augmented-coding-patterns/](https://lexler.github.io/augmented-coding-patterns/)
