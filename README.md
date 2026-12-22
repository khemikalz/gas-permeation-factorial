# Gas permeation: a 2³ factorial study of nitrogen enrichment from air

A full factorial experiment on a bench-scale hollow-fiber membrane unit, to find the
operating point that holds the non-permeate at 5 mol% O₂ at the lowest possible stage cut.

CHE 06403, Unit Operations Experimental Design and Analysis, Rowan University, Fall 2026.
Instructor: Dr. Gerard Capellades.

> Lab partner: Darek Staniszewski. The factorial design and analysis in this repository
> are my own work. The course report itself is not here; see *What is not here* below.

---

## The question

Membranes already supply most on-site nitrogen below 99.5 % purity, because they beat
cryogenic distillation and pressure swing adsorption on energy at that purity. The design
question is not whether the membrane works but where to run it: purity and recovery pull
against each other through the stage cut, θ, the fraction of feed that leaves as permeate.
Push pressure up and the non-permeate gets purer, but more of the feed is thrown away as
permeate.

So the target is two-sided: **reach 5 mol% O₂ in the non-permeate at the lowest stage cut.**

## The design

A 2³ full factorial with centre points:

| Factor | Low | Centre | High |
|---|---|---|---|
| **A** Feed pressure, large module | 25 psig | 27.5 psig | 30 psig |
| **A** Feed pressure, small modules | 50 psig | 55 psig | 60 psig |
| **B** Total flow | 8.2 SLM | 9.1 SLM | 10 SLM |
| **C** Module configuration | two small, 2.7 m² each in parallel (5.4 m² total) | — | one large, 13 m² |

22 observations in total. Instrumentation: Sierra Top-Trak 0–10 SLM flow meters, a 0–160
psi gauge with 2 psi divisions, Vernier O₂ sensors. Each run settled about 180 s and the
last 15 s were averaged. O₂ analysers were calibrated twice against room air. Room
temperature about 22 °C, permeate at atmospheric pressure. Small modules were run before
the large one, because the minimum attainable total flow rises with feed pressure.

## The result

**Flow rate matters more than pressure, and they fight each other.**

| Effect on O₂ in the non-permeate (mol%) | Value |
|---|---|
| **B** total flow | **+2.543** |
| **A** feed pressure | **−1.817** |
| **AB** pressure × flow | **−0.883** |
| BC flow × module | −0.422 |
| C module configuration | −0.378 |
| AC | +0.135 |
| ABC | −0.169 |

Pooled standard deviation 0.2565 on 12 degrees of freedom, t = 2.1788, so the minimum
significant factorial effect is **MSFE = 0.3952**. A, B and AB clear it comfortably. The
module effect, −0.378, sits just *below* it, which is the interesting part: doubling the
membrane area from 5.4 m² to 13 m² does not reliably change the outlet composition once
pressure and flow are set. Area is not the lever.

Curvature was not significant for either configuration: 0.1311 against an MSCE of 0.544
for the large module, 0.2813 against 0.4045 for the small pair. A first-order model with
one interaction is adequate over this region.

### Coded models

```
Large module:  O2 = 2.884 − 0.976·A + 1.483·B − 0.357·AB
Small modules: O2 = 2.506 − 0.841·A + 1.061·B − 0.526·AB
```

### Where the 5 mol% target is met

| Configuration | Pressure | Flow | Stage cut |
|---|---|---|---|
| Large, 13 m² | 25 psig | 9.7 SLM | 0.65 |
| Small pair, 5.4 m² | ~50 psig | 10 SLM | 0.60 |

The small pair reaches the target at the lower stage cut, so it wastes less feed. The
measured replicate mean at 50 psig and 10 SLM was 4.93 ± 0.35 mol% O₂, which straddles the
5 mol% line, so the recommendation in the report is to confirm it rather than to treat it
as settled.

### Stage cut responds in the opposite direction

| Effect on stage cut | Value |
|---|---|
| **B** total flow | **−0.098** |
| **A** feed pressure | **+0.079** |
| **C** module | **−0.056** |
| AB | +0.030 |

MSFE = 0.0134, so A, B and C are all significant here. Pressure raises the stage cut while
lowering the O₂, which is the trade-off stated numerically: every bit of purity bought
with pressure is paid for in lost product.

## Method

The analysis follows the course's Yates sign-table procedure. For each column of the sign
table, D = S⁺ − S⁻ and the effect E = D / m, with m the number of plus signs. The coded
model is y = k₁ + k₂A + k₃B + …, with k₁ the mean of the corners and kᵢ = Eᵢ/2. Two
thresholds decide significance:

```
MSFE = t · s · sqrt( 2 / (m·k) )
MSCE = t · s · sqrt( 1/(m·k) + 1/c )
```

An effect above MSFE is real; curvature above MSCE means the linear model is inadequate.
t is the two-tailed Student value at 95 %.

The 10 SLM corners are replicate means from runs previously performed in this lab
(n = 3 each); the 8.2 SLM corners are single runs. The pooled standard deviation reflects
that mixture, and the 12 degrees of freedom come from the replicated points.

## Figures

| | |
|---|---|
| `01-pareto-effects.png` | Pareto charts of the effects on O₂ and on stage cut, against their MSFE lines |
| `02-interaction-plots.png` | Pressure × flow interaction, large and small configurations |
| `03-operating-lines.png` | Operating lines against the 5 mol% target |
| `04-oxygen-vs-stage-cut.png` | The trade-off, O₂ in the non-permeate against stage cut |

## What is not here

- **The course report.** It carries two names and was submitted for a grade, so it is not
  mine alone to publish.
- **The raw workbook.** It contains runs performed earlier in the same teaching lab by
  other students, which are not ours to release.
- **The literature.** The references are copyrighted papers and a vendor data sheet; the
  report's own reference list identifies them.
