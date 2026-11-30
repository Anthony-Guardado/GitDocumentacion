# Registros de datos
### Proveedores 
- 2 registros.
```java title:"Proveedores"

## Primer Registro
{
  "nombre": "Distribuidora Salvadoreña Tu Surtedora",
  "nit": "06140101001010",
  "dui": "01234567-8",
  "nrc": "123456-7",
  "telefono": "2222-1666",
  "correo": "©",
  "direccion": "Ba. Calle Pte. y Pasaje Fajardo Local No. 3-4, contiguo a Ex Cine Paris, San Salvador."
}

## Segundo Registro
{
  "nombre": "PriceSmart El Salvador, S.A. de C.V.",
  "nit": "06141603991030",
  "dui": "98765432-1",
  "nrc": "111508-1",
  "telefono": "2246-7400",
  "correo": "Servicioalsocioelsalvador@pricesmart.com",
  "direccion": null
}
```
### Marcas
- 3 registros.

```java title:"Marcas"
## Primer Registro
{
  "nombre": "Carnes San Martín"
}
## Segundo Registro
{
  "nombre": "Arroz San Pedro"
}
## Tercer Registro
{
  "nombre": "Maseca"
}
```
### Insumos
- 2 que no afectan inventario.
- 5 perecederos.
- 3 no perecedero.

```java title:"Insumo"
## 1. Carne de Res (Perecedero)
{
  "nombre": "Carne de Res",
  "unidadMedida": "KG",
  "perecedero": "PERECEDERO",
  "marcaId": 1,
  "controlaInventario": true,
  "stockMinimo": 5
}
## 2. Hueso de Res (Perecedero)
{
  "nombre": "Hueso de Res",
  "unidadMedida": "KG",
  "perecedero": "PERECEDERO",
  "marcaId": 1,
  "controlaInventario": true,
  "stockMinimo": 3
}
## 3. Carne Molida (Perecedero)
{
  "nombre": "Carne Molida",
  "unidadMedida": "KG",
  "perecedero": "PERECEDERO",
  "marcaId": 1,
  "controlaInventario": true,
  "stockMinimo": 4
}
## 4. Queso Cheddar (Perecedero)
{
  "nombre": "Queso Cheddar",
  "unidadMedida": "KG",
  "perecedero": "PERECEDERO",
  "marcaId": null,
  "controlaInventario": true,
  "stockMinimo": 2
}
## 5. Tortillas de Maíz (Perecedero)
{
  "nombre": "Tortillas de Maíz",
  "unidadMedida": "UNIDAD",
  "perecedero": "PERECEDERO",
  "marcaId": 3,
  "controlaInventario": true,
  "stockMinimo": 50
}
## 6. Tomate (No Perecedero)
{
  "nombre": "Tomate",
  "unidadMedida": "KG",
  "perecedero": "NO_PERECEDERO",
  "marcaId": null,
  "controlaInventario": true,
  "stockMinimo": 5
}
## 7. Cebolla (No Perecedero)
{
  "nombre": "Cebolla",
  "unidadMedida": "KG",
  "perecedero": "NO_PERECEDERO",
  "marcaId": null,
  "controlaInventario": true,
  "stockMinimo": 5
}
## 8. Totopos de Maíz (No Perecedero)
{
  "nombre": "Totopos de Maíz",
  "unidadMedida": "KG",
  "perecedero": "NO_PERECEDERO",
  "marcaId": null,
  "controlaInventario": true,
  "stockMinimo": 2
}
## 9. Salsa Roja (No afecta inventario)
{
  "nombre": "Salsa Roja",
  "unidadMedida": "LITRO",
  "perecedero": "NO_PERECEDERO",
  "marcaId": null,
  "controlaInventario": false,
  "stockMinimo": 0
}
## 10. Salsa Verde (No afecta inventario)
{
  "nombre": "Salsa Verde",
  "unidadMedida": "LITRO",
  "perecedero": "NO_PERECEDERO",
  "marcaId": null,
  "controlaInventario": false,
  "stockMinimo": 0
}
```

