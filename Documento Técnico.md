# Manual Técnico de Arquitectura Frontend — SIRE-APP

> **Alcance del documento:** arquitectura, estructura y estándares del frontend.
> **Audiencia:** desarrolladores que se incorporan al proyecto.
> **Fuera de alcance:** lógica de negocio (cálculos, reglas de cada endpoint), login/autenticación y facturación electrónica (DTE).

---

## 1. Stack Tecnológico y Dependencias

El proyecto es una SPA construida con **React 19** y **Vite**. Las dependencias principales (extraídas de `package.json`) y su propósito son:

| Dependencia | Versión | Propósito |
|---|---|---|
| `react` / `react-dom` | ^19 | Librería de UI y renderizado del DOM. |
| `primereact` | ^10 | Kit de componentes de interfaz (tablas, diálogos, formularios, calendarios, etc.). |
| `primeicons` | ^7 | Set de iconos de PrimeReact (`pi pi-...`). |
| `react-router-dom` | ^7 | Enrutamiento por espacios de trabajo (panel admin, caja, meseros, cocina). |
| `axios` | ^1 | Cliente HTTP para consumir la API backend. |
| `sweetalert2` | ^11 | Alertas, errores y confirmaciones modales. |
| `@stomp/stompjs` | ^7 | Cliente WebSocket/STOMP para datos en tiempo real (dashboard, cocina). |
| `jwt-decode` | ^4 | Decodificación de tokens JWT. |
| `react-icons` | ^5 | Iconos del menú lateral (`sidebar.config.js`). |
| `tailwindcss` | ^3 (dev) | Framework de utilidades CSS para el estilado. |
| `vite` | ^8 (dev) | Bundler y servidor de desarrollo. |
| `eslint` | ^10 (dev) | Linting del código. |

> **Regla:** no se introducen librerías nuevas para resolver algo que ya cubre el stack actual. En concreto, PrimeIcons (`pi pi-...`) es el único set de iconos dentro de componentes; `react-icons` solo se usa para el menú lateral.

Los scripts disponibles son:

```json
"scripts": {
  "dev": "vite",
  "build": "vite build",
  "lint": "eslint .",
  "preview": "vite preview"
}
```

---

## 2. Estructura de Directorios

La carpeta `src/` está organizada por responsabilidad:

```
src/
├── api/axiosConfig.js        instancia única de axios (URL base, token, manejo de 401)
├── app/Router.jsx            rutas por espacio de trabajo y registro de pantallas (PAGINAS)
├── auth/                     contexto de sesión, login y permisos (fuera del alcance de este manual)
├── components/<modulo>/      una pantalla por archivo (PascalCase.jsx) + sus modales y hooks
├── config/primeReact.jsx     registro central de componentes de PrimeReact
├── hooks/                    hooks globales (tiempo real, polling)
├── layout/                   Sidebar, Navbar, Footer y layouts por espacio de trabajo
├── services/                 un archivo por recurso (camelCaseService.js)
├── utils/                    funciones y validaciones reutilizables (camelCase.js)
├── mocks/                    simulación en el navegador (solo cuando VITE_USE_MOCK=true)
├── App.jsx                   punto de entrada que monta el router
├── main.jsx                  bootstrap: monta <App/> envuelta en el AuthProvider
└── index.css                 estilos globales + capas de Tailwind/PrimeReact
```

Reglas de ubicación:

- **Componente/pantalla** → `src/components/<modulo>/<Nombre>.jsx`.
- **Service** → `src/services/<recurso>Service.js`.
- **Util/helper** → `src/utils/<funcion>.js`.
- **Contextos y layouts** → `src/auth/`, `src/layout/` (PascalCase).

El arranque de la aplicación es mínimo: `main.jsx` monta `App`, y `App.jsx` solo delega en el router:

```jsx
// src/App.jsx
import AppRouter from "./app/Router";

function App() {
  return <AppRouter />;
}

export default App;
```

---

## 3. Configuraciones Base

