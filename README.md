<div align="center">

# 🛒 Catálogo en línea con solicitud de cotización

**Caso de estudio · Proyecto real desarrollado para un comercio**

</div>

> 🔒 **Confidencial.** Este proyecto se hizo para un comercio privado. **No se publican el código, el nombre del negocio, su dirección web ni sus datos**.
> Las imágenes son **ilustrativas, con datos ficticios**: muestran cómo funciona, no la tienda real.

---

## El problema

El negocio tenía cientos de productos en hojas de Excel y atendía cotizaciones una por una por teléfono y mensajes. Necesitaba mostrar su catálogo en internet, recibir solicitudes ordenadas y saber qué buscaban sus clientes.

## La solución

Un sitio web con catálogo público, "carrito" de solicitud de cotización (sin cobro en línea) y un panel de administración seguro.

| Función | Qué hace |
|---|---|
| 🗂 **Catálogo público** | Búsqueda por nombre o código, categorías, destacados, marcas y precio opcional («Consultar») |
| 🧺 **Solicitud de cotización** | El cliente arma su lista y el negocio la recibe por correo, lista para responder |
| 📥 **Importar desde Excel o CSV** | Reconoce las columnas aunque tengan otro nombre (SKU, Stock, Familia…), corrige formatos y muestra una **vista previa** antes de guardar |
| 🖼 **Fotos y marcas** | Carga y optimización automática de imágenes |
| 📊 **Métricas propias** | Visitas por día sin contar robots, productos más vistos y **búsquedas sin resultado** (para saber qué productos agregar) |
| 🔐 **Ingreso en dos pasos** | Contraseña + código de 6 dígitos por correo que vence y se guarda cifrado; bloqueo tras intentos fallidos |
| ✉️ **Correo configurable** | La clave del correo se guarda cifrada |
| 🚀 **Listo para publicar** | Revisión automática de la configuración antes de salir a producción; funciona en hosting compartido |

## Imágenes ilustrativas

| | |
|---|---|
| ![Catálogo público](imagenes/01_catalogo_publico.png) | ![Importar Excel](imagenes/02_importar_excel.png) |
| **Catálogo público** con solicitud de cotización | **Importar inventario** con vista previa y validación |
| ![Métricas](imagenes/03_metricas.png) | ![Ingreso con código](imagenes/04_ingreso_con_codigo.png) |
| **Métricas:** visitas y búsquedas sin resultado | **Ingreso seguro** en dos pasos |

## Tecnologías

`Python` · `Flask` · `Flask-Login` · `SQLAlchemy` · `openpyxl` · `Pillow` · `cryptography` · `Waitress` · `HTML/CSS/JS`

## Mi rol

Análisis de la necesidad, diseño de la base de datos, desarrollo completo del sitio y del panel, seguridad y puesta en producción.

---

*Autor: Alexander González · [github.com/ba1001](https://github.com/ba1001)*
