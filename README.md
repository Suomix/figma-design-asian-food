# 🛒 E-Commerce Project - Especificaciones del Sistema

Este documento detalla los requerimientos técnicos y funcionales del proyecto. El sistema está diseñado bajo un enfoque de catálogo interactivo con gestión de carrito de compras y optimización para dispositivos móviles.

---

## 📋 Requerimientos Funcionales (RF)
Se han definido **21 requerimientos** que cubren las interacciones esenciales del usuario con la plataforma.

| ID | Categoría | Descripción |
| :--- | :--- | :--- |
| **RF-01** | Catálogo | Visualización dinámica de productos con imagen, precio y descripción. |
| **RF-02** | Catálogo | Vista detallada de producto con especificaciones técnicas completas. |
| **RF-03** | Catálogo | Sistema de filtrado por categorías (ej. hardware, periféricos). |
| **RF-04** | Catálogo | Buscador global de productos con filtrado en tiempo real. |
| **RF-05** | Catálogo | Indicador visual de stock (disponibilidad inmediata o agotado). |
| **RF-06** | Catálogo | Ordenamiento de productos por precio (ascendente/descendente). |
| **RF-07** | Carrito | Adición de productos al carrito desde cualquier vista del catálogo. |
| **RF-08** | Carrito | Modificación de cantidades de cada ítem dentro del carrito. |
| **RF-09** | Carrito | Eliminación individual de productos seleccionados. |
| **RF-10** | Carrito | Persistencia de datos del carrito mediante *LocalStorage*. |
| **RF-11** | Carrito | Cálculo automático de subtotales por cada línea de producto. |
| **RF-12** | Carrito | Cálculo del total general de la compra en tiempo real. |
| **RF-13** | Carrito | Función de vaciado total del carrito con un solo clic. |
| **RF-14** | Navegación | Menú superior (Header) fijo con accesos directos a secciones clave. |
| **RF-15** | Navegación | Sección Hero dinámica con banners de promociones actuales. |
| **RF-16** | Navegación | Footer informativo con enlaces legales y redes sociales. |
| **RF-17** | UX/UI | Notificaciones tipo "Toast" para confirmar acciones exitosas. |
| **RF-18** | UX/UI | Diseño 100% responsivo adaptable a cualquier resolución de pantalla. |
| **RF-19** | UX/UI | Sección de contacto con formulario validado. |
| **RF-20** | Control | Validación de estado de carrito (bloqueo de checkout si está vacío). |
| **RF-21** | Control | Resumen final detallado antes de proceder al pago. |

---

## ⚙️ Requerimientos No Funcionales (RNF)
Se establecen **21 atributos de calidad** para garantizar un software robusto, seguro y escalable.

### 🚀 Rendimiento y Estética
* **RNF-01:** Tiempo de carga inicial inferior a 2.5 segundos.
* **RNF-02:** Optimización de activos multimedia mediante formatos WebP.
* **RNF-03:** Implementación de *Lazy Loading* para carga diferida de imágenes.
* **RNF-04:** Animaciones fluidas de 60fps para mejorar la interactividad.
* **RNF-05:** Identidad visual coherente con la paleta de colores de la marca.
* **RNF-06:** Consistencia tipográfica en todos los módulos del sitio.

### 📱 Usabilidad y Accesibilidad
* **RNF-07:** Compatibilidad Cross-browser (Chrome, Firefox, Safari, Edge).
* **RNF-08:** Cumplimiento de estándares de accesibilidad WCAG (contraste y etiquetas).
* **RNF-09:** Diseño *Mobile-First* garantizando usabilidad en pantallas pequeñas.
* **RNF-10:** Interfaz intuitiva (flujo de compra en menos de 3 clics).
* **RNF-11:** Localización completa al idioma español.

### 🛠️ Ingeniería y Seguridad
* **RNF-12:** Arquitectura basada en componentes reutilizables.
* **RNF-13:** Código limpio siguiendo principios SOLID y guías de estilo.
* **RNF-14:** Documentación técnica integrada en el código fuente.
* **RNF-15:** Control de versiones estricto mediante Git.
* **RNF-16:** Gestión eficiente de errores (páginas 404 personalizadas).
* **RNF-17:** Validación de datos en el lado del cliente para prevenir inputs vacíos.
* **RNF-18:** Sanitización de entradas para evitar ataques XSS básicos.
* **RNF-19:** Escalabilidad horizontal para soportar incremento en el catálogo de productos.
* **RNF-20:** Uso de frameworks modernos para asegurar soporte a largo plazo.
* **RNF-21:** Manejo de estados globales para la integridad de los datos del carrito.

---

## 🛠️ Tecnologías Sugeridas

https://www.figma.com/make/6WVrVHLJYAn3EeuEWSx81V/Ecommerce-website-design?t=9vN5xRuP1zzlzQdT-0
* **Frontend:** [Ej: React / Vue / Vanilla JS]
* **Estilos:** [Ej: Tailwind CSS / SASS]
* **Herramientas:** Rufus (para booteo de entornos), OBS (para demostraciones de video).
