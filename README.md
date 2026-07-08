# Botánica El Buen Poll — Asesor Guiado
## Instrucciones de uso y mantenimiento

---

## ESTRUCTURA DE CARPETAS

```
buenpoll/
├── index.html       ← El asesor guiado (NO tocar)
├── catalogo.md      ← El catálogo editable por el cliente
├── vercel.json      ← Config Vercel (NO tocar)
├── imgs/            ← Carpeta de fotos de productos
│   ├── akete-basico.jpg
│   ├── veladora-grande.jpg
│   └── ... (agregar aquí las fotos)
└── README.md        ← Este archivo
```

---

## CÓMO ACTUALIZAR EL CATÁLOGO

El cliente edita SOLO el archivo `catalogo.md` — con cualquier editor de texto
(Bloc de notas, Word guardado como .txt, Notepad++, VS Code).

### Agregar un producto nuevo:
```
- PRODUCTO: Nombre del producto | Descripción corta. | foto: nombre-foto.jpg
```
Si no hay foto, omitir `| foto: ...`:
```
- PRODUCTO: Nombre del producto | Descripción corta.
```

### Marcar producto sin stock:
```
- AGOTADO: Nombre del producto
```

### Cambiar el diálogo del asesor en una subcategoría:
```
dialogo: ¿Nueva pregunta que quieres que haga el asesor?
```

---

## CÓMO AGREGAR FOTOS

1. Nombrar el archivo en minúsculas, sin espacios, con guiones: `akete-rojo.jpg`
2. Subir el archivo a la carpeta `imgs/` en Vercel
3. En el catálogo.md, agregar `| foto: akete-rojo.jpg` al producto

**Tamaño recomendado:** 600×600 px, JPG, máximo 200 KB por imagen.
Puedes comprimir en: squoosh.app

---

## CÓMO HACER DEPLOY EN VERCEL

1. Asegúrate de que la carpeta tenga:
   - `index.html`
   - `catalogo.md`
   - `vercel.json`
   - carpeta `imgs/` (aunque esté vacía)

2. Arrastra la carpeta completa a **vercel.com/new**

3. Vercel genera una URL tipo: `buenpoll-catalogo.vercel.app`

4. Para actualizar después: vuelve a arrastrar la carpeta o usa `vercel deploy`

**El catálogo.md tiene cache desactivado** — los cambios al catálogo
se ven inmediatamente sin necesidad de redesplegar.

---

## PARA EL CLIENTE — Actualizar el catálogo sin Vercel

Si el cliente quiere actualizar solo el catálogo.md sin pasar por ti:

1. Conéctalo a Vercel con su cuenta de GitHub
2. Sube el catálogo.md a un repositorio privado
3. Cada vez que empuje un cambio, Vercel redespliega automático

---

*Botánica El Buen Poll · Tecnología MAGNETIA · IMMERSIO Software*