### 3.1. Tailwind y estilos

`tailwind.config.js` define **nombres semánticos** en lugar de tonos crudos, siguiendo la guía de estilo visual SIRE. No se usan `blue-600`, `slate-700`, etc., sino sus equivalentes semánticos:

```js
// tailwind.config.js
import colors from "tailwindcss/colors";

export default {
  content: ["./index.html", "./src/**/*.{js,jsx}"],
  theme: {
    extend: {
      colors: {
        primario: colors.blue,       // marca, botones principales, enlaces
        neutro: colors.slate,        // grises (texto, bordes, fondos)
        exito: colors.emerald,       // éxito, ingresos
        peligro: colors.red,         // error, eliminar, anular
        advertencia: colors.amber,   // advertencias, pendientes
      },
    },
  },
  plugins: [],
};
```

Con esto se escribe `bg-primario-600` (no `bg-blue-600`) o `text-neutro-700`. El mapeo completo:

| Nombre | Equivale a | Uso |
|---|---|---|
| `primario` | `blue` | marca, logo, botones principales, enlaces |
| `neutro` | `slate` | grises (texto, bordes, fondos) |
| `exito` | `emerald` | éxito, ingresos, caja abierta |
| `peligro` | `red` | error, eliminar, anular, egresos |
| `advertencia` | `amber` | advertencia, pendientes, por autorizar |

`index.css` orquesta las **capas de estilo** para que las utilidades de Tailwind ganen prioridad sobre los estilos de PrimeReact, evitando conflictos:

```css
@layer tailwind-base, primereact, tailwind-utilities;

@import 'primereact/resources/themes/lara-light-blue/theme.css' layer(primereact);
@import 'primeicons/primeicons.css';

@layer tailwind-base {
  @tailwind base;
}

@layer tailwind-utilities {
  @tailwind components;
  @tailwind utilities;
}
```

En el mismo archivo se centralizan los ajustes responsivos globales: tamaño uniforme del texto en las tablas, tablas en modo *stack* (tarjeta) en móvil, diálogos enmarcados en teléfono y tablas deslizables dentro de diálogos.

### 3.2. PrimeReact — centralización de importaciones

Todos los componentes de PrimeReact se importan **exclusivamente** desde `src/config/primeReact.jsx`, nunca directamente desde `primereact/...`. Este archivo actúa como **registro único** de componentes, configuración global e idioma:

```jsx
// src/config/primeReact.jsx
import { PrimeReactProvider, addLocale } from "primereact/api";
import { Button } from "primereact/button";
import { Dialog } from "primereact/dialog";
import { DataTable } from "primereact/datatable";
// ... resto de componentes

// Configuración global de PrimeReact
const primeReactConfig = {
  ripple: true,
  inputStyle: "filled",
  locale: "es",
};

const AppPrimeReactProvider = ({ children }) => (
  <PrimeReactProvider value={primeReactConfig}>{children}</PrimeReactProvider>
);

export {
  AppPrimeReactProvider,
  Button,
  Dialog,
  DataTable,
  // ... agregar aquí los componentes nuevos que se necesiten
};
```

**Por qué centralizar:** garantiza una única fuente de verdad sobre qué componentes existen, permite cambiar el proveedor/configuración en un solo lugar y evita importaciones dispersas. **Si un componente no está listado, se agrega a este archivo** y se exporta; no se importa directo.

Desde cualquier componente se importa así:

```jsx
import { Button, DataTable, Dialog, Toast } from "../../config/primeReact.jsx";
```

### 3.3. Conexión con el backend (Axios)

La instancia única de axios vive en `src/api/axiosConfig.js`. La **URL base se lee de una variable de entorno** de Vite, definida en `.env.example`:

```ini
# .env.example
VITE_API_URL=http://localhost:8080/api
VITE_USE_MOCK=true
```

El cliente se crea con esa URL base y, opcionalmente, un *adapter* de simulación:

