# Pendientes de Showdown Thor

Lista de cambios acordados y fallos encontrados jugando en la Thor.
Se hacen todos juntos en un mismo PR cuando David lo diga.

## 0. Separación en dos apps (26 nov) — HECHO

- La Thor y el móvil son ya dos apps distintas (`Showdown-Thor.apk` y `Showdown-Movil.apk`).
- La Thor vuelve a la versión del 19 de noviembre (Grafito, dos pantallas) con lo del PR 6.
- Sin fondos en la Thor de momento: se harán de nuevo, poco a poco.
- Lo siguiente: comprobar el teambuilder y poder retar a otros jugadores en la Thor.

## 0b. Mejoras traídas a la Thor (26 nov) — HECHO, falta probar en la Thor

- Botones con menú (cruceta + A, B atrás, X equipo, Y Tera, R2 ficha, L1/R1 pestañas).
- Calculadora sin iluminación del ataque marcado.
- Inicio en castellano con Ladder, Buscar usuario y Amigos; los retos salen en el Inicio.
- Daño en cada ataque («45–53%», «KO») junto a la eficacia (en individuales).
- Dobles: eficacia en grande al elegir a quién atacar.
- Estado del campo con turnos y clima animado.
- Resumen del turno en filas (abajo, encima de Calculadora, Rival y Equipo).
- Formatos: ◀ ▶ pasan por todos (también favoritos y últimos jugados).
- Historial con momentos clave de cada combate.
- Ayuda del equipo (Resumen, Completar, Velocidades) en la pantalla de abajo: pestaña «TU EQUIPO».
- Botones de volumen = sonido del juego.
- Fuera, a propósito: fondos nuevos y estilo en inglés.

## 1. Botones nuevos: esquema sencillo con menú (acordado)

Se quita el ataque directo con Y X B A. Los ataques se eligen con la cruceta, como en el resto de la app.

| Botón | En combate |
|---|---|
| Cruceta | moverse por los ataques (el cursor sale siempre, ya en el primero) |
| A | usar el ataque marcado · durante la animación, la salta |
| B | volver / deshacer la elección (también en dobles) |
| X | Pokémon: abrir el equipo para cambiar |
| Y | Tera |
| R2 | ficha del ataque o Pokémon marcado / inspeccionar |
| L1 / R1 | pestaña anterior / siguiente de la pantalla de abajo |
| Start | Inicio ⇄ combate |
| Select | mantener = ayuda |
| L2, L3, R3 | libres |

- Los ataques siguen en 2×2 con el color de su tipo, pero sin las letras Y X B A en el círculo.
- Inicio: A busca combate, la cruceta ◀ ▶ cambia el formato, L1 / R1 pasan las pestañas de abajo (Inicio, Historial, Guía).
- Buscando y fin de combate: igual que ahora.
- Actualizar la ayuda (mantener Select), las píldoras de la pantalla (L1 EQUIPO, R1 Tera) y el README.

## 2. Pantalla de abajo

- Quitar la iluminación del ataque marcado en la calculadora (pone nervioso).

## 3. Ya hecho, pendiente de instalar (PR 6)

- Dobles: Pokémon más pequeños para que no queden pegados.
- Chat: tus ataques resaltados en ámbar.
- Orden de turno de todos los que están en el campo (Calculadora y Rival).
- Stick derecho: ejes alternativos si el mando no tiene los normales.
- Mantener Select = ayuda siempre; botón «Restablecer» en la calculadora.
- GitHub fabrica la app con cada cambio (repositorio privado).

## 4. Fallos que vaya encontrando David

- **Pasar la Thor al inglés** — HECHO: todo en inglés menos la guía de Monotype Volador, tus notas y las columnas de la hoja de Google (en castellano como tu hoja).
- Sprites en dobles: se dejan así de prueba; David irá diciendo.

### Prueba del 26 nov (dobles, fotos) — ARREGLADO (falta probar en la Thor)

Nota: los rivales en dobles siguen algo juntos (Showdown los coloca así); las barras ya no los tapan.

Combate
1. Dobles: después de elegir un ataque, al inspeccionar no se puede pasar a los Pokémon rivales.
2. La ficha (Pokémon o ataque) es un cuadro blanco de Showdown: no va con el estilo, el marco naranja
   no coincide con lo que señala y se corta abajo. Hacerla oscura (Grafito) y que se vea entera.
