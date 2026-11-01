# Tab 2 — Presupuestador APU & AIU

> Capa **III**: biblioteca APU con fotos, capítulos, cantidades, AIU/IVA y **snapshots inmutables**.

## Capas de este tab

| Capa | Nombre | Estado |
| --- | --- | --- |
| **III** | Presupuesto, APU & AIU | ✅ N1 implementado (ver README de XI.00) |

## Baseline N1 (a detallar en el brief de capa III)

- Biblioteca APU con fotos: insumos (materiales, mano de obra, equipos, transporte) con imágenes.
- Estructura por capítulos e ítems: actividades con rendimientos y cantidades.
- Cálculo de AIU & IVA legal en `BigInt`.
- Snapshots inmutables: fotografía congelada de la receta al aprobar.

## Reutiliza

- Modelos Prisma existentes: `ApuItem`, `ApuActivity`, `ApuActivityComposition`, `Quote`, `QuoteItem` (`apuSnapshot`, `adminPercent`/`imprevPercent`/`utilPercent`/`taxPercent`).
- Módulo `app/[tenant]/(app)/quotes` (builder, items-bank, activity-catalog, explosion, import, print).


---
<sub>Esta página se genera desde [`docs/wiki/04-modulos/capas/XI-Especializacion-por-Vertical/00-Construccion-Presupuesto-y-Control-de-Obra/02-Tab2-Presupuestador/README.md`](https://github.com/NexusThrive/nexus-thrive/blob/main/docs/wiki/04-modulos/capas/XI-Especializacion-por-Vertical/00-Construccion-Presupuesto-y-Control-de-Obra/02-Tab2-Presupuestador/README.md). **No la edites en la Wiki de GitHub**: abre un cambio en el repositorio.</sub>
