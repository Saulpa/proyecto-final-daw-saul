# 02 · Diseño de mi proyecto (RA2)

> **Plantilla.** Se entrega con **H2, el 21-ene-2027**. La rellenas en dos semanas: apartados **1 a 4** y el **contexto** del 8 (26-nov a 3-dic), y el resto (3 a 10-dic).
> Cómo se hace: guía **H2-A** del repositorio del curso.
> Tu repositorio es público: no escribas claves ni datos personales.

## 1. Información recopilada (CE 2a)

Cinco temas, cada uno con **dos fuentes de organizaciones distintas**. El estado `leído` significa que la página se abrió y se leyó el contenido que se cita en la columna anterior.

| Tema | Qué he averiguado | Enlace | Fecha de acceso | Estado (`leído` / `sin leer`) |
|---|---|---|---|---|
| Entrega de un modelo 3D en el navegador | glTF es una especificación **libre de regalías** para transmitir y cargar escenas y modelos 3D con el mínimo peso; se puede guardar en un único archivo binario `.glb`, usa materiales PBR (color base, metalizado, rugosidad) y glTF 2.0 es el estándar ISO/IEC 12113:2022 | https://www.khronos.org/gltf/ | 2026-12-03 | `leído` |
| Entrega de un modelo 3D en el navegador | WebGL pinta gráficos 3D dentro de un `canvas` de HTML5 con una API basada en OpenGL ES 2.0; es la base sobre la que trabaja three.js | https://developer.mozilla.org/es/docs/Web/API/WebGL_API | 2026-12-03 | `leído` |
| Control del visor y alternativa comercial | La biblioteca three.js incluye `GLTFLoader` para cargar glTF/GLB, `OrbitControls` para girar, acercar y alejar, y materiales con color para la carrocería | https://threejs.org/docs/ | 2026-12-03 | `leído` |
| Control del visor y alternativa comercial | CloudPano ofrece recorridos y giros 360º: 3 recorridos gratis que caducan a los 120 días, plan PRO 27 $/mes y plan PRO PLUS 33 $/mes facturado anualmente | https://www.cloudpano.com/learn/cloudpano-pricing | 2026-11-13 | `leído` |
| Rendimiento medible | Los Core Web Vitals fijan LCP ≤ 2,5 s, INP ≤ 200 ms y CLS ≤ 0,1, medidos en el **percentil 75** de las cargas; se pueden medir en laboratorio con Lighthouse o DevTools | https://web.dev/articles/vitals | 2026-12-03 | `leído` |
| Rendimiento medible | El rendimiento web mezcla métricas objetivas (tiempo de carga, fotogramas por segundo, tiempo hasta la interacción) con la percepción de la persona; MDN reúne las técnicas y las APIs de medición | https://developer.mozilla.org/es/docs/Web/Performance | 2026-12-03 | `leído` |
| Accesibilidad de la interfaz | WCAG 2.1 define criterios verificables en tres niveles (A, AA, AAA); entre ellos, reflujo sin scroll en dos dimensiones a 320 px (1.4.10, AA) y contraste mínimo de 4,5:1 en el texto (1.4.3, AA) | https://www.w3.org/TR/WCAG21/ | 2026-12-03 | `leído` |
| Accesibilidad de la interfaz | MDN explica la accesibilidad web, el HTML semántico como base, las buenas prácticas de CSS y JavaScript y el uso básico de WAI-ARIA para controles complejos | https://developer.mozilla.org/es/docs/Web/Accessibility | 2026-12-03 | `leído` |
| Protección de datos | La LOPDGDD (Ley Orgánica 3/2018) regula la protección de datos personales y garantiza los derechos digitales en España | https://www.boe.es/buscar/act.php?id=BOE-A-2018-16673 | 2026-12-03 | `leído` |
| Protección de datos | El RGPD (Reglamento UE 2016/679) regula el tratamiento de datos personales y la libre circulación de esos datos en la Unión Europea | https://www.boe.es/buscar/doc.php?id=DOUE-L-2016-80807 | 2026-12-03 | `leído` |

**Lo que saco de aquí para el diseño.** El formato de los modelos será **GLB** (REST-06), cargado con `GLTFLoader`. El color de la carrocería se cambia sobre el material, no con una imagen distinta. Los umbrales de calidad del apartado 9 salen de estas fuentes, no de una estimación propia. Y como la web no guarda datos personales reales (RNF-04), la parte legal se limita a aviso, cookies y privacidad.

