# 01b · Estado del arte (SOTA) de mi proyecto

## 1. Problema y preguntas de búsqueda (CE 1c)

**Problema:** Un concesionario multimarca necesita mostrar sus vehículos (nuevos, km 0 y de ocasión) en tres dimensiones y permitir explorarlos a distancia. En las páginas de los portales de anuncios revisadas, la presentación se apoya sobre todo en fotografías planas y esa exploración no aparece como función estándar (pendiente de comprobar si algunos anuncios incluyen vídeo o vista 360º).

Búsqueda hecha con buscadores web (DuckDuckGo y Google) y navegación directa de las webs oficiales de cada solución, el 13-11-2026. No se han usado tiendas de aplicaciones ni repositorios de proyectos en esta primera fase.

| # | Pregunta | Dónde busqué | Fecha |
|---|---|---|---|
| P1 | ¿Qué soluciones digitales existen ya para buscar, ver y comprar vehículos a distancia? | Buscador web y webs oficiales de los portales de anuncios: coches.net, AutoScout24 y Wallapop | 2026-11-13 |
| P2 | ¿Cómo ganan dinero esas soluciones (publicación gratuita, packs, servicios opcionales de pago)? | Condiciones de uso y páginas de venta o ayuda de los portales; página de precios de CloudPano | 2026-11-13 |
| P3 | ¿Qué tecnologías usan para el 3D y los recorridos 360º? | threejs.org (ejemplo de carrocería), GitHub (licencia del proyecto), mhp.com (configurador de CUPRA) y cloudpano.com | 2026-11-13 |
| P4 | ¿Qué tamaño tiene el mercado español de vehículos de ocasión? | Notas de prensa de Faconauto (faconauto.com) y nota de prensa de Wallapop | 2026-11-13 |
| P5 | ¿Qué propone la alternativa no digital (revisión física y papeleo) a la hora de comprar un coche de ocasión? | Guía «Comprar coche de segunda mano» de la OCU | 2026-11-13 |

**Preguntas pendientes.** P6: ¿qué concesionarios online de ocasión ofrecen ya vistas 360º o 3D en sus fichas? (Sevencars revisado el 2026-11-26: en sus fichas no las ofrece; quedan Flexicar, Clicars y AutoHero). P7: ¿qué componentes 3D ya hechos existen y qué limitan frente a three.js? (documentación de `<model-viewer>` y de Sketchfab, todavía por determinar).

## 2. Soluciones existentes (CE 1a, 1c, 2a)

| Solución | Para quién | Qué hace | Modelo de precio | Enlace y fecha de acceso | Estado (`leído` / `sin leer`) |
|---|---|---|---|---|---|
| **coches.net** (Adevinta Motor S.L.U.) | Particulares y profesionales en España | Portal de anuncios de vehículos: búsqueda con criterios de clasificación, fichas y publicación de anuncios; publica además en otros portales del grupo | Publicación gratuita con carácter general y «Anuncios gratis» para particulares; servicios de pago para destacar y «Pack Segundamano» para publicar en otros portales | https://www.coches.net/condiciones-de-uso/ (2026-11-13) | `leído` |
| **AutoScout24** (Sumauto S.L.) | Particulares y profesionales, España y Europa | Portal internacional de anuncios de compra y venta de vehículos, con publicación del anuncio y servicios opcionales | Publicación gratuita («Vende tu coche gratis») y servicios de pago opcionales, como el pago seguro (SafeTrade) | https://www.autoscout24.es/vender-coche/ (2026-11-13) | `leído` |
| **Wallapop** | Particulares (venta entre particulares), categoría Motor | Marketplace generalista con anuncios de coches, mensajería con el anunciante y servicios de valor añadido | Publicación gratuita; servicios opcionales de pago, como la Protección Mecánica (pago único del vendedor, prestación de hasta 3.000 € durante 3 meses) | https://about.wallapop.com/los-3-aspectos-a-revisar-antes-de-comprar-un-coche-de-segunda-mano-segun-wallapop y https://ayuda.wallapop.com/hc/es-es/articles/48825530260753-Protecci%C3%B3n-Mec%C3%A1nica-para-venta-de-coches-de-particulares (2026-11-13) | `leído` |
| **Configurador de vehículo de CUPRA desarrollado por MHP** | Fabricante (CUPRA) y su red comercial | Configurador de vehículo en 3D en la nube, «selectable with just one click»; MHP asesora, desarrolla y opera la plataforma 3D y en la nube | No es un producto público: prestación de servicios B2B (consultoría, desarrollo y operación de plataforma) | https://www.mhp.com/en/insights/newsroom/news-detail/view/digital-vehicle-selection-at-cupra-with-just-one-click (2026-11-13) | `leído` |
| **CloudPano** | Concesionarios y profesionales que quieren recorrer un vehículo o un inmueble en 360º | Software en la nube de recorridos 360º y «spins» (giros) de vehículo, con embebido en la web y creación desde el móvil | Freemium: 3 recorridos gratis que caducan a los 120 días; plan PRO 27 $/mes; plan PRO PLUS 33 $/mes facturado anualmente | https://www.cloudpano.com/learn/cloudpano-pricing (2026-11-13) | `leído` |
| **three.js**, ejemplo `webgl_materials_car` | Desarrolladores web | Biblioteca JavaScript de gráficos 3D en el navegador con WebGL; el ejemplo «car materials» pinta la carrocería de un Ferrari 458 Italia sobre su modelo (autor: vicent091036) | Gratuita y de código abierto (licencia MIT) | https://threejs.org/examples/webgl_materials_car.html y https://raw.githubusercontent.com/mrdoob/three.js/dev/LICENSE (2026-11-13) | `leído` |
| **Guía de compra de coche de segunda mano de la OCU** (alternativa no digital) | Consumidores particulares | Proceso físico de compra: revisión del coche y prueba en carretera, contratación de una revisión profesional, revisión de papeles y negociación del precio con guías de valores; sin plataforma ni visualización 3D | Servicio de la OCU (contenido generalmente para socios); el proceso descrito no exige coste de plataforma | https://www.ocu.org/coches/coches/informe/comprar-coche-segunda-mano (2026-11-13) | `leído` |
| **Sevencars** | Particulares que buscan coche de ocasión | Concesionario online de ocasión con catálogo y ficha de cada vehículo; en las fichas revisadas no hay vista 360º ni 3D | sin comprobar | https://www.sevencars.es/ (2026-11-26) | `leído` |