3. La pista de arriba aún dice «B / L3: salir» (L3 ya no hace nada): ponerla al día.
4. Dobles: las barras de vida tapan a los Pokémon (la de Seviper tapa al rival, la de Hitmonlee
   se monta sobre la de Seviper) y los rivales siguen muy juntos (Calyrex pegado a Registeel).
5. Ataques: el nombre se corta mucho («Flamethro…», «L…», «D…», «S…») desde que llevan el daño;
   el daño se monta sobre el tipo («Psíquico») y la línea de PP se corta abajo.
6. Elegir objetivo en dobles: la eficacia grande (x4, x1, x½) tapa el nombre del Pokémon; el hueco
   de la izquierda queda vacío y descuadrado.
7. Botón de Tera: la etiqueta del tipo («FIRE», «FAIRY») sale cortada y en inglés.
8. Botón «Skip» en inglés.

Pantalla de abajo
9. Calculadora en dobles: solo calcula contra un rival (Registeel); poder elegir contra cuál.
11. No se ve en la escena qué ataque usa cada Pokémon: sacar un cartel durante la animación
    («Calyrex usa Protect»), con el color del tipo, en el lado de quien ataca.
12. Chat (abajo): resaltar el ataque de TODOS los Pokémon, no solo los tuyos: tuyos en ámbar y los
    del rival en otro color, para verlos siempre de un vistazo.

Retos
14. Al retar a alguien (Buscar usuario → Challenge) te lleva al Inicio normal de Showdown, claro y sin
    nuestro estilo. Hacer el reto desde la app: elegir formato y equipo con la cruceta y luego volver a
    nuestro Inicio con «Retando a X… · CANCELAR». Y el Inicio normal de Showdown, en oscuro (Grafito).
15. Cuando te retan, el formato se lee poco: ponerlo grande y claro («Random Battle · Gen 9 ·
    equipo aleatorio»), y si es con equipo, decir que hay que elegirlo.
16. El cuadro del reto se monta sobre tu nombre (arriba a la derecha): bajarlo o mover el nombre.
17. (Va bien: el aviso de reto sale en el Inicio con Aceptar / Rechazar.)
18. (Va bien: resumen del turno en filas, orden de turno, «más lento que…» en Rival.)

- (se van añadiendo aquí)

### Prueba del 29 nov (ya en inglés, repositorio público)

Propuesto y pendiente del OK de David:
19. Botones de ataque: el nombre se corta («Gunk S…», «Knock …», «Super …») y los PP se cortan abajo.
    Propuesta: nombre entero en la 1.ª línea; 2.ª línea tipo · PP a la izquierda y daño a la derecha;
    la eficacia (x2, x½) en una etiqueta pequeña en la esquina de arriba, por fuera; botón algo más alto.
20. Daño fijo (Super Fang, Seismic Toss…) sale «0–0%»: no poner daño en esos.
21. Dobles: las barras de vida siguen montadas (Sableye/Lumineon y Sunflora/Lumineon se pisan arriba;
    Blastoise y Breloom flotan lejos de sus Pokémon). Propuesta: la app pone cada barra justo encima
    de su Pokémon mirando dónde está.

Fallo grave:
22. Se queda pillado en INSPECT en dobles: después de elegir el ataque de Blastoise, para Breloom sale
    el menú «Battle / Switch» en vez de los ataques, el aviso «INSPECT…» se queda fijo arriba y no hay
    cursor. Revisar: que R2/B salgan siempre de la inspección, que el aviso se quite, y que en dobles se
    abran solos los ataques del segundo Pokémon (antes del cambio de R2 se abrían).
23. Dobles, elegir objetivo: sale la lista de objetivos (Sunflora, Lumineon, Deoxys, Breloom) con
    «Battle / Switch» al lado, y con A no entra (no elige el objetivo). Va con el 22: revisar que el
    cursor y A funcionen en la elección de objetivo.
24. Pantalla de abajo (TEAM, RIVAL, CALC): poner el dibujo de cada Pokémon (icono/sprite pequeño) en
    vez del círculo con las iniciales («DE», «BR»), para reconocerlos de un vistazo.

