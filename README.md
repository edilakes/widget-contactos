# Widget de Contactos

Widget autocontenido (HTML + CSS + JS) para insertar en widgets **Free HTML** (por ejemplo, en Red Profesional).

## Características
- Listado de contactos con nombre, cargo, email, telefono y organizacion
- Buscador por uno o varios términos
- Botones: Anadir, Editar, Eliminar, Vaciar todo
- Exportar/Importar JSON (archivo)
- Exportar vCard 3.0 (.vcf)
- Enlaces mailto: y tel: en la tabla (funcionan en el navegador)
- Persistencia en localStorage del navegador

## Uso
1. Copia el contenido de `widget/widget.html`.
2. Pégalo en el widget **Maquetación → Free HTML** de tu grupo.
3. Usa **Importar JSON (archivo)** para cargar contactos desde un archivo `.json`.
4. Usa **Exportar JSON** o **Exportar vCard** para respaldar los datos.

## Estructura del proyecto
```
widget-contactos/
├── widget/widget.html
├── README.md
├── LICENSE
└── .gitignore
```

## Notas sobre seguridad (Red Profesional / Elgg)
- No usar emojis ni caracteres de 4 bytes UTF-8 en el HTML del widget (provocan error 500 al guardar).
- No usar `<form>`, `<input type="file">` ni `fetch()` dentro del widget, ya que Elgg los interpreta como datos del widget y lanza el error al guardar.
- Este widget usa `type="file"` únicamente para el botón de importar; si tu instancia de Elgg lo bloquea al guardar, sustituye el input por un `prompt` que pegue el texto JSON.
