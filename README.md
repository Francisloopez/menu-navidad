# Votación del menú de Navidad 2026

App web (HTML + JS) para que tus amigos elijan el menú del Restaurante San Blas.
Datos en Supabase, alojada gratis en GitHub Pages.

## 1. Crear la base de datos en Supabase
1. Entra en https://supabase.com, crea cuenta y pulsa **New project** (nombre: `menu-navidad`, guarda la contraseña, elige región cercana).
2. Espera a que termine de crearse.
3. Ve a **SQL Editor** > **New query**, pega todo el contenido de `supabase.sql` y pulsa **Run**.
4. Ve a **Project Settings > API** (o **API Keys**). Copia:
   - **Project URL**
   - La clave pública **anon / publishable**. Nunca uses la `service_role`.

## 2. Poner tus datos en la app
Abre `index.html` con el Bloc de notas y cambia estas dos líneas:

```js
const SUPABASE_URL = "https://TU-PROYECTO.supabase.co";
const SUPABASE_KEY = "TU_ANON_PUBLIC_KEY";
```

La clave anon es pública por diseño. La seguridad la dan las reglas (RLS) del `supabase.sql`.

## 3. Probar en tu PC
Haz doble clic en `index.html`. Vota con un nombre de prueba y comprueba que aparece en el resumen.
(Para limpiar pruebas: Supabase > Table Editor > `votos` > borra las filas.)

## 4. Subir a GitHub (Windows)
1. Instala Git: https://git-scm.com/download/win (todo por defecto).
2. Crea cuenta en https://github.com y pulsa **New repository**: nombre `menu-navidad`, **Public**, sin README. Pulsa **Create repository**.
3. Abre la carpeta del proyecto, clic derecho > **Open Git Bash here** (o PowerShell) y ejecuta:

```bash
git init
git add .
git commit -m "Votación menú Navidad"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/menu-navidad.git
git push -u origin main
```
(La primera vez te pedirá iniciar sesión en GitHub.)

## 5. Publicar con GitHub Pages
1. En el repositorio: **Settings > Pages**.
2. En **Source** elige **Deploy from a branch**, rama **main**, carpeta **/ (root)** y pulsa **Save**.
3. En 1-2 minutos tendrás el enlace: `https://TU-USUARIO.github.io/menu-navidad/`
4. Envía ese enlace a tus amigos.

## Actualizar cambios
```bash
git add .
git commit -m "Cambios"
git push
```

## Cómo funciona
- Cada nombre vota una vez (no distingue mayúsculas ni espacios extra).
- Si alguien vuelve a entrar con su nombre, se carga su voto y puede cambiarlo. Queda con la etiqueta **Voto modificado** en el resumen.
- Arriba del resumen se ve el total por opción y abajo el listado individual.

## Límites (sin login)
Cualquiera con el enlace puede votar o modificar el voto de otro si escribe su mismo nombre. Para un grupo de amigos suele bastar. Nadie puede borrar votos desde la web; para eso usa el panel de Supabase.