```js
// src/api/axiosConfig.js
import axios from "axios";
import { mockAdapter } from "../mocks/mockAdapter";

const URL_BASE = import.meta.env.VITE_API_URL;

// Con VITE_USE_MOCK=true las peticiones se responden en el navegador (src/mocks).
export const USAR_SIMULACION = import.meta.env.VITE_USE_MOCK === "true";

const api = axios.create({
  baseURL: URL_BASE,
  ...(USAR_SIMULACION ? { adapter: mockAdapter } : {}),
});

export default api;
```

Todas las peticiones pasan por esta instancia, que además registra interceptores para inyectar el token y redirigir en caso de sesión expirada. **Los componentes nunca usan `axios` directamente:** consumen la API a través de las funciones de `src/services/`.

---

## 4. Convenciones de Código

### 4.1. Nombres de archivos

- **Carpetas (módulos) en plural**: `proveedores/`, `insumos/`, `compras/`, `products/`, `services/`, `utils/`.
- **Archivos en singular, camelCase**.

| Tipo | Convención | Ejemplo |
|---|---|---|
| Componente / pantalla | `PascalCase.jsx` | `Proveedores.jsx`, `Insumos.jsx` |
| Service | `camelCaseService.js` | `proveedorService.js`, `insumoService.js` |
| Util / helper | `camelCase.js` | `alertasApi.js`, `constantes.js`, `fechaSV.js` |
| Context / layout | `PascalCase.jsx` | `AuthContext.jsx`, `Sidebar.jsx` |

### 4.2. Estructura del componente funcional

- Se usan **funciones flecha** (`const Nombre = () => { ... }`), no `function`.
- **Primero la lógica, luego el diseño**: estados, funciones de petición, validaciones y handlers van antes del `return`; el JSX va al final.
- **Hooks**: `useState`, `useEffect`, `useRef`.
- El **objeto vacío del formulario** se define como constante: `const emptyX = { id: null, nombre: "" };`.

Ejemplo real del inicio de una pantalla:

```jsx
// src/components/insumos/Insumos.jsx
const emptyInsumo = {
  id: null,
  establecimientoId: null,
  nombre: "",
  unidadMedida: null,
  perecedero: PERECEDERO.NORMAL,
  controlaInventario: true,
  stockMinimo: null,
  marcaId: null,
};

export default function Insumos() {
  const toast = useRef(null);
  const lista = useListaPaginada(buscarInsumos, { establecimientoId: null });
  const [insumo, setInsumo] = useState(emptyInsumo);
  const [errores, setErrores] = useState(emptyErrores);
  // ... handlers y lógica ...
  return ( /* JSX */ );
}
```

### 4.3. Manejo de estilos (clases de Tailwind)

El estilado se hace con **clases de utilidad de Tailwind** directamente en el JSX, usando siempre los colores semánticos definidos en `tailwind.config.js`. Ejemplo de botón principal:

```jsx
<Button
  label="Nuevo Insumo"
  icon="pi pi-plus"
  className="bg-primario-600 border-none px-4 py-2.5 rounded-xl shadow-md font-bold text-sm"
  onClick={abrirNuevo}
/>
```

Convenciones visuales relevantes:

- **Un solo botón principal** azul (`bg-primario-600`) por pantalla; rojo solo para destruir/anular; verde para éxito/ingresos.
- **Tooltips abajo** en botones de acción: `tooltipOptions={{ position: "bottom" }}`.
- **Botones de acción** (columna "Acciones"): `p-button-rounded p-button-text` con iconos `pi pi-pencil` (editar), `pi pi-user-plus` (activar), `pi pi-user-minus` (desactivar), `pi pi-eye` (ver detalle).

### 4.4. Validaciones de formularios

- Las reglas de validación viven en el **backend** (una sola fuente). El backend responde `400` con `{ message, errors: { campo: mensaje } }`.
- El error de cada campo se muestra **debajo del campo**, en rojo, con `<small className="p-error">` (componente `ErrorCampo`), y el input se marca con `p-invalid`.
- Un flag `submitted` (o los errores devueltos) activa la visualización.

