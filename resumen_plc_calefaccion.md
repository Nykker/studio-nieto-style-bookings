# Programa PLC: instalación de calefacción y agua caliente (resumen de sesión)

> Pega este documento al principio de una sesión nueva para retomar el trabajo.
> PLC de destino: Siemens S7-1200 (TIA Portal). Lenguajes: SCL y KOP (escalera).

---

## 1. Enunciado (tal como lo ha definido el usuario)

**Válvula 1**
- Sale hacia el agua caliente (**Q0.0**) si T1 supera los 60 °C.
- Si no, sale hacia la válvula 2 (**Q0.1**).

**Válvula 2**
- Sale hacia la caldera de butano (**Q0.2**) solo si T2 no supera los 60 °C.
- Si no, sale hacia el acumulador de 100 L (**Q0.3**).

**Entradas**
- Termostato ambiente (I0.0): activo si hace frío.
- T1 y T2: se activan a 60 °C. T3: se activa a 70 °C. T4: se activa a 80 °C.

**Motor AC**
- Funciona si T3 y T4 están activos y ni el motor R ni la caldera de gasoil están activos.
- Ciclo: 10 min en marcha como máximo, 3 min de pausa, y el ciclo vuelve a empezar.

**Motor R**
- Funciona si T3 y T4 están activos, durante 5 min como máximo.
- Pasados los 5 min, se para y no vuelve a arrancar hasta que T3 y T4 se desactiven.
- También funciona si la caldera de gasoil está activa y T3 o T4 se desactivaron hace menos de 1 min. Pasado ese minuto, se para.

**Caldera de gasoil**
- Funciona si hace frío (I0.0) y T3 y T4 están desactivados.
- Si T3 se activa, la caldera puede seguir hasta 1 min. Pasado ese minuto, se para.
- Si T4 se activa, se para inmediatamente.
- Mientras se cumplen las condiciones, hace el mismo ciclo que el motor AC: 10 min en marcha, 3 min de pausa, y vuelta a empezar.

**Temporada (meses fríos: de octubre a abril)**
- Solo afecta a la caldera de gasoil, al motor R y al motor AC.
- Las válvulas 1 y 2 funcionan todo el año.

---

## 2. Asignación de E/S y marcas

Las direcciones de T1 a T4, de los motores y de la caldera de gasoil las propuso el asistente. Cámbialas si en el esquema real son otras.

| Señal | Dirección | Significado |
|---|---|---|
| Termostato ambiente | I0.0 | 1 = hace frío |
| T1 | I0.1 | 1 = supera 60 °C |
| T2 | I0.2 | 1 = supera 60 °C |
| T3 | I0.3 | 1 = supera 70 °C |
| T4 | I0.4 | 1 = supera 80 °C |
| Válvula 1 → agua caliente | Q0.0 | |
| Válvula 1 → válvula 2 | Q0.1 | |
| Válvula 2 → caldera de butano | Q0.2 | |
| Salida del acumulador de 100 L | Q0.3 | |
| Motor AC | Q0.4 | |
| Motor R | Q0.5 | |
| Caldera de gasoil | Q0.6 | |

| Marca | Dirección | Significado |
|---|---|---|
| Temporada | M10.0 | 1 = de octubre a abril |
| T3yT4 | M10.1 | T3 y T4 activos a la vez |
| G_permiso | M10.2 | la caldera de gasoil tiene permiso para funcionar |
| G_pausa | M10.3 | la caldera está en sus 3 min de pausa |
| AC_permiso | M10.4 | el motor AC tiene permiso para funcionar |
| AC_pausa | M10.5 | el motor AC está en sus 3 min de pausa |
| fecha | "Datos".fecha | variable DTL para RD_LOC_T |

Temporizadores IEC: TON_T3 (1 min), TON_G10 (10 min), TON_G3 (3 min), TON_R5 (5 min), TOF_R1 (1 min), TON_AC10 (10 min), TON_AC3 (3 min).

---

## 3. Programa en SCL (versión actual)

