# Entrega: Raíz y Brisa

Diego Emmanuel Hernández Arreola

- Sitio en Vercel: https://raiz-y-brisa.vercel.app
- Repositorio: https://github.com/diegohernandez-code/raiz-y-brisa

---

## Parte 1. Lo que estaba mal

Lista hecha antes de cambiar nada, comparando el sitio contra `contexto.md`.

### Datos falsos o equivocados
1. El jabón de avena aparecía a $150. El precio real es $180 (en index, productos y en el JSON-LD).
2. En Contacto el teléfono decía 442 555 **0124**. El real es 442 555 **0142**.
3. Decía "más de 5 años de experiencia". La fundaron en 2024.
4. Decía "certificados por COFEPRIS". No tienen certificaciones.
5. Decía "enviados en 24 horas". La entrega real es de 3 a 5 días hábiles.
6. Tenía dos testimonios inventados (María G. y Ana P.). Todavía no tienen testimonios.
7. Decía "© 2019", antes de que existiera el negocio.
8. "Envío gratis en todos los pedidos": con los números de contexto.md eso le hace perder dinero (ver parte 3).
9. Faltaban el correo, el horario, el enlace de WhatsApp y el tiempo de entrega, que son lo que más le importa a la clienta.
10. Textos genéricos que no dicen nada: "Bienvenidos a nuestra página web", "Somos una empresa dedicada a la venta de productos".

### Enlaces
11. El menú "Catálogo" apuntaba a `#catalogo`, pero la sección tenía `id="catalogo-productos"`: no llevaba a ningún lado.
12. Tres botones ("Clic aquí", "Haz clic aquí") con `href="#"`: no hacían nada. Era la única forma de comprar.
13. El teléfono y el correo no se podían pulsar (sin `tel:`, `mailto:` ni wa.me).
14. `og:image` apuntaba a `img/og-compartir.png`, que no existe: al compartir el link en WhatsApp no salía imagen.
15. Se cargaba jQuery desde otro servidor y no se usaba.

### Google
16. `robots.txt` con `Disallow: /`: le prohibía a Google entrar a todo el sitio.
17. `<meta name="robots" content="noindex, nofollow">`: otra vez le decía a Google que no lo mostrara.
18. El canonical apuntaba a otro sitio (`tiendaejemplo-copia.com`): Google trataría la página como copia.
19. `sitemap.xml` con `http://localhost:3000/`.
20. `lang="en"` en un sitio en español.
21. Las dos páginas se llamaban "Home" y no tenían meta description.
22. Varios `h1` en la misma página y títulos desordenados (h4 antes que h3).
23. Imágenes sin alt o con alt inútil ("imagen", "foto1").
24. El JSON-LD solo tenía el jabón y con el precio equivocado ($150).

### Celular
25. No tenía `meta viewport`: en el celular se veía como escritorio en miniatura.
26. Todo con ancho fijo de 1100px y tarjetas con `float`: se salía de la pantalla.
27. La foto principal pesaba 3.2 MB (3000×2000): tardaba mucho con datos móviles.
28. Letras de 10 a 13px y botones con 2px de relleno: no se podían leer ni pulsar con el dedo.
29. Un `alert("Bienvenido a nuestra tienda!!!")` salía cada vez que abrías la página.