```jsx
// Validación de campo (desde src/components/comun/ErrorCampo.jsx)
const ErrorCampo = ({ id, error, className = "" }) =>
  error ? (
    <small id={id} className={`p-error font-medium ${className}`}>
      {error}
    </small>
  ) : null;
```

### 4.5. null-safe

El backend puede devolver campos en `null`. Al editar se normaliza `null → ""` (`rowData.campo || ""`) y las validaciones usan `(valor || "").trim()`.

```jsx
const abrirEditar = (rowData) => {
  setProveedor({
    id: rowData.id ?? null,
    nit: rowData.nit || "",
    nrc: rowData.nrc || "",
    nombre: rowData.nombre || "",
    // ...
  });
};
```

---

## 5. Reutilización de Componentes

La reutilización se apoya en dos mecanismos: **componentes genéricos en `src/components/comun/`** y **modales extraídos por módulo**.

### 5.1. Componentes genéricos (`src/components/comun/`)

| Componente | Propósito |
|---|---|
| `Detalle.jsx` | Piezas reutilizables para el "detalle" (`DetalleDialog`, `DetalleEncabezado`, `DetalleGrid`, `CampoDetalle`). |
| `EstadoTag.jsx` | Etiqueta de estado con texto/color centralizados en `utils/constantes.js`. |
| `ErrorCampo.jsx` | Mensaje de error debajo de un campo. |
| `FiltroSucursal.jsx` / `CampoSucursal.jsx` | Filtro y campo de sucursal (multisucursal). |
| `AvisoErrores.jsx` | Aviso global cuando hay errores en un formulario. |
| `SelectorImagenes.jsx` / `ProductoImagen.jsx` | Manejo de imágenes de producto. |
| `SinDatos.jsx` | Estado vacío. |

`EstadoTag` es el ejemplo más claro de **componente guiado por configuración**: recibe un `tipo` y un `valor`, y el texto/color salen de una tabla de constantes, de modo que todas las pantallas muestran el mismo estado igual:

```jsx
// src/components/comun/EstadoTag.jsx
const EstadoTag = ({ tipo, valor, className = "px-3" }) => {
  const estado = ESTADOS[tipo]?.[String(valor)];
  return <Tag severity={estado?.severity || "secondary"} value={estado?.label || valor || "—"} className={className} />;
};
```

### 5.2. Comunicación mediante props

Los componentes reutilizables **no tienen lógica de negocio ni estados propios de datos**: reciben todo por **props** (estado + callbacks) y devuelven la intención del usuario vía callbacks. El patrón es: la **pantalla** posee el estado y la lógica; el **modal** solo renderiza y notifica.

```jsx
// src/components/insumos/Insumos.jsx — la pantalla pasa estado + callbacks
<InsumoFormModal
  visible={insumoDialog}
  insumo={insumo}
  errores={errores}
  guardando={guardando}
  marcaOpciones={marcaOpciones}
  onHide={() => setInsumoDialog(false)}
  onChange={onInputChange}
  onSave={guardar}
/>
```

```jsx
// src/components/insumos/InsumoFormModal.jsx — el modal es "tonto"
export default function InsumoFormModal({
  visible, insumo, errores, guardando, marcaOpciones, onHide, onChange, onSave,
}) {
  return (
    <Dialog visible={visible} onHide={onHide} ...>
      <InputText
        value={insumo.nombre}
        onChange={(e) => onChange("nombre", e.target.value)}
        className={classNames("h-11 border-neutro-200", { "p-invalid": errores.nombre })}
      />
      <ErrorCampo error={errores.nombre} />
      {/* ... */}
    </Dialog>
  );
}
```

### 5.3. `GaleriaImagenes`

`GaleriaImagenes.jsx` es un modal reutilizable de galería de imágenes (productos), construido con el `Galleria` de PrimeReact. Expone una interfaz mínima por props y **mantiene su estado interno de UI aislado** (índice activo y modal secundario de "todas las imágenes"):

