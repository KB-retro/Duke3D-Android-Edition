# Duke Legacy: Duke Nukem para Android

![Duke Legacy - Duke Nukem para Android](docs/portada.jpg)

**El legado de Duke en un solo APK.** Duke Nukem 3D en dos versiones (**HD** y **Classic**), sus
tres expansiones, *Penthouse Paradise*, los Duke Nukem de MS-DOS y los dos de PlayStation, todo
desde un mismo lanzador con los gráficos y la música del juego.

- APK: `Duke-Legacy-X.Y.Z.apk`. La primera fue la 1.0.0 y cada compilación sube un número
  (1.0.1 … 1.0.9 → 1.1.0 … 1.9.9 → 2.0.0). La versión sale arriba a la derecha en **Opciones**.
- Castellano e inglés (lanzador y juegos), con mando o con controles táctiles.
- **No incluye ningún archivo de los juegos**: tienes que copiarlos desde tus copias originales.

Desarrollo: **@cerebrosolido**

---

## Qué juegos lleva

El lanzador tiene tres secciones. Se cambia de una a otra con **Y** en el mando o tocando las
flechas de los lados.

| Sección | Juegos | Motor |
|---|---|---|
| **Duke Nukem 3D** | Duke Nukem 3D (Atomic), *Duke It Out in D.C.*, *Nuclear Winter*, *Caribbean: Life's a Beach* y *Penthouse Paradise*. En dos versiones: **HD** y **Classic** | Raze (HD) / EDuke32 (Classic) |
| **Classic** | *Duke Nukem* (1991, sus tres episodios) y *Duke Nukem II* (1993), de MS-DOS | DOSBox Pure |
| **Legacy** | *Duke Nukem: Time to Kill* (1998) y *Duke Nukem: Land of the Babes* (2000), de PlayStation | SwanStation |

### Duke Nukem 3D: HD o CLASSIC

Arriba, en la sección Duke Nukem 3D, el selector **HD / CLASSIC** (se cambia con **Start** o
tocándolo). En modo Classic sale «CLASSIC» en amarillo sobre las portadas. Cada versión tiene sus
propios ajustes, mods y logros.