```pascal
// ===== 0. TEMPORADA (octubre a abril), no afecta a las válvulas =====
#ret := RD_LOC_T(#fecha);                       // #fecha: DTL
#temporada := (#fecha.MONTH >= 10) OR (#fecha.MONTH <= 4);
#T3yT4 := "T3" AND "T4";

// ===== 1. VÁLVULA 1 (funciona todo el año) =====
"Q0.0" := "T1";                                 // T1 > 60 °C → agua caliente
"Q0.1" := NOT "T1";                             // si no → hacia válvula 2

// ===== 2. VÁLVULA 2 (funciona todo el año) =====
"Q0.2" := "Q0.1" AND NOT "T2";                  // caldera de butano si T2 no supera 60 °C
"Q0.3" := "Q0.1" AND "T2";                      // si no → acumulador de 100 L

// ===== 3. CALDERA DE GASOIL =====
// T3 vale si lleva activo menos de 1 min; si T4 se activa → paro inmediato
#TON_T3(IN := "T3", PT := T#1m);
#G_permiso := #temporada
              AND "I0.0"                        // hace frío
              AND NOT "T4"                      // T4 activo → para enseguida
              AND NOT #TON_T3.Q;                // T3 apagado, o encendido hace menos de 1 min

// Ciclo: 10 min en marcha, 3 min de pausa, y vuelta a empezar
#TON_G10(IN := #G_permiso AND NOT #G_pausa, PT := T#10m);
#TON_G3 (IN := #G_permiso AND #G_pausa,     PT := T#3m);
IF #TON_G10.Q THEN #G_pausa := TRUE;  END_IF;
IF #TON_G3.Q  THEN #G_pausa := FALSE; END_IF;
IF NOT #G_permiso THEN #G_pausa := FALSE; END_IF;

"Q0.6" := #G_permiso AND NOT #G_pausa;

// ===== 4. MOTOR R =====
// a) Con T3 y T4 activos: 5 min como máximo. Después se para
//    y no vuelve a arrancar hasta que T3 y T4 se desactiven.
#TON_R5(IN := #T3yT4, PT := T#5m);
#R_normal := #T3yT4 AND NOT #TON_R5.Q;

// b) Caldera de gasoil activa y T3 o T4 desactivados hace menos de 1 min
#TOF_R1(IN := #T3yT4, PT := T#1m);
#R_post := "Q0.6" AND NOT #T3yT4 AND #TOF_R1.Q;

"Q0.5" := #temporada AND (#R_normal OR #R_post);

// ===== 5. MOTOR AC: 10 min en marcha, 3 min de pausa, y vuelta a empezar =====
#AC_permiso := #temporada AND #T3yT4 AND NOT "Q0.5" AND NOT "Q0.6";

#TON_AC10(IN := #AC_permiso AND NOT #AC_pausa, PT := T#10m);
#TON_AC3 (IN := #AC_permiso AND #AC_pausa,     PT := T#3m);
IF #TON_AC10.Q THEN #AC_pausa := TRUE;  END_IF;
IF #TON_AC3.Q  THEN #AC_pausa := FALSE; END_IF;
IF NOT #AC_permiso THEN #AC_pausa := FALSE; END_IF;

"Q0.4" := #AC_permiso AND NOT #AC_pausa;
```

---

## 4. Programa en KOP (escalera), un segmento por regla

Notación: `--| |--` contacto abierto, `--|/|--` contacto cerrado, `--( )` bobina, `--(S)` set, `--(R)` reset.
Las ramas en paralelo se dibujan con `+`.

