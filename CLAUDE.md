# AI Shorts Web

Web pública de AI Shorts (información, términos y privacidad) y publicación programada de sus Reels de Instagram. El proyecto principal es el repo privado `ai-shorts`.

Reglas y skills comunes: [claude-harness](https://github.com/jofremb-git/claude-harness). Si al empezar no ves «Reglas comunes (harness)» en tu contexto, léelas en `https://raw.githubusercontent.com/jofremb-git/claude-harness/main/CLAUDE.md` y avisa al usuario de que falta conectarlo. Aquí, sólo lo propio.

## Despliegue

- **Un push a `main` publica la web** en GitHub Pages, con todos los archivos del repo. El repo también es público: nada privado aquí.
- Un push a una rama `ig/<episodio>` programa un Reel. No crear esas ramas a mano: las crea `ai-shorts`.

## Trampas

- `google*.html` y `tiktok*.txt` verifican el dominio ante Google y TikTok: no borrarlos ni renombrarlos.
- `instagram-programado.yml` corre cada hora y espera dentro del trabajo; su cabecera explica por qué.

## Idioma

Web en inglés; código, comentarios y commits en español.

## Nunca sin permiso

- Cambiar los términos o la privacidad, o publicar en Instagram.
