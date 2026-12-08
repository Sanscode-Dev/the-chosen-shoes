# the chosen shoes — Catálogo Digital Deportivo Multimarca

Landing Page interactiva **100 % Mobile-First** diseñada para el mercado venezolano con acceso rápido mediante escaneo de código QR, filtrado instantáneo por marcas, precios bimoneda (**USD $ / Bolívares Bs.**) y flujo de solicitud de disponibilidad directo a **WhatsApp**.

---

## Características Principales

- **Pantalla Inicial por Logos de Marcas:** Primera vista enfocada en las tarjetas visuales con logos SVG de las **14 categorías/marcas** disponibles (**104 modelos únicos** clasificados).
- **Filtrado Instantáneo y Buscador en Vivo:** Navegación sin recargas de página, barra *sticky* superior para cambiar de marca rápidamente y buscador por modelo o color.
- **Precios Bimoneda Automáticos:** Cálculo dinámico en Bolívares (`Bs.`) a partir del precio en dólares (`$`) usando una sola constante global (`TASA_CAMBIO_BS`). Si un modelo aún no tiene precio cargado (`precioUSD: null`), muestra automáticamente *"Por confirmar"*.
- **Selector Interactivo de Tallas:** Selección táctil de talla en la tarjeta del producto o directamente dentro del *bottom sheet* móvil antes de enviar.
- **Conversión Directa a WhatsApp (`wa.me`):** Modal tipo *bottom sheet* con resumen del calzado, validación en línea de **Nombre**, **Apellido** y **Teléfono**, y envío estructurado a WhatsApp con enlace de respaldo para navegadores integrados (Instagram, TikTok, lectores QR).

---

## Paleta de Colores Oficial

| Rol Visual | Hex | Uso en la Interfaz |
| :--- | :--- | :--- |
| **Obsidian Black** | `#0F0F0F` | Fondo principal, cabecera e inputs |
| **Elevated Charcoal** | `#202020` | Tarjetas de marcas, tarjetas de zapatos y modal |
| **Electric Neon Green** | `#5DD62C` | Botones de acción (CTA), precios destacados, bordes activos e indicadores |
| **Forest Green** | `#337418` | Resplandores ambientales, etiquetas secundarias y estados *hover* |
| **Crisp Off-White** | `#F8F8F8` | Tipografía principal de alta legibilidad |

---

## Estructura del Proyecto

```text
the-chosen-shoes/
├── index.html          # Aplicación principal (HTML5 + Tailwind CSS CDN + Vanilla JS)
├── catalog-data.js     # Base de datos de los 104 modelos clasificados por marca
├── assets/
│   └── shoes/          # Fotografías organizadas por marca (jordan-01.jpeg, nike-01.jpeg, etc.)
└── README.md           # Documentación del proyecto
```

---

## Inventario Clasificado por Marca (104 Modelos Únicos)

- **Jordan:** 29 modelos
- **Adidas:** 24 modelos
- **Nike:** 22 modelos
- **On Running:** 7 modelos
- **Crocs:** 5 modelos
- **New Balance:** 4 modelos
- **ASICS:** 2 modelos
- **Onitsuka Tiger:** 2 modelos
- **Timberland:** 2 modelos
- **Fessura:** 2 modelos
- **Vans:** 1 modelo
- **Converse:** 1 modelo
- **Prada:** 1 modelo
- **Otras Marcas:** 2 modelos

---

## Administración Rápida

### 1. Actualizar Tasa del Día o Número de WhatsApp
Abre `index.html` y ubica la sección `CONFIGURACIÓN GLOBAL DE LA TIENDA`:

```javascript
const TASA_CAMBIO_BS = 54.50;
const FECHA_ACTUALIZACION = "07/12/2026";
const WHATSAPP_NUMERO = "584121851726"; // Código de país 58 + número sin el 0 inicial
```

### 2. Asignar Precios, Tallas o Agregar Zapatos
Abre `catalog-data.js` y edita cualquier objeto dentro de `window.CATALOG_PRODUCTS`:

```javascript
{
  "id": "jordan-01",
  "marca": "Jordan",
  "modelo": "Air Jordan 11 Retro Bred",
  "detalle": "Negro / Rojo / Blanco Charol",
  "precioUSD": 120,
  "tallas": ["40", "41", "42", "43"],
  "imagen": "assets/shoes/jordan-01.jpeg"
}
```

---

## Ejecución Local y Despliegue

Para previsualizar localmente:

```bash
python -m http.server 8123
```

Luego abre `http://localhost:8123` en tu navegador o teléfono móvil.  
El proyecto es 100 % estático y está listo para desplegarse gratis en **GitHub Pages**, **Netlify**, **Vercel** o **Cloudflare Pages**.