```
Seg. 1  Leer la fecha del PLC
        --[ RD_LOC_T  OUT => "Datos".fecha ]--

Seg. 2  Temporada (octubre a abril)
        --+--[ CMP >= Int  "Datos".fecha.MONTH , 10 ]--+--( M10.0 Temporada )
          +--[ CMP <= Int  "Datos".fecha.MONTH , 4  ]--+

Seg. 3  T3 y T4 activos
        --| I0.3 T3 |--| I0.4 T4 |--------------------( M10.1 T3yT4 )

Seg. 4  Válvula 1 → agua caliente
        --| I0.1 T1 |---------------------------------( Q0.0 )

Seg. 5  Válvula 1 → válvula 2
        --|/ I0.1 T1 |--------------------------------( Q0.1 )

Seg. 6  Válvula 2 → caldera de butano
        --| Q0.1 |--|/ I0.2 T2 |----------------------( Q0.2 )

Seg. 7  Válvula 2 → acumulador de 100 L
        --| Q0.1 |--| I0.2 T2 |-----------------------( Q0.3 )

Seg. 8  Tiempo con T3 activo (1 min)
        --| I0.3 T3 |--[ TON "TON_T3"  PT = T#1m ]

Seg. 9  Permiso de la caldera de gasoil
        --| M10.0 |--| I0.0 |--|/ I0.4 T4 |--|/ "TON_T3".Q |--( M10.2 G_permiso )

Seg. 10 Caldera en marcha: 10 min
        --| M10.2 |--|/ M10.3 |--[ TON "TON_G10"  PT = T#10m ]

Seg. 11 Caldera en pausa: 3 min
        --| M10.2 |--| M10.3 |---[ TON "TON_G3"   PT = T#3m ]

Seg. 12 Empieza la pausa de la caldera
        --| "TON_G10".Q |-----------------------------(S M10.3 G_pausa )

Seg. 13 Termina la pausa, o se pierde el permiso
        --+--| "TON_G3".Q |--+------------------------(R M10.3 G_pausa )
          +--|/ M10.2 |------+

Seg. 14 CALDERA DE GASOIL
        --| M10.2 |--|/ M10.3 |-----------------------( Q0.6 )

Seg. 15 Motor R: máximo 5 min con T3 y T4
        --| M10.1 |--[ TON "TON_R5"  PT = T#5m ]

Seg. 16 Motor R: 1 min tras desactivarse T3 o T4
        --| M10.1 |--[ TOF "TOF_R1"  PT = T#1m ]

Seg. 17 MOTOR R
        --| M10.0 |--+--| M10.1 |--|/ "TON_R5".Q |--------------+--( Q0.5 )
                     +--| Q0.6 |--|/ M10.1 |--| "TOF_R1".Q |-----+

Seg. 18 Permiso del motor AC
        --| M10.0 |--| M10.1 |--|/ Q0.5 |--|/ Q0.6 |-----------( M10.4 AC_permiso )

Seg. 19 Motor AC en marcha: 10 min
        --| M10.4 |--|/ M10.5 |--[ TON "TON_AC10"  PT = T#10m ]

Seg. 20 Motor AC en pausa: 3 min
        --| M10.4 |--| M10.5 |---[ TON "TON_AC3"   PT = T#3m ]

Seg. 21 Empieza la pausa del motor AC
        --| "TON_AC10".Q |----------------------------(S M10.5 AC_pausa )

Seg. 22 Termina la pausa, o se pierde el permiso
        --+--| "TON_AC3".Q |--+-----------------------(R M10.5 AC_pausa )
          +--|/ M10.4 |-------+

Seg. 23 MOTOR AC
        --| M10.4 |--|/ M10.5 |-----------------------( Q0.4 )
```

---

## 5. Decisiones tomadas y puntos abiertos

- **Orden del programa:** la caldera de gasoil va antes que los motores. Así el motor R y el motor AC leen el estado de Q0.6 de ese mismo ciclo, y no el del ciclo anterior.
- **Secuencia esperada:** con T3 y T4 activos, primero funciona el motor R (5 min) y después el motor AC (ciclos de 10 + 3 min). Si T3 o T4 caen, arranca la caldera de gasoil (si hace frío y es temporada) y el motor R funciona 1 min más como postcirculación.
- **Punto abierto:** cuando la caldera de gasoil está en sus 3 min de pausa, Q0.6 vale 0. Si el motor AC debe esperar a que la caldera esté totalmente apagada, y no solo en pausa, cambia `NOT "Q0.6"` por `NOT #G_permiso` en el permiso del AC (en KOP: segmento 18, `|/ Q0.6|` por `|/ M10.2|`). Con las condiciones actuales no debería afectar, porque con T4 activo la caldera ya está parada.
- **Pendiente:** el usuario no está seguro de haber recordado todas las condiciones de la caldera de gasoil. Comprobar con el enunciado original.