## 2. Viabilidad técnica (CE 2b)

Comparo las dos alternativas que el SOTA deja abiertas: montar el visor con **three.js** o contratar **CloudPano**. `<model-viewer>` y Sketchfab no entran en la comparación porque siguen sin comprobar (P7 de [`01b-sota.md`](01b-sota.md)).

| Criterio | Alternativa A: three.js (WebGL) | Alternativa B: CloudPano |
|---|---|---|
| ¿La sé usar o la veo en el ciclo? | No: parto de cero (nivel «nada» en el documento de inicio). Es JavaScript, que sí veo en el módulo 0612 | No: es una herramienta de terceros con panel propio y no se imparte en el ciclo |
| Coste | 0 € (licencia MIT) | 3 recorridos gratis que caducan a los 120 días; después 27 $/mes (PRO) o 33 $/mes (PRO PLUS anual) |
| ¿Cubre mis requisitos? | Sí: RF-03 (vistas, giro y rotación), RF-04 (color) y RF-10 (transición de cámara) | No del todo: hace recorridos y giros 360º sobre fotografías; no consta que cambie el color de la carrocería ni que fije vistas de cámara (RF-04 y RF-03) |
| Principal riesgo | Curva de aprendizaje alta y peso de los modelos (RNF-05) | Cuota mensual, dependencia del proveedor y no cubrir los requisitos 3D propios |

**Decisión y motivo:** **three.js integrado en la web**. Es la única alternativa que cubre RF-03, RF-04 y RF-10 sin cuota, encaja con el módulo 0612 y no ata el proyecto a un servicio externo. Su coste es tiempo de aprendizaje, y eso se ataca con la prueba de viabilidad 3D de diciembre (cargar un GLB, cambiar un material y mover la cámara).

**Segunda decisión pendiente:** la base de datos sigue sin cerrar entre PostgreSQL y MySQL ([`01b-sota.md`](01b-sota.md), apartado 4). No cambia la viabilidad: las dos son SQL, gratuitas y del módulo 0613.

## 3. Partes del proyecto (CE 2c)

| Parte | Qué contiene | Requisitos que cubre |
|---|---|---|
| Interfaz: página principal, catálogo y ficha | HTML5, CSS3 y JavaScript; destacados, listado, filtros, orden y ficha con datos, precio y fotografías | RF-01, RF-02, RF-08, RF-09, RNF-02 |
| Showroom 3D | Canvas con three.js: vistas predefinidas, órbita, rotación automática, cambio de color y puntos de información | RF-03, RF-04, RF-10, RF-11, RNF-03, RNF-05, RNF-07 |
| Favoritos y comparador | Selección en el navegador y tabla comparativa con los mismos campos | RF-05 |
| API REST | Spring Boot con Java 21; catálogo, ficha y solicitudes en JSON | RF-06, RF-07, RNF-08 |
| Base de datos | Tablas de vehículos, colores compatibles y solicitudes (PostgreSQL, decidido el 2026-12-03) | RF-01, RF-02, RF-06, RF-07 |
| Modelos y fotografías | Un GLB por modelo compatible y fotos por vehículo, con autor, licencia y peso anotados | REST-06, RF-02 |
| Aviso legal y privacidad | Páginas de aviso legal, cookies y privacidad, y aviso de demo en el formulario | REST-03, RNF-04 |

**Cómo se conectan:** el navegador carga la interfaz; la interfaz pide los datos a la API; la API lee y escribe en la base de datos; y el showroom descarga el GLB desde el mismo servidor. No hay cuentas de usuario ni servicios de terceros.

## 4. Objetivos y alcance (CE 2d)

Los objetivos son los mismos de [`01-analisis.md`](01-analisis.md) (apartado 4); aquí se repiten con su medida para que el diseño se pueda comprobar contra ellos.

| Objetivo | Cómo se mide |
|---|---|
| OBJ-01 · Consultar y filtrar el catálogo | Pasan las pruebas de RF-01, RF-02, RF-07, RF-08 y RF-09 con datos de prueba |
| OBJ-02 · Explorar el vehículo en 3D | Pasan en el navegador las pruebas de RF-03, RF-04, RF-10 y RF-11 |
| OBJ-03 · Guardar, comparar y contactar | Pasan las pruebas de RF-05 y RF-06 y la solicitud queda almacenada en el servidor |
| OBJ-04 · Cumplir calidad, plazo y normativa | Se verifican RNF-01 a RNF-08 y REST-01 a REST-06; H2 el 21-01-2027 y MVP antes del 31-03-2027 |

