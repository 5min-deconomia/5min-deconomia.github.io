# 5 min. de Economía

Sitio estático (GitHub Pages, sin build). El contenido vive en JSON: `index.html` (`<script id="site-data">`, las 6 ediciones más recientes) y `archivo.json` (las anteriores).

- Publicar o corregir ediciones: skill `nueva-edicion`.
- Infografías, videos, portadas y eventos: skill `agregar-multimedia`.
- Después de cualquier cambio de contenido: `python3 .claude/skills/nueva-edicion/scripts/generar_ediciones.py` (páginas `ediciones/<N>/`, sitemap y `llms.txt`).
- Antes de cada commit: `python3 .claude/skills/nueva-edicion/scripts/validar_sitio.py` (0 errores).
- Commits en español: `Edición 233 (1 dic 2026): …` / `Edición 233: …`.

## Reglas de la marca (mandan si una skill dice otra cosa)

- **Nada se publica sin el visto bueno de Rafael sobre la versión final**: ni commit a `main`, ni push, ni redes. Los videos de TikTok los sube él.
- **Frecuencia:** edición semanal, los viernes. No decir «diaria» al hablar de la serie.
- **Temas fijos en cada edición:** Chile, Venezuela y EE.UU. El resto rota: un país de Latinoamérica, un hecho mundial, una empresa o sector y una manera de cuidar el dinero. No repetir noticias recientes.
- **Cifras:** siempre con fuente comprobada. Si no se puede verificar, no se usa.
- **`body`:** 2 a 4 oraciones, normalmente 3.
- **`analysis`:** se llama «Breve lectura». 2 o 3 oraciones, cercanas y con tuteo, que terminan con un consejo práctico para el bolsillo. Sin opinión política ni recomendar comprar o vender.
- **Cita de cierre:** solo Séneca, Marco Aurelio o Epicteto, sobre el tiempo o la superación, sin repetir.
- **Lema:** «Información económica al grano».
- **Colores:** vino `#5C0E17`, vino profundo `#3A070E`, dorado `#C8A24A`, pergamino `#F1E7D6`, tinta `#151010`, caídas `#D9765A`.
- **Letras:** Playfair Display en títulos y Space Grotesk en datos. El ícono es siempre el reloj de arena de la marca.
- **Videos:** ritmo lento. TikTok sin música; Facebook, Instagram y web con la música de `5min-economia-221-resumen.mp4`.

## Revisión antes de entregar

- Vuelve a abrir la fuente de cada cifra y compárala en web, imágenes y textos.
- Corre `validar_sitio.py` (0 errores).
- La edición semanal la prepara una tarea programada. Antes de crear una completa, pregunta a Rafael si ya está lista, para no duplicarla.
