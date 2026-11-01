# Estructura de Capas del Negocio

Árbol de capacidades de la plataforma. Cada carpeta `N-Capa` contiene sus subcapas; cada subcapa es una escalera de madurez N0–N6 (N1–N4 con contenido del `DesordenadoCapas.md`; N0/N5/N6 por desarrollar).

> Entrada general de la guía (visión, objetivos y ruta): [`../README.md`](02-producto-guia-de-construccion).
>
> Casillas: `- [x]` hecho en el producto (con la nota _hecho: dónde_), `- [ ]`
> pendiente. Lo marcado _(objetivo 2026)_ son los objetivos nuevos.

> **Todo tiene API, MCP y webhooks.** Cada subcapa trae, antes de su escalera,
> una sección **🔌 Superficie de integración** (recursos REST, eventos,
> herramientas MCP y sistemas externos) con sus propias casillas. Esas casillas
> se cuentan aparte (columna *Integración*) y no mueven el porcentaje de
> funcionalidades. Reglas: [`../integracion-api-mcp-webhooks.md`](07-integraciones-api-mcp-webhooks).

## Progreso

<!-- progreso:inicio -->
| Capa | Nombre | Nivel N1 (lo básico) | Todas las funcionalidades | Integración (API · MCP · Webhooks) | |
| --- | --- | --- | --- | --- | --- |
| I | [FUNDACIÓN, NÚCLEO E INFRAESTRUCTURA](04-modulos-capas-I-Fundacion-Nucleo-e-Infraestructura) | 27/34 · 79 % | 36/276 · 13 % | 0/47 · 0 % | `█░░░░░░░░░` |
| II | [VISIBILIDAD, CAPTACIÓN Y PRESENCIA DIGITAL](04-modulos-capas-II-Visibilidad-Captacion-y-Presencia-Digital) | 11/26 · 42 % | 15/277 · 5 % | 0/42 · 0 % | `█░░░░░░░░░` |
| III | [ATENCIÓN Y COMUNICACIÓN](04-modulos-capas-III-Atencion-y-Comunicacion) | 2/9 · 22 % | 2/154 · 1 % | 0/30 · 0 % | `░░░░░░░░░░` |
| IV | [GESTIÓN COMERCIAL Y RELACIÓN CON CLIENTES](04-modulos-capas-IV-Gestion-Comercial-y-Relacion-con-Clientes) | 5/19 · 26 % | 5/172 · 3 % | 0/30 · 0 % | `░░░░░░░░░░` |
| V | [VENTAS DIGITALES, COMERCIO Y PAGOS](04-modulos-capas-V-Ventas-Digitales-Comercio-y-Pagos) | 11/29 · 38 % | 24/290 · 8 % | 0/48 · 0 % | `█░░░░░░░░░` |
| VI | [OPERACIÓN, PRODUCTIVIDAD Y LOGÍSTICA](04-modulos-capas-VI-Operacion-Productividad-y-Logistica) | 13/36 · 36 % | 18/386 · 5 % | 0/54 · 0 % | `░░░░░░░░░░` |
| VII | [CAJA MENOR, FINANZAS OPERATIVAS Y CONTABILIDAD](04-modulos-capas-VII-Caja-Menor-Finanzas-Operativas-y-Contabilidad) | 19/31 · 61 % | 29/319 · 9 % | 0/48 · 0 % | `█░░░░░░░░░` |
| VIII | [TALENTO HUMANO Y ADMINISTRACIÓN DEL EQUIPO](04-modulos-capas-VIII-Talento-Humano-y-Administracion-del-Equipo) | 0/23 · 0 % | 0/299 · 0 % | 0/48 · 0 % | `░░░░░░░░░░` |
| IX | [INTELIGENCIA DE NEGOCIO, ANALÍTICA E IA](04-modulos-capas-IX-Inteligencia-de-Negocio-Analitica-e-IA) | 9/26 · 35 % | 9/232 · 4 % | 0/35 · 0 % | `░░░░░░░░░░` |
| X | [PLATAFORMA SAAS, GOBERNANZA Y ESCALABILIDAD](04-modulos-capas-X-Plataforma-SaaS-Gobernanza-y-Escalabilidad) | 11/18 · 61 % | 21/205 · 10 % | 0/30 · 0 % | `█░░░░░░░░░` |
| XI | [ESPECIALIZACIÓN POR VERTICAL](04-modulos-capas-XI-Especializacion-por-Vertical) | 0/0 · — | 0/0 · — | 0/6 · 0 % | `` |
| | **Total** | **108/251 · 43 %** | **159/2610 · 6 %** | **0/418 · 0 %** | |

