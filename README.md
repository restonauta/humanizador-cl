# humanizador-cl

Skill para Claude Code que reescribe textos en español que suenan a IA para que suenen escritos por una persona. Usa el **español de Chile** como base, o el neutro latinoamericano si el texto es para varios países.

Está pensada para el trabajo de una agencia: captions, posts, textos web, propuestas, correos, fichas técnicas y descripciones de producto.

## Qué hace

- Saca las marcas típicas de la escritura con IA: "en el mundo actual", "cabe destacar", "sumérgete", "vibrante", "un sinfín de", "no solo X, sino Y", la regla de tres, los gerundios de relleno, los cierres "En definitiva…" y "¿Y tú, qué esperas…?".
- Ajusta el registro según el destino: redes, web, propuesta, ficha técnica o texto personal.
- Escribe con léxico chileno (computador, celular, auto, departamento, ustedes) y corrige el de España cuando se cuela.
- Respeta los chilenismos que ya trae el texto, pero no los agrega en textos de marca.
- Aplica la tipografía que se usa en Chile: comillas dobles, `$10.000`, `13,5 %`, fechas con el mes en minúscula, `+56 9 1234 5678`.

## Qué no hace

- **No toca los datos.** Precios, cifras, fechas, nombres, SKU, puntajes y textos legales quedan igual.
- **No inventa.** Si falta un dato para que el texto quede concreto, lo marca como `[falta dato: …]`.
- **No intenta engañar detectores de IA.** El objetivo es que el texto le sirva a quien lo lee.

## Uso

Se activa sola cuando pides cosas como:

```
Humaniza este texto.
Que este caption no suene a IA.
Revisa esta propuesta, está muy robótica.
Humaniza esto con mi estilo; aquí va un correo que escribí antes: [...]
Humaniza esto en neutro latino, es para un cliente de Perú.
```

Entrega el texto final y una lista corta de cambios. Si pides "solo el texto", te da solo el texto.

## Instalación

```bash
git clone https://github.com/restonauta/humanizador-cl.git ~/.claude/skills/humanizador-cl
```

Para actualizar: `git -C ~/.claude/skills/humanizador-cl pull`.

## Diferencias con la base

Parte de [willbytee-sudo/humanizer-mit](https://github.com/willbytee-sudo/humanizer-mit), que no impone variante. Esta versión:

- fija el español de Chile como base, con una tabla de léxico frente al de España y reglas para los chilenismos;
- saca la capa de antidetección (perplejidad, burstiness, niveles para pasar GPTZero o Turnitin) y la pregunta obligatoria por el nivel de intensidad;
- elige el registro según el destino del texto;
- suma reglas para no tocar datos ni inventar, y la tipografía chilena;
- cambia los ejemplos por casos de restaurantes, viñas y agencia;
- entrega más corta: el texto final y los cambios, sin el borrador salvo que se pida.

## Licencia

MIT. Ver [LICENSE](LICENSE). Basada en [blader/humanizer](https://github.com/blader/humanizer) y [willbytee-sudo/humanizer-mit](https://github.com/willbytee-sudo/humanizer-mit), que se apoyan en [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing).