```jsx
// src/components/productos/GaleriaImagenes.jsx
export default function GaleriaImagenes({ visible, imagenes, titulo = "Imágenes", onHide }) {
  const [activeIndex, setActiveIndex] = useState(0);
  const [showAllGrid, setShowAllGrid] = useState(false);

  return (
    <Dialog visible={visible} onHide={onHide} ...>
      <Galleria
        value={imagenes}
        activeIndex={activeIndex}
        onItemChange={(e) => setActiveIndex(e.index)}
        item={(imagen) => <img src={imagen} alt="" ... />}
        thumbnail={(imagen) => { /* miniatura o botón "+N" */ }}
      />
    </Dialog>
  );
}
```

La pantalla que la usa solo controla `visible`/`onHide` y le entrega el arreglo de imágenes:

```jsx
// src/components/productos/Productos.jsx
<GaleriaImagenes
  visible={lista.galeriaVisible}
  imagenes={lista.galeriaImagenes}
  titulo="Imágenes del producto"
  onHide={lista.cerrarGaleria}
/>
```

### 5.4. Modales reutilizables por módulo

El modal de **crear/editar** se extrae siempre a un componente propio `<Modulo>FormModal.jsx`; la pantalla lo referencia y le pasa estado + callbacks. La regla es obligatoria: **no dejar el `<Dialog>` inline en la pantalla**.

- Botón **Cancelar** en rojo (`severity="danger"`), modal **sin la "X"** (`closable={false}`); se cierra con Cancelar o guardando.
- Botón de guardar con estado `guardando` (`loading`/`disabled`) para evitar doble clic:

```jsx
<Button
  label={insumo.id ? "Actualizar" : "Registrar"}
  icon={guardando ? "pi pi-spin pi-spinner" : "pi pi-check"}
  className="bg-primario-600 border-none px-4 py-2 rounded-xl font-bold"
  onClick={onSave}
  disabled={guardando}
/>
```

---

## 6. Patrón de Consumo de API

El consumo de la API sigue una separación clara entre **servicios** y **componentes visuales**:

1. **Services** (`src/services/*Service.js`) — únicas funciones que llaman a `api` (la instancia de axios). Un archivo por recurso.

```js
// src/services/insumoService.js
import api from "../api/axiosConfig";

export const listarInsumos = async () => (await api.get("/insumos")).data;
export const obtenerInsumo = async (id) => (await api.get(`/insumos/${id}`)).data;
export const guardarInsumo = async (insumo) =>
  insumo.id
    ? (await api.put(`/insumos/${insumo.id}`, insumo)).data
    : (await api.post("/insumos", insumo)).data;
export const desactivarInsumo = async (id) => (await api.post(`/insumos/${id}/desactivar`)).data;

// Lista paginada: { contenido, total, pagina, tamano }
export const buscarInsumos = async (params) => (await api.get("/insumos/buscar", { params })).data;
```

2. **Componentes** importan esas funciones (nunca `axios` directamente) y las invocan en sus handlers, normalmente con `try/catch`.

### 6.1. CRUD genérico para catálogos simples

Los catálogos que solo tienen `nombre` + `activo` (marcas, categorías) usan una **factory** genérica que genera el CRUD completo a partir del endpoint:

```js
// src/services/catalogoService.js
export const catalogoService = (endpoint) => ({
  listar: async () => (await api.get(`/${endpoint}`)).data,
  obtener: async (id) => (await api.get(`/${endpoint}/${id}`)).data,
  guardar: async (item) =>
    item.id
      ? (await api.put(`/${endpoint}/${item.id}`, item)).data
      : (await api.post(`/${endpoint}`, item)).data,
  desactivar: async (id) => (await api.post(`/${endpoint}/${id}/desactivar`)).data,
  activar: async (id) => (await api.post(`/${endpoint}/${id}/activar`)).data,
});

// Uso: catalogoService("marcas").listar()
```

