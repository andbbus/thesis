# Congo and Conflict: mineral prices, conflict and displacement in Eastern DRC

Master's thesis in development economics, University of Göttingen (in progress, 2026).

## Question

Do international mineral prices drive conflict and forced displacement in Eastern DR Congo
(Nord-Kivu, Sud-Kivu, Ituri, Tanganyika, Maniema), and through which channel?

The price-exposure literature usually conflates two mechanisms that predict opposite signs.
The thesis separates them:

- **Rapacity.** For *lootable* minerals such as gold, higher prices raise contestable rents and
  so increase conflict.
- **Opportunity cost.** For *labour-intensive* minerals, higher prices raise wages in artisanal
  mining and so reduce conflict.

The framework extends Dube & Vargas (2013).

## Empirical approach

- Dyadic gravity model of monthly internally displaced person (IDP) flows between health zones,
  estimated by PPML with high-dimensional fixed effects (`fixest`) and Conley spatial standard
  errors.
- Exposure to world prices through each zone's endowment of artisanal mining sites.
- Mechanism checks: artisanal casual wages against mineral prices, and the trade chain from
  mine to selling point to final destination.

## Data

OCHA displacement registers (rebuilt into a health-zone panel), ACLED conflict events, IPIS
artisanal mining sites and selling points, FEWS NET wages, WorldPop, GADM health zones, SPEI
drought indices and international commodity prices.

## Status

Analysis and manuscript are in progress. Code is released after submission; several of the
source datasets are licensed and cannot be redistributed here.

Builds on the seminar paper *Conflict and displacement in Eastern DRC: from "conflict minerals"
to "displacement minerals"?*
