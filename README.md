# GameBar

Barra de tareas flotante para Windows, diseñada para ofrecer una experiencia de escritorio moderna y personalizable, con funciones orientadas a gamers.

## Características

- Barra flotante que puede reemplazar visualmente la barra de tareas de Windows.
- Iconos de aplicaciones ancladas y programas abiertos, con efecto de ampliación.
- Compatibilidad con varios monitores: automático, todos o uno específico.
- Personalización de temas, colores, tamaño, módulos e iconos.
- Módulos y accesos rápidos para funciones del sistema.
- Opciones de autoocultado y comportamiento sobre ventanas.
- Herramienta para restaurar la barra de tareas original de Windows.

## Requisitos

- Windows.
- Python 3 para ejecutar desde el código fuente.
- Dependencias principales: PyQt6 y psutil.

## Ejecución desde el código fuente

1. Instala Python 3 desde https://www.python.org/downloads/ y activa **Add python.exe to PATH** durante la instalación.
2. Descarga o clona este repositorio.
3. Ejecuta `1_Ejecutar.bat`.

El script de inicio comprueba e instala las dependencias necesarias. Algunas funciones opcionales pueden instalar soporte adicional para control de volumen y reproducción multimedia.

## Crear e instalar GameBar.exe

Ejecuta `2_Instalar_y_crear_EXE.bat`. El instalador utiliza PyInstaller para generar el ejecutable y lo copia a:

`%LOCALAPPDATA%\GameBar`

También crea accesos directos en el escritorio.

## Restaurar la barra de tareas de Windows

Ejecuta `3_Restaurar_barra_de_Windows.bat` o inicia GameBar con el argumento:

```bat
GameBar.exe --restore
```

Este proyecto modifica temporalmente la visibilidad y el área de trabajo de la barra de tareas de Windows. Usa la opción de restauración si cierras la aplicación de forma inesperada.

## Archivos

- `gamebar.py`: aplicación principal.
- `gamebar.ico`: icono de la aplicación.
- `1_Ejecutar.bat`: inicio desde Python.
- `2_Instalar_y_crear_EXE.bat`: creación e instalación del ejecutable.
- `3_Restaurar_barra_de_Windows.bat`: restauración de la barra de Windows.
- `_dependencias.bat`: comprobación e instalación de dependencias.
- `LEEME.txt`: instrucciones breves incluidas con el proyecto.

## Estado

Proyecto para Windows. Consulta el código y prueba los cambios en tu propio equipo antes de usarlo como reemplazo de la barra de tareas.