### 6.2. Listas paginadas en el backend

Las tablas listan de forma **lazy** (el backend devuelve solo la página pedida). El hook `useListaPaginada` encapsula paginación, orden, búsqueda con *debounce* y filtros:

```js
// src/components/insumos/Insumos.jsx
const lista = useListaPaginada(buscarInsumos, { establecimientoId: null });

// src/components/insumos/Insumos.jsx — DataTable en modo lazy
<DataTable
  lazy
  value={lista.filas}
  totalRecords={lista.total}
  loading={lista.cargando}
  first={lista.primero}
  rows={lista.tamano}
  onPage={lista.onPage}
  sortField={lista.sortField}
  sortOrder={lista.sortOrder}
  onSort={lista.onSort}
  ...
/>
```

La respuesta esperada del backend es `{ contenido, total, pagina, tamano }`.

### 6.3. Estados de carga

- **Carga de datos** → `Skeleton` de PrimeReact (o la prop `loading` de la tabla).
- **Procesamiento de operación** (guardar/eliminar) → botón deshabilitado + spinner (`guardando`), nunca Skeleton.

---

## 7. Reutilización de los Mensajes del Backend

Los mensajes que devuelve el backend se muestran **siempre**, sin alterar su texto, siguiendo el formato HTTP del backend:

- Éxito: `{ "message": "...", "<recurso>": {...} }`.
- Error de negocio: `{ "message": "..." }`.
- Error de validación de campos: `{ "message": "...", "errors": { "campo": "mensaje" } }`.

### 7.1. Reglas de visualización

| Situación | Mecanismo | Util |
|---|---|---|
| Éxito de operación | **Toast** de PrimeReact (`success`) con `respuesta.message` | `mostrarExitoApi(toast, res.message)` |
| Error de operación/servidor | **SweetAlert2** (`error`) con `error.response?.data?.message` | `alertaError` / `Swal.fire` |
| Error de validación de campos | **Debajo de cada campo**, en rojo (`errors.<campo>`) | `erroresDeApi` + `repartirErrores` |

### 7.2. Utilidades centralizadas

```js
// src/utils/alertasApi.js — Toast de PrimeReact
export const mostrarExitoApi = (toastRef, msj, duracion = 4000) => {
  toastRef?.current?.show({ severity: "success", summary: "Éxito", detail: msj, life: duracion });
};
```

```js
// src/utils/formato.js — extrae el mensaje del backend con fallback legible
export const mensajeError = (e, porDefecto = "Ocurrió un error inesperado.") => {
  const data = e?.response?.data;
  if (data && typeof data === "object") return data.message || porDefecto;
  if (typeof data === "string" && data) return data;
  return porDefecto;
};
```

### 7.3. Distribución de errores por campo

El backend valida las reglas y responde `400` con `errors: { campo: mensaje }`. El frontend **reparte** esos errores para mostrarlos debajo del campo correspondiente:

```js
// src/components/insumos/Insumos.jsx
const guardar = async () => {
  setGuardando(true);
  try {
    const res = await guardarInsumo({ ... });
    setInsumoDialog(false);
    await cargar();
    mostrarExitoApi(toast, res.message || "Insumo guardado correctamente.");
  } catch (e) {
    const erroresApi = erroresDeApi(e);
    if (erroresApi) {
      setErrores(repartirErrores(erroresApi, emptyErrores).campos);
    } else {
      Swal.fire({ icon: "error", title: "No se pudo guardar", text: mensajeError(e) });
    }
  } finally {
    setGuardando(false);
  }
};
```

```js
// src/utils/erroresCampos.js — detecta si el backend envió errores por campo
export const erroresDeApi = (error) => {
  const errores = error?.response?.data?.errors;
  return errores && Object.keys(errores).length ? errores : null;
};
```

`repartirErrores` soporta campos planos (`nombre`) y campos de listas anidadas (`detalles[0].lotes`), para mostrarlos en la fila/sublista correcta.

### 7.4. Tabla: módulos que implementan la regla de mensajes del backend