_Generado con `node scripts/capas-progreso.mjs --write`. La capa XI (construcción) usa pestañas en lugar de casillas: su estado está en su README. «Integración» cuenta las casillas de la superficie API · MCP · Webhooks de cada subcapa (no suman al porcentaje de funcionalidades)._
<!-- progreso:fin -->

> Reorganización por responsabilidad (Core, compartidas, funciones, contratos), checklists de GYM y RESTAURANTE y decisiones pendientes: [`../arquitectura-v2/`](https://github.com/NexusThrive/nexus-thrive/blob/main/docs/internal/historico/arquitectura-v2/README.md).

## Capas

- [I. FUNDACIÓN, NÚCLEO E INFRAESTRUCTURA](04-modulos-capas-I-Fundacion-Nucleo-e-Infraestructura) — 8 subcapas
- [II. VISIBILIDAD, CAPTACIÓN Y PRESENCIA DIGITAL](04-modulos-capas-II-Visibilidad-Captacion-y-Presencia-Digital) — 7 subcapas
- [III. ATENCIÓN Y COMUNICACIÓN](04-modulos-capas-III-Atencion-y-Comunicacion) — 5 subcapas
- [IV. GESTIÓN COMERCIAL Y RELACIÓN CON CLIENTES](04-modulos-capas-IV-Gestion-Comercial-y-Relacion-con-Clientes) — 5 subcapas
- [V. VENTAS DIGITALES, COMERCIO Y PAGOS](04-modulos-capas-V-Ventas-Digitales-Comercio-y-Pagos) — 8 subcapas
- [VI. OPERACIÓN, PRODUCTIVIDAD Y LOGÍSTICA](04-modulos-capas-VI-Operacion-Productividad-y-Logistica) — 9 subcapas
- [VII. CAJA MENOR, FINANZAS OPERATIVAS Y CONTABILIDAD](04-modulos-capas-VII-Caja-Menor-Finanzas-Operativas-y-Contabilidad) — 8 subcapas
- [VIII. TALENTO HUMANO Y ADMINISTRACIÓN DEL EQUIPO](04-modulos-capas-VIII-Talento-Humano-y-Administracion-del-Equipo) — 8 subcapas
- [IX. INTELIGENCIA DE NEGOCIO, ANALÍTICA E IA](04-modulos-capas-IX-Inteligencia-de-Negocio-Analitica-e-IA) — 6 subcapas
- [X. PLATAFORMA SAAS, GOBERNANZA Y ESCALABILIDAD](04-modulos-capas-X-Plataforma-SaaS-Gobernanza-y-Escalabilidad) — 5 subcapas
- [XI. ESPECIALIZACIÓN POR VERTICAL](04-modulos-capas-XI-Especializacion-por-Vertical) — 1 subcapas

## Fuente

- [`fuentes/DesordenadoCapas.md`](https://github.com/NexusThrive/nexus-thrive/blob/main/docs/internal/fuentes/DesordenadoCapas.md) — contenido fuente (niveles N1–N4).
- [`fuentes/EstructuraCapasImplementacion.md`](https://github.com/NexusThrive/nexus-thrive/blob/main/docs/internal/fuentes/EstructuraCapasImplementacion.md) — nombres de capas, subcapas y escalera N0–N6.


---
<sub>Esta página se genera desde [`docs/wiki/04-modulos/capas/README.md`](https://github.com/NexusThrive/nexus-thrive/blob/main/docs/wiki/04-modulos/capas/README.md). **No la edites en la Wiki de GitHub**: abre un cambio en el repositorio.</sub>
