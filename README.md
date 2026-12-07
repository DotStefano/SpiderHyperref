<p align="center">
  <img src="spiderhyperref_icono_limpio.png" alt="Logo de SpiderHyperref" width="128">
</p>

# SpiderHyperref

Añade enlaces clicables a las citas, figuras y tablas de un PDF académico.

Selecciona el PDF, indica el formato de las citas (corchetes, paréntesis o superíndice) y las páginas de la bibliografía. SpiderHyperref crea una copia del documento con los enlaces: cada cita lleva a su entrada en la bibliografía, y cada mención de figura o tabla lleva a su leyenda.

## Descargar la app

No hace falta instalar Python. Descarga la versión para tu sistema desde la última release:

- **macOS:** [SpiderHyperref-macos.zip](https://github.com/DotStefano/SpiderHyperref/releases/latest/download/SpiderHyperref-macos.zip). La primera vez, haz clic derecho sobre la app y elige **Abrir**.
- **Windows 11:** [SpiderHyperref-windows.zip](https://github.com/DotStefano/SpiderHyperref/releases/latest/download/SpiderHyperref-windows.zip). Si aparece SmartScreen, pulsa **Más información** y luego **Ejecutar de todas formas**.
- **Linux:** [SpiderHyperref-linux.tar.gz](https://github.com/DotStefano/SpiderHyperref/releases/latest/download/SpiderHyperref-linux.tar.gz). Descomprime, dale permisos con `chmod +x SpiderHyperref` y ejecútalo.

## Uso

1. Pulsa **Seleccionar PDF** y elige el documento.
2. Marca el formato de las citas: corchetes `[1]`, paréntesis `(1)` o superíndice.
3. Indica desde qué página a qué página está la bibliografía.
4. Si quieres, activa **También enlazar figuras y tablas**.
5. Escribe el nombre del PDF de salida, o deja el propuesto.
6. Pulsa **Crear PDF con enlaces**. La copia con los enlaces se guarda junto al original.

## Ejecutar desde el código

```bash
pip install -r requirements.txt
python3 spiderhyperref.py
```

## Opciones

- **Formato de las citas:** corchetes `[1]`, paréntesis `(1)` o superíndice.
- **Figuras y tablas:** enlaza las menciones «Figura n» y «Tabla n» con sus leyendas.
- **Bibliografía:** rango de páginas donde está la lista de referencias.
- **Nombre de salida:** el PDF nuevo se guarda junto al original.

## Limitaciones

- Las leyendas de figuras y tablas deben empezar por «Figura n.» o «Tabla n:».
- Los años entre paréntesis, como `(2021)`, se detectan como citas en el modo paréntesis.
- La detección de superíndices depende de cómo se generó el PDF.

## Licencia

MIT. Consulta el archivo [LICENSE](LICENSE).