#### Insumos productos
```java title:"Venta directa"
## 1. Jugo de Naranja Natural (Bebida Perecedera)
{
  "nombre": "Jugo de Naranja 1L",
  "unidadMedida": "LITRO",
  "perecedero": "PERECEDERO",
  "marcaId": null,
  "controlaInventario": true,
  "stockMinimo": 5
}
## 2. Coca-Cola (Bebida No Perecedera)
{
  "nombre": "Coca-Cola 2L",
  "unidadMedida": "LITRO",
  "perecedero": "NO_PERECEDERO",
  "marcaId": null,
  "controlaInventario": true,
  "stockMinimo": 10
}
## 3. Postre de Reventa (Perecedero)
{
  "nombre": "Flan de Caramelo",
  "unidadMedida": "UNIDAD",
  "perecedero": "PERECEDERO",
  "marcaId": null,
  "controlaInventario": true,
  "stockMinimo": 6
}
```
### Categorías 
- 3 registros.
```java title:"Categoria"
## Primer Registro
{
  "nombre": "Entradas"
}
## Segundo Registro
{
  "nombre": "Platos Fuertes"
}
## Tercer Registro
{
  "nombre": "Bebidas"
}
```
### Compras
- 2 registros (factura normal, electrónica y compra con insumos exentos).
```java title:"Compras"
## 1. Compra DTE (Importar JSON) - Todos los 13 insumos
// Pega este JSON completo en el botón azul de "Importar DTE"
{
  "identificacion": {
    "version": 2,
    "ambiente": "00",
    "tipoDte": "03",
    "numeroControl": "DTE-03-M001P001-000000000000100",
    "codigoGeneracion": "11111111-2222-3333-4444-555555555555",
    "fecEmi": "2026-11-26"
  },
  "emisor": {
    "nit": "06140101001010",
    "nrc": "12345678",
    "nombre": "DISTRIBUIDORA DE ALIMENTOS S.A. DE C.V.",
    "codActividad": "46301",
    "descActividad": "Venta al por mayor",
    "direccion": { "complemento": "San Salvador" }
  },
  "receptor": {
    "tipoDocumento": "36",
    "numDocumento": "06143814091273",
    "nrc": "98765432",
    "nombre": "MI RESTAURANTE S.A. DE C.V."
  },
  "cuerpoDocumento": [
    { "numItem": 1, "cantidad": 10.00, "uniMedida": 59, "descripcion": "Carne de Res", "precioUni": 8.50 },
    { "numItem": 2, "cantidad": 5.00, "uniMedida": 59, "descripcion": "Hueso de Res", "precioUni": 3.00 },
    { "numItem": 3, "cantidad": 10.00, "uniMedida": 59, "descripcion": "Carne Molida", "precioUni": 7.50 },
    { "numItem": 4, "cantidad": 3.00, "uniMedida": 59, "descripcion": "Queso Cheddar", "precioUni": 6.00 },
    { "numItem": 5, "cantidad": 100.00, "uniMedida": 59, "descripcion": "Tortillas de Maíz", "precioUni": 0.10 },
    { "numItem": 6, "cantidad": 5.00, "uniMedida": 59, "descripcion": "Tomate", "precioUni": 1.20 },
    { "numItem": 7, "cantidad": 5.00, "uniMedida": 59, "descripcion": "Cebolla", "precioUni": 0.90 },
    { "numItem": 8, "cantidad": 5.00, "uniMedida": 59, "descripcion": "Totopos de Maíz", "precioUni": 2.00 },
    { "numItem": 9, "cantidad": 2.00, "uniMedida": 59, "descripcion": "Salsa Roja", "precioUni": 1.50 },
    { "numItem": 10, "cantidad": 2.00, "uniMedida": 59, "descripcion": "Salsa Verde", "precioUni": 1.50 },
    { "numItem": 11, "cantidad": 10.00, "uniMedida": 59, "descripcion": "Papa", "precioUni": 1.00 },
    { "numItem": 12, "cantidad": 5.00, "uniMedida": 59, "descripcion": "Zanahoria", "precioUni": 0.80 },
    { "numItem": 13, "cantidad": 12.00, "uniMedida": 59, "descripcion": "Elote", "precioUni": 0.50 }
  ],
  "resumen": {
    "totalGravada": 210.30,
    "subTotalVentas": 210.30,
    "subTotal": 210.30,
    "montoTotalOperacion": 210.30,
    "totalPagar": 210.30,
    "totalLetras": "DOSCIENTOS DIEZ DOLARES CON 30/100 CENTAVOS."
  }
}

## 2. Compra Impresa (Llenado Manual)
// Usa estos datos para llenar el formulario de la segunda imagen
{
  "claseDocumento": "Impreso (papel)",
  "tipoDocumento": "Factura (01)",
  "numeroDocumento": "FAC-001-2026",
  "fechaEmision": "2026-11-26",
  "proveedor": "PriceSmart El Salvador, S.A. de C.V.",
  "observaciones": "Compra de papas para la semana"
}
```
#### notas
- Notas 2.
- 
```java title:"Notas"
## 1. Nota de Crédito (05) - Devolución o Descuento
// Usa este JSON para llenar el formulario y simular una devolución parcial.
// En este ejemplo, "devolvemos" $5.00 de la compra original.
{
  "tipoNota": "Nota de crédito (05)",
  "claseDocumento": "DTE (electrónico)",
  "fechaEmision": "2026-11-26",
  "numeroNota": "DTE-05-M001P001-000000000000001",
  "montoGravado": 5.00,
  "montoExento": 0.00,
  "iva": 0.65
}
// Nota para la demo: El sistema calculará el IVA automáticamente (13% de 5.00).
// Al guardar, el inventario de los insumos seleccionados bajará.
## 2. Nota de Débito (06) - Cargo Adicional
// Usa este JSON para simular que el proveedor olvidó cobrar algo y nos suma a la deuda.
// En este ejemplo, nos cobran $2.00 extra.
{
  "tipoNota": "Nota de débito (06)",
  "claseDocumento": "DTE (electrónico)",
  "fechaEmision": "2026-11-26",
  "numeroNota": "DTE-06-M001P001-000000000000001",
  "montoGravado": 2.00,
  "montoExento": 0.00,
  "iva": 0.26
}
// Nota para la demo: Al guardar, el monto total de la compra original aumentará.
```
### Productos
- Directos 3. 
- Compuestos 2 (Recetas 2).
- Modificadores (3 en el primer producto).

