# Repuestos T · Sistema VB

Sistema de gestión de **Repuestos T** (distribuidor de repuestos de motos, Tucumán), armado por **Vincular Business** desde la fuente única del Sistema VB (repositorio AlmacenRAVE).

**Dirección:** https://raveholding.github.io/repuestost/

## Qué es

Sistema de distribuidora (molde Distribuidora de VB, plan Pro) con:

- **Tienda / lista de precios online** del rubro: arranca ahí. Al sistema se entra con **«Acceso del equipo»** o con **doble clic en el logo**.
- **Vender** con teclas F (también desde el celular), caja, cierres y cuenta corriente.
- **Preventa** (cartera por zona y día de visita, pedidos y cobranza en la calle), **Pedidos de venta** (armado, remitos, facturación),
  **Reparto y despacho** (hojas de ruta, copiloto del repartidor, rendición) y **Acopios**.
- **Listas de precios** y precio por presentación (unidad, caja y bulto), acuerdos por cliente, depósitos y toma de inventario.
- **Clientes con provincia y localidad**: alta con la provincia por defecto **Tucumán**, filtro por provincia/localidad, campañas de WhatsApp
  y exportación sólo con los filtrados, importación desde Excel/CSV.
- **Buscar por moto**: marca → modelo, código de fábrica y código alternativo; la misma búsqueda funciona en Vender, Inventario y la tienda. Cada artículo se edita en «Códigos y motos».
- Sin Centro Inteligente y sin notificaciones push. Estética de Almacén RAVE (barra lateral oscura) con acento propio.

## Usuarios

Dueño · Administración · Preventista · Depósito · Reparto. **Hoy se entra con un toque** (como en las demos, porque todavía no hay nube).
Cuando se conecte la nube, cada uno pasa a entrar con **su usuario y clave**.

## Datos

Todo lo que trae cargado (catálogo, precios, clientes del NOA, proveedores, pedidos, repartos y movimientos) es **de EJEMPLO** y está rotulado
«(ejemplo)». Para empezar con los datos reales: **Configuración → Negocio → «Empezar con mis datos»** (borra los ejemplos y deja la
configuración, los usuarios y las categorías). Mientras no haya nube, los datos quedan **sólo en el navegador de cada equipo**.
Los pedidos por WhatsApp de la tienda llegan por ahora al WhatsApp de Vincular Business, hasta tener el número del cliente.

## Cómo se arma

Desde AlmacenRAVE (no se edita este repositorio a mano):

```
sh tools/clientes/armar-clientes.sh /tmp/cli repuestost /home/claude      # compila y copia index.html, sw.js, íconos y manifiestos acá
python3 fuente/pruebas/cli1.py /tmp/cli                              # pruebas (carga, alta y filtro por provincia, preventa → reparto → cuenta corriente, celular)
```

Fuente: `fuente/modulos/capas/distcli/` (capa del cliente) sobre el núcleo de Almacén RAVE + `tools/clientes/` (logo, pie fiscal de ejemplo).

## Qué falta

- **Nube** (base Supabase; el dueño de VB está decidiendo si es compartida) → datos en línea entre equipos y usuarios con clave.
- **Datos reales**: productos y precios (se pueden importar desde Excel), clientes, proveedores, saldos de cuenta corriente.
- **Logo real** (hoy: logo genérico con la V de Vincular Business y el nombre).
- **Datos fiscales reales** (razón social, CUIT, condición de IVA, domicilio, QR de Data Fiscal) y el **WhatsApp** del negocio.
- Nombres de los usuarios del equipo, zonas de reparto y vehículos.

Desarrollado por **Vincular Business** · (387) 448-4132 · vincularbusiness@gmail.com

## Cambios del 24/12/2026
- Al marcar un artículo pasa siempre directo a la cantidad; menú que se pliega, barra superior pareja y «Comprar con el celular» en «Productos y stock». No se quitó ninguna pantalla. El asistente inteligente está a la vista mientras el cliente evalúa el sistema (es del plan VB Total). «Vender» y el usuario van con el color del negocio, y la cámara se ve en el celular.

## Control de caja (25/12/2026)
- Cierre ciego: quien atiende cuenta y entrega la caja sin ver ventas ni lo esperado (un solo recuento); el dueño o el encargado la revisa y la sella en «Control de caja».
- Queda registro de lo que se quita de un ticket, los tickets borrados, los descartados en pausa y lo que quedó cargado al cerrar el sistema, con un resumen por empleado.
- Rebajas grandes con permiso del encargado, conteo del día y pérdidas del mes. Se ajusta en Control de caja → Ajustes; se apaga en Módulos.

