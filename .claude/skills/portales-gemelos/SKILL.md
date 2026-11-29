---
name: portales-gemelos
description: Los portales de Mauricio (web-mauricio) y de Fernanda (web-fernanda) son gemelos: misma plantilla, mismo CMS, misma base. Usar antes de cambiar código, estilos, panel o datos en cualquiera de los repos, y antes de publicar.
---

# Portales gemelos (Mauricio y Fernanda)

## Regla central
**La paridad es la opción por defecto, no una obligación: los dos portales se desarrollan siempre juntos.** Un cambio de marca personal (código, estilos, panel, datos) se hace en los dos, salvo que sea exclusivo de un sitio (ver «Diferencias») o que el usuario pida expresamente hacerlo en uno solo. Si el pedido menciona uno solo, asumir que aplica a ambos y confirmar solo si hay duda; si queda algo distinto a propósito, avisar qué. Mejor no mezclar estilos, componentes o tecnologías distintas entre los dos sin que el usuario lo decida.

| | Mauricio | Fernanda |
|---|---|---|
| Carpeta | `D:\Dev\_Mauglab\servidor\web-mauricio` | `D:\Dev\_Mauglab\servidor\web-fernanda` |
| Repo / rama | `mauricioglab/mauricioglab.github.io` / `master` | `FerTarraga/fertarraga.github.io` / `main` |
| Dominio | mauricio.expertotech.com.ar | fernanda.expertotech.com.ar |
| `SITE_ID` en la base | `mauricio` | `fernanda` |
| Código de datos | `src/utils/` | `src/lib/` |
| Páginas | `src/pages-personal/`, `src/pages-shared/` | `src/pages/`, `src/components/pages/` |
| Hosting | GitHub Pages | GitHub Pages |

Stack igual en ambos: Astro 5 (sitio estático) + Preact (panel `/admin/`) + Supabase propio (`https://api.velocitylab.com.ar`). Los datos viven en tablas con columna `site`.

## Backend
- **`D:\Dev\_Mauglab\servidor\infra`** — backend, migraciones y docs (repo git local, sin remoto).

## Archivos que normalmente son IDÉNTICOS entre los dos portales (salvo la ruta de los imports)
- `src/styles/personal-profile.css`, `src/styles/admin.css`.
- Panel: `AdminShell.tsx`, `AbmResource.tsx`, `CasesModule.tsx`, `BlogModule.tsx`, `SocialsEditor.tsx`, `SectionsEditor.tsx`, `ImagesModule.tsx` (sección «Imágenes»: lo que cambia entre portales llega por props desde `AdminApp.tsx`), `shared/WizardModal.tsx`, `shared/BusyOverlay.tsx`.
- Reparto de la galería de Sobre mí: `src/data/gallery-slots.ts` (lo usan el sitio y el panel).
- Modelo de casos: `src/data/case-model.ts`, `src/data/case-templates.ts`, `CaseModal.astro`, `CaseBlock.astro`.
- Lectores con valores por defecto: `content.ts`, `portal-data.ts` (la interfaz `SiteSettings.sections` es igual en ambos), iconos de redes.
Cada sitio define SUS módulos en `AdminApp.tsx`, SUS recursos en `src/data/admin-resources.ts` y SUS valores por defecto en `src/data/settings-defaults.json`.
Al terminar, comparar los pares con `diff` (ignorando `../utils` vs `../lib`) para ver en qué divergieron y confirmar que es a propósito.

## Diferencias legítimas
- **Zona Lab, Curiosidades y el Teleprompter (`/lab/teleprompter/`) son solo de Mauricio.** Fernanda no los tiene: en su panel solo aparece la sección «Eventos» y su `curiosidades` queda en `false`.
- «Curiosidades» (`/curiosidades/`: juego del mate y rincón retro) se activa con el interruptor `site_settings.data.sections.curiosidades` (panel → Secciones). El juego del mate solo se carga en esa página.
- Zona Lab admite recursos de tipo «herramienta» (`source_type = 'herramienta'`, enlace interno): artículo + botón «Abrir herramienta».
- Blog: Mauricio usa `BlogLayout.astro` (título + pestañas Artículos | Zona Lab + barra lateral con buscar, etiqueta y archivo); Fernanda usa `Base.astro` con `.pt-blog`. Mismo esquema visual, distinto layout.
- Contenido, textos, colores de marca y proyectos son de cada persona.

## Datos y backend (`D:\Dev\_Mauglab\servidor\infra`)
- Migraciones SQL en `supabase/migrations/` (aplicar en el servidor Contabo, alias SSH `contabo`; respaldar antes). Edge Function `blog-ai` en `supabase/functions/blog-ai/` (se despliega copiándola a `/opt/stack/supabase/volumes/functions/` y reiniciando `functions`).
- Seguridad: RLS por `profiles(role, site)` + `is_site_admin(site)` (un perfil con `site='*'` administra todos los sitios). Las tablas de contenido tienen el trigger `trigger_site_rebuild`, que dispara `repository_dispatch` según `private_settings` (`github_repo_<site>` / `github_token_<site>`).
- Todo contenido nuevo lleva `site`, pares `*_en` para inglés y respeta RLS. Un cambio de esquema se aplica una sola vez, pero el código que lo usa va en los dos repos.

## Flujo de trabajo
1. Leer ambos repos antes de tocar; hacer el cambio en uno y replicarlo en el otro.
2. Build de ambos: `npx astro build` en cada carpeta.
3. Probar en local sirviendo `dist` (cada build borra `dist`: reiniciar el servidor estático).
4. Mostrar al usuario qué cambió en cada sitio y preguntar «¿publico ambos?».
5. Solo con un sí explícito: commit y push en los dos (`master` / `main`) y revisar GitHub Actions con `gh run list`.

## Reglas que no se rompen
- **Nunca push sin un «sí, publicar» del usuario para ese cambio.** Un sí anterior no vale para el siguiente.
- Crear repos, cuentas, Cloudflare Access, DNS o secretos: pedirlo al usuario una por una. Nunca imprimir ni pegar contraseñas, tokens ni claves. Los secretos de reCAPTCHA viven solo en Formspree.
- Pruebas de panel solo con usuarios descartables creados para eso; borrarlos al terminar y comprobar que quedan 0.
- Los CV son privados. Las diapositivas nunca van en «Sobre mí» ni en Inicio.
- El CV en inglés de Fernanda necesita su revisión.

## Trampas conocidas
- Astro: una regex con `{n,}` dentro de una expresión JSX rompe el compilador; calcular en el frontmatter.
- Scripts largos en Python: escribirlos con la herramienta Write (los heredocs con comillas fallan) y ejecutar con `PYTHONIOENCODING=utf-8`.
- Un `<form>` dentro de `<p>` se rompe: usar `<div>`.
- Los `git add` en Windows avisan de CRLF; es normal.
