# Tab 1 — Ficha, Cliente & Encabezado

> Identifica las **partes** de la operación, la **ubicación** de la obra, los **roles de obra** y los **datos del emisor**. Es el encabezado de todos los documentos que genera la obra.

## Capas de este tab

| Capa | Nombre | Estado |
| --- | --- | --- |
| **I** | [Cliente & Receptor](04-modulos-capas-XI-Especializacion-por-Vertical-00-Construccion-Presupuesto-y-Control-de-Obra-01-Tab1-Ficha-y-Cliente-I-Cliente-y-Receptor) | borrador · con Entidades & Campos |
| II | _por definir_ (inferido: Ubicación/Sitio) | pendiente |
| IV | _por definir_ (inferido: Roles de obra / Equipo) | pendiente |
| XIII | Datos de la Constructora (emisor) | pendiente |

## Contenido del tab (baseline N1)

- **Cliente & Receptor:** vinculación al tercero del CRM (`Customer`), NIT/cédula, ubicación de la obra e interventoría.
- **Datos de la Constructora:** nombre comercial, NIT, logo institucional, profesional elaborador (Ing./Arq. con matrícula) → capa XIII.
- **Roles de Obra:** asignación del Líder de Proyecto / Residente → capa IV.

## Notas

- Capas II, IV y XIII están **inferidas**; falta confirmar su nombre y alcance con el arquitecto.
- Toda la capa I es **contextual**: enlaza al maestro del CRM sin duplicarlo.


---
<sub>Esta página se genera desde [`docs/wiki/04-modulos/capas/XI-Especializacion-por-Vertical/00-Construccion-Presupuesto-y-Control-de-Obra/01-Tab1-Ficha-y-Cliente/README.md`](https://github.com/NexusThrive/nexus-thrive/blob/main/docs/wiki/04-modulos/capas/XI-Especializacion-por-Vertical/00-Construccion-Presupuesto-y-Control-de-Obra/01-Tab1-Ficha-y-Cliente/README.md). **No la edites en la Wiki de GitHub**: abre un cambio en el repositorio.</sub>