### Diseño
30. Cinco tipografías (Comic Sans, Impact, Courier New, Georgia y sans-serif). La regla es máximo dos.
31. Colores fuera de marca (rosa #ff00aa, cian, amarillo, verde, morado, naranja).
32. Contraste ilegible: texto #d0d0d0 sobre fondo claro, botón #eeeeee sobre #dddddd, pie #555 sobre #333.
33. Fotos de producto de 600×600 estiradas a 340×120: deformadas y sin proporción consistente.
34. Varios botones genéricos en vez de un solo botón principal que diga qué pasa al pulsarlo.
35. Código de prueba en `main.js` (`console.log`, función que pone el fondo rojo).
36. Las fotos de producto son fondos de color, no fotos reales. contexto.md no trae fotos, así que no se pueden inventar: quedan en su lugar, con proporción 1:1, como [PENDIENTE] hasta que Lucía mande las suyas.

### Los tres problemas que más dinero o clientes le hacen perder a Lucía

1. **Google no podía mostrar el sitio** (robots.txt `Disallow: /` + `noindex` + canonical a otro dominio). Ninguna persona que busque "cosmética natural Querétaro" lo iba a encontrar. Es tráfico gratis que se perdía completo.
2. **No había forma de comprar.** Los botones iban a `#`, el teléfono de Contacto estaba mal (0124) y no había enlace a WhatsApp. Sus clientas piden por WhatsApp desde el celular; si el botón no hace nada y el número está mal, la venta se va a la competencia.
3. **"Envío gratis en todos los pedidos" + datos falsos.** Con envío gratis, cada jabón solo le cuesta $9.30 (−5.2% de margen) y la crema queda en 22.1%. Además, prometer 24 horas cuando tarda 3 a 5 días, presumir COFEPRIS sin tenerlo e inventar testimonios genera reclamos, devoluciones y riesgo legal en cuanto una clienta lo note.

---

## Parte 2. Mis skills

Mi agente fue Claude. Usé dos skills distintas.

### Skill 1: frontend-design (diseño)
- **Qué le pedí:** rediseñar el sitio siguiendo la sección 4 de contexto.md (salvia #5b7f6a, crema #f6f1e7, terracota #b5654a, texto #2b2b2b; una serif para títulos y una sans para texto; mucho espacio; fotos con la misma proporción) y que funcionara en celular.
- **Qué arregló:** cambió Comic Sans, Impact, Courier y Georgia por solo dos fuentes (Fraunces y Figtree), puso los colores de marca, dejó un solo botón principal ("Pedir por WhatsApp", con una nota de qué pasa al pulsarlo y el horario), fotos 1:1 sin deformar, un h1 por página y un diseño que se acomoda a 375px sin salirse de la pantalla.
- **Un problema que no vio:** puso el aviso de envío en blanco sobre salvia #5b7f6a. Se veía bien, pero al medir el contraste daba 4.48:1, abajo del 4.5:1 mínimo para texto normal. Lo encontré calculando el contraste de cada par de colores y lo cambié a salvia oscuro #476552 (6.46:1), en el commit "Contraste".

### Skill 2: dataviz (gráficas)
- **Qué le pedí:** una gráfica del margen de cada pedido con envío gratis, con los números de contexto.md, para explicarle a Lucía la decisión de la parte 3.
- **Qué arregló:** hizo `img/margen-envio.svg`. Su validador de colores marcó que el salvia oscuro y la terracota de la marca casi no se distinguen para una persona daltónica (ΔE 6.4 en protanopia) y que el salvia oscuro "se lee gris". Por eso las barras que no llegan al 30% llevan rayas además del color, y cada barra dice "cumple" o "no llega": la gráfica no depende solo del color.
- **Un problema que no vio:** el validador solo revisa colores, no el acomodo. En la primera versión, la etiqueta "Mínimo de Lucía: 30%" quedó encima del subtítulo y la línea punteada atravesaba el texto "no llega". Lo vi al abrir la imagen, moví la etiqueta y le puse fondo blanco al texto.

Los arreglos de Google (robots.txt, noindex, canonical, sitemap, títulos, JSON-LD) los hizo Claude sin una skill de SEO, revisando el sitio contra contexto.md. Los comprobé en el sitio publicado: robots.txt permite indexar, el canonical coincide con https://raiz-y-brisa.vercel.app y las 10 rutas (páginas, CSS e imágenes) responden 200.

---

## Parte 3. La decisión

Fórmula de contexto.md: margen = (precio − costo de producción − comisión − envío que paga el negocio) ÷ precio.
Comisión de la pasarela = 3.5% del cobro + $3.

![Margen por pedido con envío gratis](img/margen-envio.svg)

### Por producto, con envío gratis (el negocio paga $95)

| Producto | Precio | Costo | Comisión | Envío | Ganancia | Margen |
|---|---|---|---|---|---|---|
| Jabón de avena | $180 | $85 | $9.30 | $95 | −$9.30 | **−5.2%** |
| Crema de caléndula | $320 | $140 | $14.20 | $95 | $70.80 | **22.1%** |
| Set de regalo | $540 | $230 | $21.90 | $95 | $193.10 | **35.8%** |

Con envío gratis en todos los pedidos, el jabón solo **pierde dinero** y la crema queda debajo de 30%. Solo el set cumple. Lo que pide Lucía no se puede cumplir completo: o hay envío gratis en todo o hay 30% de margen en todo.

### Pedidos combinados con envío gratis

| Pedido | Total | Margen |
|---|---|---|
| 2 jabones | $360 | 22.1% |
| 1 jabón + 1 crema | $500 | 31.9% |
| 3 jabones | $540 | 31.1% |
| 1 set | $540 | 35.8% |
| 2 cremas | $640 | 37.4% |

Revisé todas las combinaciones: **desde $500, ningún pedido baja de 31.1%**. Abajo de $500 ninguno llega a 30%.

### Recomendación
Envío gratis **en pedidos desde $500**. En pedidos menores, el cliente paga los $95 de envío. Así:
- Lucía sí puede anunciar envío gratis, como la competencia.
- Ningún pedido baja de 30%: un jabón solo con envío pagado deja 45.8% y una crema sola 50.8% (la comisión ya calculada sobre el cobro con envío).
- El umbral de $500 empuja a agregar un producto: un jabón + una crema es justo $500.

No bajé ni subí precios porque los precios de contexto.md son los reales.

### Qué cambié en el sitio
- El aviso de arriba pasó de "ENVÍO GRATIS EN TODOS LOS PEDIDOS" a "Envío gratis en pedidos desde $500. En pedidos menores, el envío cuesta $95."
- Agregué la sección Envíos: a todo México, 3 a 5 días hábiles, gratis desde $500 (con el ejemplo jabón + crema o un set) y $95 abajo de eso.
- La página de productos repite la misma regla junto a los precios.