**Pendiente de comprobar (aún no son soluciones revisadas).** P6: revisado Sevencars el 2026-11-26; en sus fichas no hay vistas 360º ni 3D, y quedan por revisar Flexicar, Clicars y AutoHero. P7: qué control de cámara, transiciones y materiales permiten `<model-viewer>` y Sketchfab.

## 3. Modelos de negocio (CE 1d, 1e)

**Patrones que se repiten.** Todos salen de lo documentado en el apartado 2.

| Patrón | Soluciones que lo usan | Ventaja | Riesgo |
|---|---|---|---|
| Publicación gratuita con servicios de pago | coches.net, AutoScout24, Wallapop | Publicar no cuesta nada y los ingresos llegan de quien quiere destacar | El anunciante compite con miles de anuncios y paga para que le vean |
| *Freemium* con suscripción | CloudPano | Se prueba el producto gratis y se cobra a quien lo usa de forma continua | El coste se repite cada mes y el cliente lo compara con alternativas gratuitas |
| Servicio a medida (B2B) | CUPRA con MHP | Ingresos altos por proyecto y control total del resultado | Depende de pocos clientes y hay que desarrollar cada encargo |
| Venta directa del vehículo | Sevencars | El ingreso viene de la operación de compraventa, no de la publicidad | Exige stock, financiación y garantías; la web es solo el escaparate |
| Código abierto | three.js (licencia MIT) | Uso y modificación gratuitos | No genera ingresos por sí mismo: alguien tiene que integrarlo |
| Contenido para socios | OCU | Ingreso estable y contenido con autoridad | Compite con el contenido gratuito de otros medios |

No se ha documentado ningún caso de **comisión por operación** ni de **publicidad** entre las soluciones revisadas; si aparece en H2, se añadirá a la tabla.

**Los tres casos.**

- **coches.net.** Portal de anuncios con publicación gratuita con carácter general. Los ingresos vienen de los servicios de pago para destacar anuncios y del «Pack Segundamano», que publica en otros portales del grupo. Su fuerza es la audiencia; su coste, mantener el portal y el tráfico, que no se detalla en la fuente.
- **CloudPano.** Software de recorridos 360º en la nube con modelo *freemium*: 3 recorridos gratis que caducan a los 120 días, plan PRO de 27 $/mes y plan PRO PLUS de 33 $/mes facturado anualmente. Cobra por uso continuado, no por vehículo, y el cliente no posee el software.
- **Sevencars.** Concesionario online de ocasión: el ingreso es la venta del vehículo de su catálogo, no una cuota ni un anuncio. En las fichas revisadas no ofrece 360º ni 3D. Su **modelo de precio no se ha comprobado** (`sin comprobar` en el apartado 2), así que no se afirma nada sobre márgenes ni financiación.