```json title:"Productos - SIRE APP"

## 1. Producto Directo: Coca-Cola 2L
{
  "tipoProducto": "DIRECTO",
  "nombre": "Coca-Cola 2L",
  "categoriaId": 3,
  "precio": 2.50,
  "tipoVenta": "GRAVADA",
  "codigo": "BEB-001",
  "imagenes": [],
  "descripcion": "Bebida gaseosa fría de 2 litros."
}

## 2. Producto Directo: Jugo de Naranja 1L
{
  "tipoProducto": "DIRECTO",
  "nombre": "Jugo de Naranja 1L",
  "categoriaId": 3,
  "precio": 2.00,
  "tipoVenta": "GRAVADA",
  "codigo": "BEB-002",
  "imagenes": [],
  "descripcion": "Jugo natural de naranja exprimido."
}

## 3. Producto Directo: Flan de Caramelo
{
  "tipoProducto": "DIRECTO",
  "nombre": "Flan de Caramelo",
  "categoriaId": 1,
  "precio": 1.50,
  "tipoVenta": "GRAVADA",
  "codigo": "POS-001",
  "imagenes": [],
  "descripcion": "Delicioso postre casero de flan con caramelo."
}

## 4. Producto Compuesto: Sopa de Res
{
  "tipoProducto": "COMPUESTO",
  "nombre": "Sopa de Res",
  "categoriaId": 2,
  "precio": 7.50,
  "tipoVenta": "GRAVADA",
  "codigo": "PLA-001",
  "imagenes": [],
  "descripcion": "Sopa tradicional de res con verduras frescas."
}

## 5. Producto Compuesto: Nachos con Carne
{
  "tipoProducto": "COMPUESTO",
  "nombre": "Nachos con Carne",
  "categoriaId": 1,
  "precio": 6.00,
  "tipoVenta": "GRAVADA",
  "codigo": "ENT-001",
  "imagenes": [],
  "descripcion": "Totopos de maíz cubiertos con carne molida, queso y jalapeños."
}
```

