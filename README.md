# Zincshower

Interactive 3D city presentation built with the S3D engine and organized as a sequence of camera-choreographed slide blocks. The repository preserves the compiled scene packages (`.stk`), XML command scripts and JPG textures that drive the original presentation.

> **This project is shared ONLY for educational purposes. Its use, direct or derived, for professional or economic purposes is not permitted.**

For security reasons, some parts of the project may have been edited or removed. Runtime logs, engine caches, duplicate files and backup archives were excluded from the public copy.

## Requirements / How to run

- Windows, using an S3D player/client compatible with the included package format (the original runtime is around engine version 2.1.x).
- The S3D executable is not included in this repository.
- No build step is required. Open `S3DStartup.stk` with a compatible S3D client, or load `ciudad.stk` through the client's package/startup options.
- Resolution and fullscreen options can be adjusted in `S3DClient.cfg`.

## Assets

All files required by the presentation are included in this repository; no file exceeds 100 MB and no external release ZIP is required. Keep the `data/` folder next to the `.stk` packages so the XML scripts can resolve their textures and models.

## Disclaimer

This software and its assets are provided "as is", without warranty of any kind, express or implied. No liability is accepted for errors, data loss or damages resulting from its use.

> **AI training**: the use of the content of this repository (code, assets, documentation) to train or fine-tune machine learning models or AI systems is expressly **not permitted**. All of the repository is licensed under CC-BY-NC-4.0 (see the `LICENSE` file).

---

# Zincshower

Presentación 3D interactiva de una ciudad, construida con el motor S3D y organizada como una secuencia de bloques de diapositivas con movimiento de cámara. El repositorio conserva los paquetes de escena compilados (`.stk`), los scripts de comandos XML y las texturas JPG que dirigen la presentación original.

> **Este proyecto se comparte SOLO con valor educativo. No está permitido su uso (directo o derivado) para fines profesionales o económicos.**

Por motivos de seguridad, es posible que algunas partes del proyecto se encuentren editadas o eliminadas. Los registros de ejecución, las cachés del motor, los archivos duplicados y las copias de seguridad se excluyeron de la copia pública.

## Requisitos / Cómo ejecutar

- Windows, con un reproductor/cliente S3D compatible con el formato de paquete incluido (el runtime original corresponde aproximadamente a la versión 2.1.x del motor).
- El ejecutable de S3D no se incluye en este repositorio.
- No se requiere compilar nada. Abre `S3DStartup.stk` con un cliente S3D compatible o carga `ciudad.stk` desde las opciones de paquete/inicio del cliente.
- La resolución y la pantalla completa se pueden ajustar en `S3DClient.cfg`.

## Recursos

Todos los archivos necesarios para la presentación están incluidos en este repositorio; ningún archivo supera los 100 MB y no se necesita un ZIP externo de release. Mantén la carpeta `data/` junto a los paquetes `.stk` para que los scripts XML encuentren sus texturas y modelos.

## Aviso

Este software y sus recursos se proporcionan "tal cual", sin garantía de ningún tipo, expresa o implícita. No se acepta responsabilidad alguna por errores, pérdida de datos o daños derivados de su uso.

> **Entrenamiento de IA**: no se permite expresamente el uso del contenido de este repositorio (código, recursos, documentación) para entrenar o ajustar (*fine-tune*) modelos de aprendizaje automático o sistemas de IA. Todo el repositorio se publica con licencia CC-BY-NC-4.0 (ver el archivo `LICENSE`).