**El modelo de mi proyecto.** No es un negocio: es un **encargo simulado** para un concesionario multimarca, sin cobro y con **coste de software 0 €** (three.js es MIT). Frente a contratar CloudPano, **ahorra la cuota mensual** y no depende de una herramienta de terceros; frente a publicar en un portal, **ahorra los servicios de pago** y controla el catálogo, los filtros y el visor, aunque **pierde la audiencia** de millones de anuncios que tienen los portales. Lo que no ahorra es tiempo: el desarrollo del catálogo, la API y el showroom corre a cargo del proyecto.

## 4. Herramientas y tecnologías (CE 2a, 2b)

**Cómo leer la tabla.** La madurez y la curva de aprendizaje son una valoración propia; el coste se mide contra la restricción REST-04 (0 €).

| Decisión | Opción | Madurez | Licencia | Coste | Curva de aprendizaje | Encaje con el ciclo | Elegida |
|---|---|---|---|---|---|---|---|
| Framework del servidor | Spring Boot con Java 21 | alta | código abierto | 0 € | media: ya se ha usado algo | directo (módulo 0613) | **sí** |
| Framework del servidor | Node.js con Express | alta | código abierto | 0 € | media | no cubre el Java del ciclo | no |
| Framework del servidor | Django (Python) | alta | código abierto | 0 € | media | no cubre el Java del ciclo | no |
| Base de datos | PostgreSQL | alta | código abierto | 0 € | baja: SQL ya se domina | directo (módulo 0613) | **pendiente** |
| Base de datos | MySQL | alta | código abierto | 0 € | baja: SQL ya se domina | directo (módulo 0613) | **pendiente** |
| Base de datos | H2 | media | código abierto | 0 € | baja | solo pruebas, no producción | no |
| Visor 3D | three.js | alta | MIT (apartado 2) | 0 € | alta: se parte de cero | módulo 0612 | **sí** |
| Visor 3D | `<model-viewer>` | alta | por comprobar | 0 € | baja | por comprobar (P7) | no |
| Visor 3D | Sketchfab embebido | alta | por comprobar | plan gratuito y de pago | baja | por comprobar (P7) | no |
| Despliegue | Servicio en la nube con plan gratuito | media | por comprobar | 0 € si el plan sigue siendo gratuito | media | módulo 0614 | pendiente |
| Despliegue | Servidor propio o VPS | alta | — | coste mensual | media | módulo 0614 | no |
| Autenticación | Sin cuentas de usuario | — | — | 0 € | — | ningún requisito pide registro | **sí** |
| Autenticación | Registro con correo y contraseña | — | — | 0 € | media | obligaría a tratar datos personales (RNF-04) | no |

**Pendiente.** La base de datos sigue sin decidir entre PostgreSQL y MySQL, y el despliegue espera al tutor (módulo 0614).

Cada decisión importante se registrará en `decisiones/`. Esa carpeta **todavía no existe**: se creará al cerrar la base de datos y el despliegue.

## 5. Hueco y diferenciación (CE 1e)

Los portales de anuncios (coches.net, AutoScout24 y Wallapop) reúnen millones de anuncios, pero en las páginas revisadas la compra se apoya en fotografías planas, sin vistas ni personalización antes de contactar. Mi proyecto aporta un catálogo multimarca (nuevos, km 0 y ocasión) con filtros, comparador y un showroom 3D con vistas, giro, rotación y cambio de color en nuevos y km 0, sin coste de licencias de software (three.js es MIT). Para comprar con garantía, historial verificado y servicios como la Protección Mecánica, los grandes portales son mejores que este encargo simulado. Y un modelo 3D genérico no refleja el estado real de un coche de ocasión: ayuda a preseleccionar, no sustituye la revisión física.

## 6. Decisiones derivadas (CE 1e, 1f, 2b)

- **Tipo de proyecto elegido:** desarrollo de una **aplicación web a medida** (apartado 3 de [`01-analisis.md`](01-analisis.md)). El estudio confirma que las soluciones existentes cubren la visualización o el catálogo, pero no las dos cosas en un mismo producto para un concesionario multimarca.
- **Requisitos que salen del estudio:** RF-03, RF-04, RF-10 y RF-11 (showroom 3D: vistas, color, transiciones y puntos de información); RF-01 y RF-08 (búsqueda, filtros y orden, frente a los portales); RF-07 (API REST que sirve el catálogo); RNF-01, RNF-05, RNF-06 y RNF-07 (carga de los modelos, rendimiento, accesibilidad y alternativa sin WebGL); REST-06 (licencia de los modelos 3D).
- **Decisiones técnicas:** Spring Boot con Java 21 y three.js, ya elegidas; la base de datos sigue **pendiente** (apartado 4). Los ficheros de `decisiones/` **aún no existen**: se crearán al cerrar cada decisión.

