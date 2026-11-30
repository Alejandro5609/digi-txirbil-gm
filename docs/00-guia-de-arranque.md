# Guía de arranque (Sprint 0)

Al acabar esta guía tendrás **tu propia web publicada en Internet** y sabrás cambiarla con ayuda de la IA.

> ⚠️ **Regla de oro:** tus contraseñas son como la llave de tu taquilla. No se dejan, no se apuntan en el código y no se pegan en el chat de la IA.

## Paso 1 · Cuentas
| Servicio | Para qué | Cómo |
|---|---|---|
| **GitHub** | Guardar tu web en la nube y publicarla | github.com → *Sign up*. Usa el correo del centro |
| **Google** (cuenta del centro) | Formularios y hojas de cálculo | La que ya usas en clase |

Activa la **verificación en dos pasos** en GitHub: *Settings → Password and authentication*. Es lo primero que hace un profesional de la nube.

## Paso 2 · Copia el proyecto (fork)
1. Abre el enlace del proyecto que te pase el profesor.
2. Pulsa **Fork** (arriba a la derecha) → *Repository name*: `taller-conectado-tunombre` → **Create fork**.
3. Pasa el enlace de tu fork al profesor por el aula virtual.

> 🔓 Tu fork es **público**: cualquiera puede verlo. No subas nunca contraseñas ni datos personales.

## Paso 3 · Publica tu web (GitHub Pages)
1. En tu fork: **Settings → Pages**.
2. *Source*: **Deploy from a branch**. *Branch*: **main**, carpeta **/(root)** → **Save**.
3. Espera 1–2 minutos y recarga la página. Arriba aparecerá tu dirección: `https://tuusuario.github.io/taller-conectado-tunombre/`.
4. Ábrela: **¡tu web ya está en Internet!** Apúntala en el README.

## Paso 4 · Abre tu taller de trabajo (Codespaces)
1. En tu fork: **Code → Codespaces → Create codespace on main**. Se abre un editor en el navegador.
2. Para ver tu web: en el explorador de la izquierda, clic derecho sobre `index.html` → **Show Preview**.
3. Abre el chat de **Copilot** (icono de arriba) y elige el modo **Agent**. Prueba esto:
   *«Lee AGENTS.md y docs/empresa-txirbil.md y explícame en 5 líneas qué vamos a hacer»*.

> 💡 **Al acabar la clase**, para el codespace: *Code → Codespaces → ⋯ → Stop codespace*. Las horas gratis son limitadas.

## Paso 5 · Tu primer cambio
1. Pide a Copilot: *«En index.html cambia el título por "Taller conectado de [tu nombre]"»*.
2. Míralo en la vista previa.
3. Guarda en la nube: icono de **Source Control** (ramitas) → escribe el mensaje `feat: cambio el título` → **Commit** → **Sync changes**.
4. Espera 1–2 minutos y abre tu web de GitHub Pages: **ya está publicado**.

Así trabajarás todo el trimestre:

```
pido a la IA → lo miro en la vista previa → commit + sync → GitHub Pages lo publica
```

## Si algo falla
| Problema | Solución |
|---|---|
| La web de GitHub Pages da error 404 | Espera 2 minutos. Revisa el paso 3 (rama `main`, carpeta raíz) |
| No veo los cambios en la web publicada | Recarga sin caché (`Ctrl + F5`) y comprueba que hiciste *Sync* |
| La vista previa no muestra los datos o los gráficos | Pulsa `F12` → *Console*, copia el error en rojo y pégaselo a Copilot |
