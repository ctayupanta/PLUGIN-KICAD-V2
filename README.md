<h1 align="center">PLUGIN KiCad | V2</h1>

<p align="center"><strong>Exportación de archivos de fabricación en un solo flujo</strong></p>

<p align="center">
  <img src="https://img.shields.io/badge/Diseno-KiCad%209-314CB0?style=flat-square" alt="Diseno: KiCad 9">
  <img src="https://img.shields.io/badge/Lenguaje-Python-3776AB?style=flat-square" alt="Lenguaje: Python">
  <img src="https://img.shields.io/badge/Exportacion-Gerber%20BOM%20XY-2E7D32?style=flat-square" alt="Exportacion: Gerber BOM XY">
</p>

<p align="center">
  <img src="./resources/icon.png" alt="PLUGIN KiCad | V2" width="130">
</p>

---

## Sobre el proyecto

Complemento para el editor de PCB de KiCad que automatiza la preparación de archivos para fabricación electrónica. Esta revisión añade la exportación de la lista de materiales (BOM) y las posiciones XY, además de los archivos Gerber y de perforación.

El complemento aparece con el nombre **Plugin Kicad Demo** en el código. La metadata declara la versión del paquete `1.0.0` y KiCad `9.0` como versión objetivo; V2 identifica esta revisión del repositorio.

## Funcionalidades

| Exportación | Descripción |
| --- | --- |
| Gerbers | Cobre superior e inferior, máscaras, serigrafías y contorno de la placa; se exportan las capas habilitadas de esta lista |
| Perforaciones | Archivos de taladros Excellon |
| BOM | CSV agrupado por valor y encapsulado, con referencias y cantidad |
| Posiciones XY | CSV con referencia, valor, encapsulado, coordenadas en mm, rotación y cara |
| Interfaz | Botón de acción en el editor PCB y diálogo de resultado |

```mermaid
flowchart LR
    A[PCB abierta en KiCad] --> B[Plugin Kicad Demo]
    B --> C[Gerbers y taladros]
    B --> D[BOM.csv]
    B --> E[Posiciones_XY.csv]
```

## Instalación manual

1. Descarga o clona el repositorio:

   ```bash
   git clone https://github.com/ctayupanta/PLUGIN-KICAD-V2.git
   ```

2. Desde el editor PCB de KiCad, localiza la carpeta de plugins de acción mediante el menú de plugins externos (la ruta varía según el sistema operativo y la versión).
3. Crea una carpeta `PluginKicadDemo` dentro de ese directorio y copia en ella el **contenido** de `plugins/`: `__init__.py`, `plugin.py` e `icon.png`.
4. Reinicia el editor PCB o actualiza los plugins externos y busca **Plugin Kicad Demo**.
5. Si no aparece, revisa la consola de scripting y la compatibilidad de `pcbnew` y `wx` de tu instalación. No es necesario instalar `pcbnew` con pip para el uso normal dentro de KiCad.

La estructura de `metadata.json`, `plugins/` y `resources/` también permite preparar un paquete para el gestor de plugins de KiCad; el repositorio no incluye un ZIP de instalación publicado.

## Uso

1. Abre y guarda tu PCB en KiCad.
2. Ejecuta el complemento desde el menú de plugins externos o su botón de la barra de herramientas.
3. Busca el directorio `Fabricacion_PCB` junto al archivo de la placa.

```text
Fabricacion_PCB/
├── Archivos Gerber (.gbr)
├── Archivos de taladros (.drl)
├── BOM.csv
└── Posiciones_XY.csv
```

El código incluye un mensaje de éxito o error. La nomenclatura exacta de Gerbers y taladros depende de la API de KiCad.

## Código fuente

| Archivo | Función |
| --- | --- |
| [plugins/plugin.py](./plugins/plugin.py) | Implementación del complemento |
| [plugins/__init__.py](./plugins/__init__.py) | Inicialización |
| [metadata.json](./metadata.json) | Información y compatibilidad del paquete |
| [resources/icon.png](./resources/icon.png) | Icono del paquete |

## Consideraciones antes de fabricar

> [!IMPORTANT]
> Revisa los archivos en un visor Gerber y comprueba las convenciones de origen, rotación y cara con tu fabricante. El código actual no exporta capas internas de cobre ni pasta de soldadura; tampoco filtra automáticamente componentes DNP o excluidos de BOM/posicionamiento. Las coordenadas XY utilizan la posición de la huella, mientras que los Gerbers usan el origen auxiliar. Verifica su alineación antes del montaje. Para placas multicapa o ensamblaje SMT pueden requerirse exportaciones adicionales.

La compatibilidad se declara para KiCad 9. No se ha ejecutado aquí el complemento ni verificado la instalación; el código registra la acción tanto en `plugin.py` como en `__init__.py`, lo que podría provocar registros duplicados según el cargador de plugins.

## Autor y contribuciones

Desarrollado por **Christian Tayupanta — El Inge Tayu**.

- [Perfil de GitHub](https://github.com/ctayupanta)
- [Reportar un problema o proponer mejoras](https://github.com/ctayupanta/PLUGIN-KICAD-V2/issues)

## Licencia

La metadata del paquete declara **GPL-3.0**. No se incluye un archivo `LICENSE` con el texto completo de la licencia; se recomienda añadirlo para dejar claras las condiciones de distribución.

<p align="center">Si este proyecto te resulta útil, considera dejar una ⭐ en el repositorio.</p>