## 7. Fuentes y calidad (CE 2a)

| # | Fuente (enlace) | Tipo | Fecha de acceso | Fiabilidad (alta / media / baja) y por qué |
|---|---|---|---|---|
| F1 | Faconauto y GANVAM, nota del 06-10-2026 (https://www.faconauto.com/notas-de-prensa/los-turismos-de-ocasion-superan-16-millones-de-unidades-hasta-septiembre-un-26-mas) | Nota de prensa sectorial | 2026-11-13 | alta: patronal del sector con datos de cierre del periodo |
| F2 | Faconauto y GANVAM, nota del 08-01-2026 (https://www.faconauto.com/notas-de-prensa/el-mercado-de-turismos-de-segunda-mano-cumple-las-previsiones-y-cierra-2025-superando-los-22-millones-de-unidades) | Nota de prensa sectorial | 2026-11-13 | alta: misma patronal, dato anual de 2025 |
| F3 | Ley 37/1992, del IVA (https://www.boe.es/buscar/act.php?id=BOE-A-1992-28740) | Normativa oficial (BOE) | 2026-11-23 | alta: texto consolidado del BOE |
| F4 | Informe de situación de los concesionarios, Faconauto/ASTAVE, diciembre de 2015 (http://www.astave.org/ftp/20170710015152_informe-situacio--769-n-concesionarios-automocio--769-n-diciembre-2015.pdf) | Informe sectorial | 2026-11-13 | media: fuente sectorial, pero con datos de 2015 |
| F5 | OCU, «Comprar coche de segunda mano» (https://www.ocu.org/coches/coches/informe/comprar-coche-segunda-mano) | Organización de consumidores | 2026-11-13 | media: parte del contenido es para socios |
| F6 | CloudPano, página de precios (https://www.cloudpano.com/learn/cloudpano-pricing) | Web comercial | 2026-11-13 | media: precio declarado por la propia empresa y puede cambiar |
| F7 | three.js, fichero de licencia en GitHub (https://raw.githubusercontent.com/mrdoob/three.js/dev/LICENSE) | Repositorio oficial | 2026-11-13 | alta: es el propio texto de la licencia |
| F8 | Wallapop, nota de prensa del 18-06-2026 (https://about.wallapop.com/los-3-aspectos-a-revisar-antes-de-comprar-un-coche-de-segunda-mano-segun-wallapop) | Nota de prensa de la empresa | 2026-11-13 | baja: cifras declaradas por la propia empresa, no auditadas |

El estado (`leído` / `sin leer`) de cada fuente figura en el apartado 2 de este documento y en `01-analisis.md`.

## 8. Límites

- **Sevencars:** solo se revisaron fichas de vehículos, no el resto de la web; su modelo de precio figura como `sin comprobar`.
- **Concesionarios online (P6):** faltan por revisar Flexicar, Clicars y AutoHero.
- **Componentes 3D (P7):** no se han comparado `<model-viewer>` ni Sketchfab; sus filas del apartado 4 quedan «por comprobar».
- **Cifras de Wallapop:** las declara la propia empresa; no están auditadas.
- **Informe de Faconauto/ASTAVE:** es de 2015; se usa por la definición y los puestos, no por sus cifras.
- **Demanda de visualización 3D:** sigue siendo una hipótesis; los datos de mercado no la demuestran.
- **Licencias:** solo se ha comprobado la de three.js (MIT); Spring Boot, PostgreSQL, MySQL y el servicio de despliegue están sin comprobar.
- **Convenio colectivo y artículos de consumo y marcas:** pendientes (apartado 5 de [`01-analisis.md`](01-analisis.md)).
- **Tabla de patrones:** las ventajas y los riesgos son análisis propio, no datos de las fuentes.
- **Calendario:** las fechas del guion son provisionales hasta que el centro apruebe el calendario.

---

## Criterios de evaluación que alimenta este documento (texto literal)

- **1a)** Se han clasificado las empresas del sector por sus características organizativas y el tipo de producto o servicio que ofrecen.
- **1c)** Se han identificado las necesidades más demandadas a las empresas.
- **1d)** Se han valorado las oportunidades de negocio previsibles en el sector.
- **1e)** Se ha identificado el tipo de proyecto requerido para dar respuesta a las demandas previstas.
- **1f)** Se han determinado las características específicas requeridas al proyecto.
- **2a)** Se ha recopilado información relativa a los aspectos que van a ser tratados en el proyecto.
- **2b)** Se ha realizado el estudio de viabilidad técnica del mismo.

> El SOTA **no añade criterios de evaluación**: reúne en un solo sitio lo que 1a-1f y 2a-2b ya piden. La evaluación sigue las listas de cotejo de H1 y H2.