| Módulo | Éxito (Toast) | Error de operación (SweetAlert2) | Errores por campo (`erroresDeApi` + `repartirErrores`) |
|---|---|---|---|
| **Compras** (`compras/`) | Sí | Sí | Sí (encabezado + detalles/lotes) |
| **Productos** (`productos/`) | Sí | Sí | Sí (producto, servicio, receta) |
| **Insumos** (`insumos/`) | Sí | Sí | Sí |
| **Proveedores** (`proveedores/`) | Sí | Sí | Sí |
| **Marcas** (`marcas/`) | Sí | Sí | Sí (vía `catalogoService`) |
| **Categorías** (`categorias/`) | Sí | Sí | Sí (vía `catalogoService`) |
| **Ajustes / Movimientos** | Sí | Sí | Sí |

### 7.5. Tabla: componentes "mantenibles" (patrón pantalla + hook + modales)

Los módulos de mayor tamaño siguen el patrón **"pantalla delgada"**: la lógica vive en hooks (`use<Modulo>`, `use<Modulo>Formulario`) y los modales se extraen como componentes tontos. La pantalla solo "arma las piezas".

| Módulo | Pantalla | Hooks de lógica | Modales / piezas |
|---|---|---|---|
| **Compras** | `Compras.jsx` | `useCompras`, `useCompraFormulario`, `useNotaCompra`, `useDetallesCompra`, `useLotesCompra`, `useImportarDte` | `ComprasTabla`, `CompraFormModal` (wizard 3 pasos), `CompraDetalleDialog`, `NotaCompraFormModal`, `CompraPasoDocumento/Insumos/Confirmacion`, `CompraImportarDteDialog` |
| **Productos** | `Productos.jsx` | `useProductos`, `useProductoFormulario`, `useRecetaProducto`, `useModificadoresProducto` | `ProductosTabla`, `ProductoFormModal`, `ServicioFormModal`, `RecetaFormModal`, `ProductoModificadoresModal`, `ModificadorFormModal`, `ProductoDetalleDialog`, `GaleriaImagenes` |
| **Insumos** | `Insumos.jsx` | `useListaPaginada` (genérico) | `InsumoFormModal`, `InsumoDetalleDialog` |
| **Proveedores** | `Proveedores.jsx` | `useListaPaginada` (genérico) | `ProveedorFormModal`, `ProveedorDetalleDialog` |
| **Catálogos (marcas/categorías)** | `Catalogo.jsx` | — (CRUD genérico) | `CatalogoFormModal` |

El caso de referencia es **Compras**, el más completo: la pantalla apenas referencia tablas y modales, y toda la lógica (lista, asistente de compra, notas, importación DTE) vive en hooks:

```jsx
// src/components/compras/Compras.jsx
const Compras = () => {
  const { user } = useAuth();
  const toast = useRef(null);

  const lista = useCompras(toast);
  const formulario = useCompraFormulario({ toast, user, alGuardar: lista.recargar });
  const notaCompra = useNotaCompra({ toast, alGuardar: lista.recargar });

  return (
    <div className="p-3 md:p-6 w-full">
      <Toast ref={toast} />
      <ComprasTabla lista={lista.pagina} onNueva={formulario.abrirNuevo} ... />
      <CompraFormModal {...formulario.modalProps} />
      <CompraDetalleDialog ... />
      <NotaCompraFormModal {...notaCompra.modalProps} />
    </div>
  );
};
```

### 7.6. Regla de oro del manejo de mensajes

1. **Error de operación/servidor** → `error.response?.data?.message` (con fallback legible) mostrado con **SweetAlert2** (`error`).
2. **Error de validación de campos** → cada `errors.<campo>` debajo del campo. **No** usar Toast ni SweetAlert2 para errores de campo.
3. **Éxito** → `respuesta.message` con **Toast** (`success`).
4. **Nunca** mostrar trazas técnicas, SQL ni detalles internos; solo el `message` del backend.