#### Recetas
```json title:"Referencia de Recetas - SIRE APP"

## 1. Receta: Sopa de Res
{
  "nombre": "Sopa de Res",
  "produceUnidades": 1,
  "descripcion": "Receta base para una porción individual de sopa tradicional de res.",
  "insumos": [
    { "insumo": "Carne de Res", "cantidad": 0.100, "referencia": "100g" },
    { "insumo": "Hueso de Res", "cantidad": 0.150, "referencia": "150g" },
    { "insumo": "Tomate", "cantidad": 0.050, "referencia": "50g" },
    { "insumo": "Cebolla", "cantidad": 0.020, "referencia": "20g" },
    { "insumo": "Papa", "cantidad": 0.050, "referencia": "50g" },
    { "insumo": "Zanahoria", "cantidad": 0.030, "referencia": "30g" },
    { "insumo": "Elote", "cantidad": 0.5, "referencia": "Media unidad" }
  ]
}

## 2. Receta: Nachos con Carne
{
  "nombre": "Nachos con Carne",
  "produceUnidades": 1,
  "descripcion": "Receta para un plato individual de nachos con carne y queso.",
  "insumos": [
    { "insumo": "Carne Molida", "cantidad": 0.080, "referencia": "80g" },
    { "insumo": "Totopos de Maíz", "cantidad": 0.100, "referencia": "100g" },
    { "insumo": "Queso Cheddar", "cantidad": 0.030, "referencia": "30g" },
    { "insumo": "Chile Jalapeño", "cantidad": 0.010, "referencia": "10g (al gusto)" },
    { "insumo": "Aguacate", "cantidad": 0.25, "referencia": "1/4 de unidad" }
  ]
}
```
#### modificadores
```json title:"Modificadores - SIRE APP"

## 1. Modificador: Extra Queso (Agregar)
{
  "nombre": "Extra Queso",
  "tipo": "Agregar (extra)",
  "precioAdicional": 0.50,
  "insumo": "Queso Cheddar",
  "cantidadInsumo": 0.030
}
// Nota: Para los Nachos. Suma $0.50 y descuenta 30g extra de queso.

## 2. Modificador: Extra Carne (Agregar)
{
  "nombre": "Extra Carne Molida",
  "tipo": "Agregar (extra)",
  "precioAdicional": 1.00,
  "insumo": "Carne Molida",
  "cantidadInsumo": 0.050
}
// Nota: Para los Nachos. Suma $1.00 y descuenta 50g extra de carne.

## 3. Modificador: Sin Cebolla (Quitar)
{
  "nombre": "Sin Cebolla",
  "tipo": "Quitar (sin...)",
  "precioAdicional": 0.00,
  "insumo": "Cebolla",
  "cantidadInsumo": 0.020
}
// Nota: Para la Sopa de Res. No cambia el precio, pero al momento de vender, 
// el sistema NO descontará los 20g de cebolla de la receta base.
```
### Ajustes
- 2 registros