| | **HD** | **Classic** |
|---|---|---|
| Motor | [Raze](https://github.com/ZDoom/Raze), OpenGL ES | [EDuke32](https://www.eduke32.com), dibujo por software |
| Aspecto | Pack de texturas HD, modelos 3D, luces dinámicas y sombras | El original de 1996, con filtros de imagen (CRT, nitidez...) |
| Mods | Gráficos y sonido (pack HD, XXX...) | Campañas completas y mods de gráficos y sonido propios |
| Penthouse Paradise | Sí | Sí (en castellano) |

**HD (Raze)**
- **Pack de texturas HD** y **modelos 3D** de enemigos y objetos, con animaciones suavizadas
  (fundido entre posturas, giro, ladeo y respiración). Los modelos vienen apagados de serie
  (**Gráficos → Modelos 3D**).
- Animaciones de los enemigos más vivas también sin modelos: pasos, respiración y encogerse al
  recibir un disparo.
- **Luces dinámicas**: el fogonazo del arma, explosiones, cohetes, fuego, láseres y los rayos del
  congelador y del reductor; las lámparas del mapa también iluminan. Sin el destello que aclaraba
  todo el nivel de golpe en el original.
- **Sombras** de enemigos, objetos y cadáveres.
- **Emulación de paleta** (colores de 8 bits del original). No se puede activar con el pack de
  texturas HD puesto: sale como «No (HD)».
- Rendimiento ajustado para gráficas Mali (RG477M y similares) en el mismo APK.

**Classic (EDuke32)**
- El motor original por software, con filtros: escalado, FXAA, nitidez, resplandor, color y
  efecto CRT / LCD.
- **Campañas** completas de EDuke32 (Total Meltdown, Duke 64, Duke Nukem Forever, Alien
  Armageddon...), algunas con portada propia. Mientras hay una activada se ocultan las expansiones.
- Mods de gráficos y sonido propios (audio HD, vóxeles...). El pack HD y el XXX no salen en la
  Classic, porque el dibujo por software no los usa.

### Classic: Duke Nukem y Duke Nukem II (MS-DOS)

Con DOSBox Pure: filtros de imagen (escalado, nitidez, resplandor, color y CRT), controles
táctiles y contador de FPS.

### Legacy: Time to Kill y Land of the Babes (PlayStation)

Con SwanStation: la pantalla va a la frecuencia del juego (50 Hz los discos PAL, 60 Hz los NTSC),
resolución interna de 1x a 6x, PGXP (sin temblor de polígonos), formato 4:3 o panorámico, filtros
de imagen y contador de FPS. La BIOS es opcional: sin ella arranca con OpenBIOS.

---

## Dónde va cada cosa

Todo va dentro de una carpeta **`Duke3D`** en la raíz de la memoria del móvil o consola. Con
**Opciones → Carpeta** puedes elegir otra (también en la tarjeta SD).

```
Duke3D/
├── gameroot/                          ← Duke Nukem 3D: Megaton Edition (Steam)
│   ├── DUKE3D.GRP
│   ├── addons/
│   │   ├── dc/                        ← Duke It Out in D.C.
│   │   ├── nw/                        ← Nuclear Winter
│   │   └── vacation/                  ← Caribbean: Life's a Beach
│   └── mods/
│       ├── Graficos y sonido/         ← mods de la HD (pack HD, XXX...)
│       ├── Campanas Classic/          ← campañas de la Classic
│       └── Graficos y sonido Classic/ ← mods de gráficos y sonido de la Classic
├── extras/
│   ├── penthouse/                     ← Penthouse Paradise (su zip descomprimido tal cual)
│   ├── duke1/                         ← Duke Nukem (DN1.EXE, DN2.EXE, DN3.EXE)
│   ├── duke2/                         ← Duke Nukem II (NUKEM2.EXE)
│   ├── timetokill/                    ← Time to Kill (.cue, .chd, .pbp, .iso o .m3u)
│   ├── landofthebabes/                ← Land of the Babes (igual)
│   └── bios/                          ← BIOS de PlayStation (opcional)
└── registro.txt                       ← registro de errores (si hace falta)
```

- **Duke Nukem 3D**: en Steam, clic derecho en *Duke Nukem 3D: Megaton Edition* → *Administrar* →
  *Ver archivos locales* y copia la carpeta **`gameroot`** entera. También vale copiar solo su
  contenido directamente en `Duke3D`. Las expansiones salen solas si están en `addons`.
- **Mods**: en carpeta o en `.zip`, `.pk3` o `.grp`. Las carpetas de `mods` se crean solas la
  primera vez. Los mods de la HD y los de la Classic van separados y no se mezclan.
  - El pack HD y el XXX se activan solos la primera vez que aparecen (si llevan «hrp», «hd» o
    «xxx» en el nombre).
  - Las campañas van de una en una: al activar una se apagan los demás mods.
- **Partidas guardadas y configuración**: se quedan en la carpeta del juego.
- **Registro**: si un juego se cierra, al volver el lanzador enseña las últimas líneas y lo guarda
  entero en `Duke3D/registro.txt` (también con **Opciones → Generar registro**).

---

## El lanzador

- **Opciones** (en cada sección, con las suyas): gráficos, imagen, sonido, controles, idioma,
  carpeta, mods y **Restablecer ajustes** de esa sección. En el modo Classic, los mods van donde la
  HD tiene Extras.
- **Extras**: guía de uso, reproductor de la música del juego y logros.
- **Menú rápido** en plena partida (botón Atrás):
  - **Trucos**: modo dios, atravesar paredes, armas, munición, llaves, vida, armadura...
  - **Gráficos**: resolución, perfil (Rendimiento / Equilibrado / Calidad), filtrado,
    anisotrópico, modelos 3D, vóxeles, sombras, luces dinámicas y límite de FPS.
  - **Imagen**: campo de visión, tamaño de pantalla y HUD, retícula, emulación de paleta y
    contador de FPS.
  - **Controles**: táctiles, sensibilidad, giroscopio, vibración y configurar mando.
  - **Mods**: activarlos y desactivarlos, y reiniciar con los mods.
  - Volver al lanzador y salir.
- En los ajustes, izquierda y derecha bajan y suben cada valor.

### Ajustes de serie

- **HD**: anisotrópico 8x, modelos 3D apagados, HUD completo, música al 70 %.
- **Classic**: 120 FPS, efecto CRT y nitidez media.

## Controles

- **Mando**: R2 disparar, L2 patada, A saltar, B agacharse, X usar, Y usar objeto, L1/R1 arma
  anterior y siguiente, L3 correr, R3 centrar la vista, cruceta para el inventario, Select el mapa
  y Start el menú del juego. Cada botón se cambia en **Configurar mando**, con la sensibilidad de
  cada stick.
- **Táctiles**: joystick para moverse, arrastrar para mirar y botones de acción. En automático se
  ocultan al usar el mando y vuelven al tocar la pantalla.
- **Giroscopio** para apuntar moviendo el móvil (HD).
- **Vibración** al recibir daño, al disparar y con los terremotos (también en el mando).

---

## Compilar

Con GitHub Actions: **Actions → Raze → Run workflow**. El APK sale como artefacto del run
(`Duke-Legacy-X.Y.Z`).

- Raze, DOSBox Pure y SwanStation se descargan y se parchean al compilar. Los cambios a Raze
  están en `raze/parchear.py`.
- EDuke32 (la Classic) se compila desde `eduke32/` como `libeduke32.so`, dentro del mismo APK.

Para que cada APK se instale encima del anterior, añade estos secretos al repositorio. Si no, cada
compilación se firma con una clave de depuración distinta.

- `SIGNING_KEYSTORE_BASE64`: el `.p12` en base64.
- `SIGNING_STORE_PASSWORD`: su contraseña.
- Opcionales: `SIGNING_KEY_ALIAS` (si no, se usa el primer alias) y `SIGNING_KEY_PASSWORD` (si no,
  la misma que la del almacén).

### Estructura del repositorio

- `android/`: el proyecto Android.
  - `src/raze/java`: el lanzador.
  - `src/raze/java/.../classic`: la parte de la Classic.
  - `src/main/cpp`: los puentes con Raze, EDuke32, DOSBox Pure y SwanStation, los filtros de
    imagen y la compilación con CMake.
- `raze/`: parches a Raze (`parchear.py`), su puente con la app (`android/android_raze.cpp`) y
  ZMusic.
- `eduke32/`: EDuke32 con los cambios para Android (ver `eduke32/PARCHES.md`).

## Licencias y aviso legal

- EDuke32: GPL v2 (`eduke32/gpl-2.0.txt`) y licencia del motor BUILD (`eduke32/buildlic.txt`).
  La licencia BUILD no permite uso comercial: este proyecto es gratuito.
- Raze: GPL v3 (con partes bajo la licencia BUILD).
- DOSBox Pure: GPL v2. SwanStation: GPL v3. SDL2: licencia zlib.
- Duke Nukem y el resto de juegos son de sus respectivos dueños. Este proyecto no está afiliado a
  ellos ni distribuye ningún archivo de los juegos ni de los mods.
