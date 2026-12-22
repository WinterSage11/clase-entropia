# Entropía, bits y loss, explicados para humanos

Clase interna de unos 50 minutos sobre teoría de la información para el equipo de IA.
Presentan Francisco Lozano y Gibrán Morales.

## Qué hay en el repo

| Archivo | Qué es |
|---|---|
| `index.html` | Landing de la clase: agenda, glosario y enlaces |
| `deck.html` | Las diapositivas (26), con notas para el expositor |
| `juego.html` | Minijuego "El corredor que aprende": la loss en vivo |
| `laboratorio.html` | Laboratorio de información de Gibrán (17 pantallas interactivas) |
| `reto.html` | Solo el reto de las ocho palabras, sin respuestas, para mandarlo a los asistentes |
| `guia.html` | Guía visual de entropía, con un explorador interactivo |

Son páginas estáticas: no hay build ni dependencias. Para probarlas en local, abre `index.html`
o levanta un servidor con `python3 -m http.server` y entra a `http://localhost:8000`.

## Cómo usar el deck

- `←` `→` o espacio: avanzar y retroceder (en el teléfono, desliza)
- `N`: mostrar u ocultar las notas del expositor
- `J`: abrir el juego al lado de las diapositivas (modo "gameplay de fondo")
- `F`: pantalla completa
- La URL guarda la diapositiva actual (`deck.html#s12`)

Reparto: Francisco da las partes 1 y 2 (sorpresa, bits, nats, entropía);
Gibrán da las partes 3 y 4 (entropía cruzada, KL, loss en la práctica). La demo y las preguntas son de los dos.

## El minijuego

Un robot corre por tres carriles y tiene que pasar por la puerta abierta. La puerta abierta sigue un patrón
con azar: casi siempre se mueve un carril a la derecha, pero no siempre. El "modelo" cuenta lo que ha visto
y predice probabilidades para cada carril. En cada puerta se calcula `loss = −ln(prob. del carril correcto)`.

- Empieza en ln 3 ≈ 1.10 (no sabe nada: adivina al azar).
- Baja hasta un piso de unos 0.64 nats, que es la entropía del patrón. No llega a cero porque el patrón tiene azar.
- Con "Juego yo" (o con las flechas, o tocando un lado de la pantalla) juegas tú. Tu apuesta vale 80% al carril
  donde estás: si te equivocas, pagas −ln(0.1) ≈ 2.3.

## Publicarlo en GitHub y Cloudflare Pages

1. Crea un repo en GitHub (por ejemplo `clase-entropia`) y sube estos archivos:
   ```bash
   git init
   git add .
   git commit -m "Clase de entropía y loss"
   git branch -M main
   git remote add origin git@github.com:TU-USUARIO/clase-entropia.git
   git push -u origin main
   ```
2. Para colaborar: en el repo, Settings → Collaborators → agrega la cuenta de tu compañero.
3. En el panel de Cloudflare: Workers & Pages → Create → Pages → conecta el repo de GitHub.
   - Framework preset: ninguno
   - Build command: vacío
   - Build output directory: `/`
4. Cada `git push` a `main` vuelve a publicar el sitio solo.

### Dominio propio

- Compra el dominio en Cloudflare (Domain Registration) y, en el proyecto de Pages, ve a Custom domains → agrega el dominio.
- Ojo con la terminación: `.xys` no existe; lo más probable es que quieran `.xyz` (por ejemplo `francisco-lozano.xyz`).
  Revisen precio y disponibilidad antes de elegir: `.ai` suele costar bastante más que `.xyz`.
