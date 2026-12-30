# Azeroth Reader Converter for Windows

**[Download the latest converter for Windows](https://github.com/tavarespablo/AzerothReader-Converter/releases/latest)** · [Português](#português) · [Español](#español)

Choose the **Conversor.zip** asset under **Assets**. GitHub’s automatic source archives contain only this guide and the license. The Azeroth Reader addon is installed separately.

## Getting started

Free, offline companion for importing your own DRM-free text EPUBs. Requires
Python 3.12+ with Tkinter. Extract outside the game. Keep WoW closed while
changing the library. Your original EPUB is kept intact.

**Upgrading from 1.4 or earlier** — Back up the existing addon and its saved
variables. Before replacing the old addon, open a terminal in this converter
folder and run `python -B -X utf8 importar.py --migrate`. Check the reported book
count. If the command fails, keep the old installation. Add
`--addon "D:\World of Warcraft\_forever_\Interface\AddOns\AzerothReader"`
for a custom location. Install 1.5 after migration, before importing more books.

1. For a new installation, install the Azeroth Reader addon first.
2. Run **Importar livros.cmd**, choose **Addon folder** if needed, then **Import EPUB**.
3. Keep the two sibling folders AzerothReader and AzerothReader_Library enabled
   in WoW. Type /azerothreader and open Library. Only update AzerothReader.
4. Use **Back up** for a private copy of active books and available account
   data. Only restore trusted backups created on this installation and profile.

The converter writes local Lua data and textures. It does not contact a server.
Import only books you have permission to use. Never distribute your library,
backups or account files. Do not install converted Lua files from strangers.

## Português

[Baixar o conversor para Windows](https://github.com/tavarespablo/AzerothReader-Converter/releases/latest) · Em **Assets**, escolha o ZIP com **Conversor** no nome.

Extraia fora do jogo. Feche o WoW. Use Python 3.12+ com Tkinter no Windows.
Da 1.4 ou anterior, faça backup e execute **python -B -X utf8 importar.py --migrar**
antes de substituir o addon. Confira o total. Em caso de erro, preserve a instalação.
Instale a 1.5 e abra **Importar livros.cmd**. Selecione **Pasta do addon** para
apontar para AzerothReader. Em **Importar EPUB**, use livros textuais sem DRM.
Habilite os dois addons e use /ler. Preserve AzerothReader_Library ao atualizar.

## Español

[Descargar el conversor para Windows](https://github.com/tavarespablo/AzerothReader-Converter/releases/latest) · En **Assets**, elige el ZIP con **Conversor** en el nombre.

Extrae la carpeta fuera del juego. Cierra WoW. Usa Python 3.12+ con Tkinter en Windows.
Desde la versión 1.4 o anterior, crea una copia y ejecuta
**python -B -X utf8 importar.py --migrate** antes de sustituir el addon.
Comprueba el total. Si falla, conserva la instalación. Instala la versión 1.5.
Abre **Importar livros.cmd**. Selecciona AzerothReader en **Carpeta del addon**
e importa tus EPUB de texto sin DRM. Activa ambos addons y escribe /leer.
Conserva AzerothReader_Library al actualizar.

## Language / Idioma

Windows automatically selects the interface language. To override it, run
**python -B -X utf8 importar.py --manage --language enUS**.
Available values include enUS, ptBR, esES and esMX.

## License

[All Rights Reserved](LICENSE.txt). Free for personal use.