| Entra en el proyecto | No entra (y por qué) |
|---|---|
| Catálogo con filtros por marca, modelo, precio, año, kilometraje, combustible y estado, más orden y fichas | Vista inferior del vehículo: fuera del MVP (REST-05) y depende de los modelos disponibles |
| Showroom con cuatro vistas, órbita, rotación automática y transición de cámara | Interior del habitáculo: fuera del MVP (REST-05) |
| Cambio de color de la carrocería en vehículos nuevos y km 0 | Cambio de llantas: fuera del MVP (REST-05) |
| Favoritos, comparador y formulario de solicitud de información | Registro y cuentas de usuario: ningún requisito lo pide y obligaría a tratar datos personales (RNF-04) |
| API REST y base de datos SQL | Datos personales reales y envío de correos reales: el proyecto es una demo (RNF-04) |
| Puntos de información en vehículos de ocasión (deseable) | Venta o pago en línea: no forma parte del encargo del documento de inicio |
| Aviso legal, cookies y privacidad | Analítica de terceros: no se necesita y añade cookies |

## 5. Recursos (CE 2e)

> **Guía.** Todo lo que necesitas: personas, equipos, programas y servicios. Con cantidades.

| Recurso | Tipo (personal / material) | Cantidad | Para qué parte |
|---|---|---|---|
| [RELLENAR] | | | |

## 6. Presupuesto (CE 2f)

> **Guía.** Una fila por cada recurso del apartado 5, aunque cueste 0 €.

| Concepto | Cantidad | Precio por unidad | Total | Enlace del precio, fecha y estado (`leído` / `sin leer`) |
|---|---|---|---|---|
| [RELLENAR] | | | | |
| **Total** | | | **[RELLENAR] €** | |

## 7. Financiación (CE 2g)

> **Guía.** Cuánto dinero hace falta para ponerlo en marcha y de dónde sale.

**Dinero necesario para empezar:** [RELLENAR] €

| Origen del dinero | Cantidad | Condiciones |
|---|---|---|
| [RELLENAR] | | |

## 8. Documentación de diseño (CE 2h)

### 8.1 Contexto: quién usa el sistema y con qué se conecta

```mermaid
flowchart LR
    U["Persona que busca un vehículo<br/>desde el navegador"] -->|"filtra, compara, explora en 3D y pide información"| S["Web del concesionario<br/>HTML, CSS, JavaScript y three.js"]
    S -->|"pide el catálogo y guarda la solicitud"| A["API REST y base de datos"]
    S -.->|"no se conecta"| E["Servicios externos: ninguno<br/>sin cuentas, pagos ni analítica de terceros"]
```

**Cómo leerlo:** hay una sola persona usuaria y no hay registro. El navegador ejecuta el catálogo y el showroom; la web pide los datos a su propia API, que guarda la solicitud en la base de datos. Los modelos GLB y las fotografías se descargan del mismo servidor, así que no hay ningún servicio externo conectado.

### 8.2 Partes de la aplicación, datos e interfaz

#### 8.2.1 Partes de la aplicación

```mermaid
flowchart LR
    U["[Persona que lo usa]"] --> W["[Parte web: tecnología]"]
    W --> S["[Servidor: tecnología]"]
    S --> B[("[Base de datos]")]
```

**Cómo leerlo:** [RELLENAR: 1 o 2 frases]

#### 8.2.2 Datos

```mermaid
erDiagram
    ENTIDAD_A ||--o{ ENTIDAD_B : "tiene"
    ENTIDAD_A {
        int id
        string nombre
    }
    ENTIDAD_B {
        int id
        date fecha
    }
```

**Cómo leerlo:** [RELLENAR]

#### 8.2.3 Interfaz

| Pantalla | Quién la usa | Qué se ve y qué se puede hacer | Requisitos |
|---|---|---|---|
| [RELLENAR] | | | |

```mermaid
flowchart LR
    P1["[Pantalla 1]"] -->|"[botón o acción]"| P2["[Pantalla 2]"]
```

**Cómo leerlo:** [RELLENAR]

## 9. Calidad a controlar (CE 2i)

> **Guía.** Tres aspectos o más. El umbral es el mínimo que aceptas.

| Aspecto | Umbral | Cómo lo voy a medir |
|---|---|---|
| Accesibilidad | [RELLENAR] | |
| Rendimiento | [RELLENAR] | |
| Seguridad | [RELLENAR] | |