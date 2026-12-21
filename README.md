# CatchTrap · Frontend

Aplicación web de **CatchTrap**, el sistema de fiscalización electrónica que detecta excesos de velocidad por tramos mediante una red distribuida de nodos IoT. Desde esta interfaz, las entidades fiscalizadoras monitorean los sensores, validan las infracciones y generan las multas, y los ciudadanos consultan y pagan sus papeletas.

Proyecto del curso **Arquitectura de Computadoras (1ASI0725)** de la UPC, equipo Fast Track.

| Repositorio | Contenido |
|---|---|
| [CatchTrap-Project-Report](https://github.com/MRMpro13/CatchTrap-Project-Report) | Informe del proyecto: investigación, requisitos, componentes (SBM y SBC) y propuesta de solución |
| [Prototipo en Cisco Packet Tracer](https://github.com/MRMpro13/CatchTrap-Project-Report/tree/main/prototype) | Red de nodos IoT que miden la velocidad por tramo y activan alarmas y cámaras |
| **CatchTrap-Frontend** (este repositorio) | Aplicación web para fiscalizadores y ciudadanos |

## 🛠️ Tecnologías

![Vue.js](https://img.shields.io/badge/Vue.js_3-4FC08D?style=for-the-badge&logo=vuedotjs&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-9135FF?style=for-the-badge&logo=vite&logoColor=white)
![Pinia](https://img.shields.io/badge/Pinia-FFD859?style=for-the-badge&logo=pinia&logoColor=black)
![PrimeVue](https://img.shields.io/badge/PrimeVue-41B883?style=for-the-badge&logo=primevue&logoColor=white)
![Leaflet](https://img.shields.io/badge/Leaflet-199900?style=for-the-badge&logo=leaflet&logoColor=white)
![Axios](https://img.shields.io/badge/Axios-5A29E4?style=for-the-badge&logo=axios&logoColor=white)
![vue-i18n](https://img.shields.io/badge/vue--i18n-26A69A?style=for-the-badge&logo=i18next&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

- **Vue 3 + Vite** como base de la SPA, con **Vue Router** para la navegación.
- **Pinia** para el estado de cada módulo.
- **PrimeVue 4** (tema Material) y **PrimeFlex** para la interfaz, con diálogos de confirmación y notificaciones.
- **Leaflet** para los mapas de sensores e infracciones.
- **Axios** para consumir la API REST.
- **vue-i18n** con la interfaz en español (por defecto) e inglés.
- **json-server** como API simulada para desarrollo local.

## ✨ Funcionalidades

| Módulo | Ruta | Qué permite hacer |
|---|---|---|
| Inicio | `/` | Resumen general: total de sensores y su estado, infracciones pendientes y validadas, reportes generados y accesos directos a cada módulo |
| Monitoreo de sensores | `/monitoring` | Ver el estado de cada sensor (operativo, mantenimiento, inactivo), su batería, último ping y firmware; filtrar por estado o ubicación; ver los sensores en un mapa; y actualizar el firmware de los nodos desactualizados, uno por uno o todos a la vez |
| Validación de infracciones | `/infractions` | Revisar las infracciones detectadas con su placa, velocidad, límite y exceso; filtrar por placa o por gravedad (medio, alto, crítico); ver en el mapa dónde se capturó la velocidad; y validar o descartar cada infracción. Al validarla se genera la multa automáticamente |
| Portal ciudadano | `/citizen` | Consultar las multas de un vehículo por su placa, pagar las pendientes en línea y descargar el comprobante |
| Reportes estadísticos | `/analytics` | Ver los reportes de infracciones registradas por periodo y descargarlos |

**Regla de la multa:** al validar una infracción se crea un ticket por S/ 10 por cada km/h sobre el límite. Por ejemplo, 85 km/h en una vía de 60 km/h genera una multa de S/ 250.

> El pago en línea y la descarga de reportes y comprobantes son simulados: el pago marca el ticket como pagado en la API y las descargas solo muestran un aviso.

## 🏗️ Arquitectura

El código está organizado por **bounded contexts** (Domain-Driven Design). Cada uno separa su modelo de dominio, su lógica de aplicación, su acceso a la API y sus vistas:

```
src/
├── monitoring/     Monitoreo de sensores
├── infractions/    Validación de infracciones y generación de multas
├── citizen/        Portal ciudadano: consulta y pago de multas
├── analytics/      Reportes estadísticos
├── shared/         Cliente HTTP base, barra de navegación, notificaciones, idioma, inicio y página 404
├── locales/        Textos en español (es.json) e inglés (en.json)
├── router.js
├── pinia.js
├── i18n.js
└── main.js
```

Dentro de cada contexto:

| Capa | Contenido |
|---|---|
| `domain/model` | Entidades (`Sensor`, `Infraction`, `Ticket`, `Report`) |
| `application` | Store de Pinia con los casos de uso del módulo |
| `infrastructure` | Cliente de la API y *assemblers* que convierten las respuestas en entidades |
| `presentation` | Vistas y componentes Vue |

## 🔌 API

La aplicación consume una API REST con estos recursos:

| Recurso | Uso |
|---|---|
| `/sensors` | Lista de sensores; `PATCH` para actualizar el firmware de un nodo |
| `/firmware` | Última versión de firmware disponible |
| `/infractions` | Infracciones detectadas; `PUT` para validarlas o descartarlas |
| `/tickets` | Multas: se crean al validar una infracción, se buscan por placa (`?plate=`) y se pagan con `PATCH` |
| `/reports` | Reportes estadísticos |

Datos de ejemplo en [`server/db.json`](server/db.json): 12 sensores en avenidas de Lima, 12 infracciones, 5 multas y 2 reportes.

## 🚀 Ejecución local

Requisitos: Node.js 22 o superior y npm.

```bash
# 1. Instalar dependencias
npm install

# 2. Levantar la API simulada en http://localhost:3000/api/v1
npm run server
```

En otra terminal, crea un archivo `.env.local` en la raíz para que la aplicación use la API local:

```bash
VITE_CATCHTRAP_API_URL=http://localhost:3000/api/v1
```

Luego inicia la aplicación:

```bash
# 3. Servidor de desarrollo en http://localhost:5173
npm run dev
```

Otros scripts:

| Comando | Descripción |
|---|---|
| `npm run build` | Genera la versión de producción en `dist/` |
| `npm run preview` | Sirve localmente la versión de producción |

### Variables de entorno

| Variable | Descripción |
|---|---|
| `VITE_CATCHTRAP_API_URL` | URL base de la API. Si no se define, se usa la API simulada publicada en Azure API Management, que ya no está activa |
| `VITE_CATCHTRAP_API_KEY` | Clave de suscripción de Azure API Management (opcional). Se envía en el encabezado `Ocp-Apim-Subscription-Key` |
| `VITE_INFRACTIONS_ENDPOINT_PATH` | Ruta del recurso de infracciones (por defecto `/infractions`) |
| `VITE_CITIZENS_ENDPOINT_PATH` | Ruta del recurso de multas del portal ciudadano (por defecto `/tickets`) |

## ☁️ Despliegue

La aplicación está preparada para desplegarse en **Vercel**. El archivo [`vercel.json`](vercel.json) redirige todas las rutas a `index.html` para que Vue Router funcione al recargar cualquier página. En Vercel hay que definir `VITE_CATCHTRAP_API_URL` apuntando a una API disponible.
