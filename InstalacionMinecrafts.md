# Guía de Instalación: Minecraft Java 1.21.4 (Fabric) + Mods en Windows

Esta guía explica paso a paso cómo instalar y configurar exactamente la misma versión, cargador y paquete de mods del servidor usando **Freesm Launcher** en Windows (compatible con cuentas **Offline** / sin Minecraft comprado).

---

## 1. Requisitos previos en Windows (Java 21)

Minecraft **1.21.4** exige como mínimo **Java 21** (o superior, como Java 25).

* **Si ya tienes Java 21 o superior instalado:** Puedes saltarte este paso e ir directo al **Paso 2**.
* **Si no tienes Java o tienes una versión antigua (Java 8 o 17):**
  1. Descarga e instala **Eclipse Temurin JDK 21 (x64 MSI)** para Windows desde el portal oficial de [Adoptium](https://adoptium.net).
  2. Durante la instalación, deja marcadas las opciones predeterminadas (incluyendo configurar la variable `JAVA_HOME`).

---

## 2. Descargar e instalar Freesm Launcher

**Freesm Launcher** es un lanzador ligero basado en Prism Launcher que permite crear cuentas Offline y descargar mods directamente desde Modrinth y CurseForge.

1. Ve a la sección de lanzamientos de [FreesmTeam / FreesmLauncher en GitHub](https://github.com).
2. En la versión más reciente (**Latest**), despliega la sección **Assets** y descarga el archivo para Windows:
   * `FreesmLauncher-Windows-MSVC-Setup-*.exe` *(instalador recomendado)* o `FreesmLauncher-Windows-*.zip` *(versión portable)*.
3. Ejecuta el instalador y sigue los pasos en pantalla hasta finalizar.

---

## 3. Configuración inicial (Cuenta Offline y Memoria RAM)

Al abrir **Freesm Launcher** por primera vez, completa el asistente inicial (idioma y selección de Java 21) y ajusta lo siguiente:

### Crear tu perfil de jugador (Offline)
1. En la barra superior, haz clic en **Ajustes** (`Settings`) y entra a la pestaña **Cuentas** (`Accounts`) en el menú izquierdo.
2. Haz clic en el botón **Añadir Offline** (`Add Offline`).
3. Escribe el nombre de usuario que usarás en el servidor y haz clic en **OK**.

### Asignar la Memoria RAM recomendada
1. En esa misma ventana de **Ajustes**, entra a la pestaña **Java**.
2. En la sección **Memoria** (`Memory`), configura los valores según la RAM de tu PC:
   * **Si tienes 8 GB de RAM:**
     * **Memoria mínima:** `1024 MiB`
     * **Memoria máxima:** `3584 MiB` *(o `4096 MiB` si cierras el navegador mientras juegas)*
   * **Si tienes 16 GB de RAM o más:**
     * **Memoria mínima:** `1024 MiB`
     * **Memoria máxima:** `4096 MiB`
3. Haz clic en **Cerrar** (`Close`) para guardar.

---

## 4. Crear la instancia de Minecraft 1.21.4 con Fabric

1. En la pantalla principal de Freesm Launcher, haz clic en **Añadir instancia** (`Add Instance`) arriba a la izquierda.
2. En la columna izquierda, asegúrate de estar en **Personalizada** (`Custom`) y selecciona la versión **`1.21.4`**.
3. En la esquina inferior derecha, en el apartado **Cargador de mods** (`Mod Loader`), selecciona **Fabric**.
4. Deja marcada la versión recomendada con estrella y haz clic en **OK**.

---

## 5. Instalar los Mods obligatorios y recomendados

Para entrar al servidor sin errores de compatibilidad y tener buen rendimiento, instala los siguientes mods en tu instancia:

1. Haz clic derecho sobre tu instancia **`1.21.4`** y selecciona **Editar** (`Edit`).
2. Entra a la pestaña **Mods** en el menú lateral izquierdo y haz clic en **Descargar mods** (`Download mods`) abajo a la derecha.
3. Verifica que arriba a la izquierda esté seleccionado **Modrinth**, busca cada mod de la lista para **1.21.4** y haz clic en **Seleccionar mod para descargar**:

### Mods obligatorios (Contenido del servidor)
* **Fabric API** *(base necesaria para todos los mods)*
* **Traveler's Backpack** *(mochilas equipables y campamento)*
* **Universal Graves** *(tumbas al morir para recuperar tus ítems)*
* **Tree Harvester** *(tala árboles completos de un golpe agachándote y replanta el brote)*
* **Spellbound Weapons** *(añade más de 20 armas épicas y especiales)*
* **Dungeons and Taverns** *(añade mazmorras, estructuras y mini-jefes por el mundo)*
* **Roughly Enough Items (REI)** *(buscador de recetas en el inventario)*
* **Jade** *(muestra información del bloque o entidad que estás mirando)*

> **Nota:** Al confirmar la descarga, Freesm Launcher añadirá automáticamente las librerías requeridas (`Collective`, `Architectury`, `Cardinal Components API`, `Cloth Config` y `Polymer`).

### Mods recomendados (Rendimiento, mapa y mejoras visuales en tu PC)
* **Sodium** *(mejora drásticamente los FPS)*
* **Lithium** *(optimiza físicas y rendimiento general)*
* **FerriteCore** *(reduce el consumo de memoria RAM)*
* **Entity Culling** *(evita renderizar entidades ocultas detrás de paredes)*
* **ImmediatelyFast** *(acelera el renderizado de menús, textos y entidades)*
* **Xaero's Minimap** *(minimapa en pantalla y marcadores de ubicación)*
* **Paper Doll** *(muestra tu personaje animado en la esquina al correr o nadar)*
* **Mod Menu** *(permite configurar las opciones de cada mod dentro del juego)*
* **AppleSkin** *(muestra la saturación de los alimentos)*
* **LambDynamicLights** *(las antorchas alumbran al llevarlas en la mano)*

4. Una vez seleccionados todos, haz clic en **Revisar y confirmar** (`Review and confirm`) y luego en **OK**.

---

## 6. (Opcional) Paquete de texturas Stay True

Si quieres el mismo aspecto visual mejorado sin perder FPS:

1. Dentro de **Editar instancia**, ve a la pestaña **Paquetes de recursos** (`Resource packs`) y haz clic en **Descargar packs**.
2. Cambia la fuente en el menú izquierdo de **Modrinth** a **CurseForge**.
3. Busca **`Stay True`**, selecciónalo y descárgalo.
4. Dentro del juego, actívalo en **Opciones > Paquetes de recursos**.

---

## 7. Cómo conectarse al servidor

1. En Freesm Launcher, haz doble clic sobre tu instancia **`1.21.4`** para iniciar el juego.
2. En el menú principal de Minecraft, entra a **Multijugador** (`Multiplayer`).
3. Haz clic en **Añadir servidor** (`Add Server`) o **Conexión directa** (`Direct Connection`).
4. En **Dirección del servidor**, pega exactamente el dominio público:
   ```text
   cheerleader-polymerase.tun.ply.gg
   ```
5. Haz clic en **Entrar al servidor**.

---

## Solución rápida a problemas comunes

* **El juego no abre o da error de Java:** Verifica en **Ajustes > Java > Detección automática** que esté seleccionada la ruta de **Java 21**.
* **Error al entrar al servidor (`Incompatible mod set`):** Revisa que tu instancia sea exactamente **Minecraft 1.21.4 con Fabric** y que tengas instalados todos los mods de la lista **Mods obligatorios** en su versión de `1.21.4`.
* **El muñequito de Paper Doll tapa el minimapa:** Entra a **Esc > Mods > Paper Doll** (ícono de configuración) y baja su escala (`Scale`) o aumenta su posición vertical (`Y`) para ubicarlo debajo del mapa.
* **Bajos FPS:** Entra en **Opciones > Gráficos**, ajusta la **Distancia de renderizado** entre `8` y `12 chunks` y activa **VSync**.
