# Third-Party Notices — Capibara CMS

Capibara CMS se distribuye bajo GNU General Public License, versión 2 o posterior (`GPL-2.0-or-later`), según se establece en [LICENSE](LICENSE).

Los componentes y recursos de terceros listados a continuación conservan sus respectivas licencias, autorías y avisos originales en sus ubicaciones dentro del repositorio y del paquete de distribución.

## Componentes y recursos redistribuidos (repositorio y paquete ZIP)

| Componente | Versión real | Origen oficial | Licencia | Archivo de aviso incluido | Alcance |
| --- | --- | --- | --- | --- | --- |
| **HTMLPurifier** (`ezyang/htmlpurifier`) | `4.18.0` | https://htmlpurifier.org/ (Edward Z. Yang) | `LGPL-2.1-or-later` | `local-packages/htmlpurifier-4.18.0/LICENSE` | CMS (runtime PHP, sanitización HTML) |
| **PHPMailer** (`phpmailer/phpmailer`) | `6.12.0` (`d1ac35d784bf...`) | https://github.com/PHPMailer/PHPMailer | `LGPL-2.1` | `local-packages/phpmailer-6.12.0/LICENSE` | CMS (runtime PHP, transporte SMTP) |
| **DM Sans** (fuente WOFF2 `latin` y `latin-ext`) | Empaquetada desde Google Fonts (`dm-fonts`) | https://github.com/googlefonts/dm-fonts (The DM Sans Project Authors) | `OFL-1.1` (SIL Open Font License 1.1) | `admin/public/assets/fonts/dm-sans/LICENSE-OFL.txt` | CMS (panel de administración) |
| **Mozilla CA Root Certificates** (`cacert.pem`) | Snapshot `2026-09-25` (`mk-ca-bundle.pl v1.33`) | https://curl.se/docs/caextract.html (extraído de Mozilla NSS `certdata.txt`) | `MPL-2.0` (paquete de datos de certificados raíz, archivo PEM independiente) | Encabezado de procedencia en `cacert.pem` | CMS (verificación TLS saliente) |
| **Imagen base de diseño inicial** (`service-starter-hero.jpg`) | Empaquetada con el tema `default` | Recurso propio del proyecto Capibara CMS | `CC0-1.0` / `MIT` | `themes/default/assets/LICENSE.md` | Tema `default` (diseño reutilizable `services_home`) |
| **Iconos lineales SVG integrados** | N/A (sin librería externa) | Trazos geométricos mínimos escritos directamente en plantillas/CSS de Capibara CMS | `GPL-2.0-or-later` | [LICENSE](LICENSE) | CMS / Tema `default` |

## Herramientas de desarrollo y compilación (no redistribuidas en el ZIP)

| Componente | Versión real | Origen oficial | Licencia | Archivo de aviso incluido | Alcance |
| --- | --- | --- | --- | --- | --- |
| **Astro** (`astro`) | `^5.0.0` (`frontend/astro/package.json`) | https://github.com/withastro/astro | `MIT` | No redistribuido en el ZIP (`node_modules/` excluido de Git y del paquete) | Herramienta de desarrollo / compilación externa de `themes/default/astro-shells/` |

## Notas sobre condiciones y compatibilidad

- **LGPL-2.1 (HTMLPurifier y PHPMailer):** Sus avisos y textos completos de licencia se conservan sin modificar en `local-packages/`. Conforme a la sección 3 de LGPL-2.1, su redistribución junto con software bajo `GPL-2.0-or-later` es permitida preservando dichos avisos.
- **SIL OFL-1.1 (DM Sans):** Los archivos de fuente conservan exclusivamente su licencia `OFL-1.1`, no se relicencian bajo GPL y no pueden venderse por separado por sí mismos; su empaquetado junto al software está permitido conservando `LICENSE-OFL.txt`.
- **MPL-2.0 (`cacert.pem`):** Es un conjunto externo de certificados raíz X.509 en formato PEM distribuido sin modificar como archivo de datos separado (no código enlazado). En caso de redistribución combinada bajo términos GPL estrictos, tener en cuenta que `MPL-2.0` es compatible con GPLv3+ (posible al distribuir Capibara CMS bajo `GPL-2.0-or-later`), pero **no** con GPLv2-only.
- **Shells exportados (`themes/default/astro-shells/`):** Contienen HTML y CSS generados a partir de las plantillas propias de Capibara CMS compiladas con Astro (MIT). No incluyen `node_modules/` ni runtime de Node.js.
- **Nombre y logotipo:** La licencia de código (`GPL-2.0-or-later`) no concede automáticamente derechos de marca sobre el nombre ni el logotipo de Capibara CMS.
