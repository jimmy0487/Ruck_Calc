# Ruck Load Calculator

A single-file, dependency-free calorie calculator for rucking (walking with a
weighted pack), based on the Pandolf load-carriage equation with a load-scaled
correction for higher loads and speeds.

**Live demo:** https://ruckcalc.netlify.app

## What it does

Enter body weight, load carried, pace, terrain, and grade, and it gives you a
live estimate of:

- Calories burned per hour
- Total calories for a given distance
- How that compares to an unweighted walk at the same pace
- Where your load sits relative to the commonly recommended ~1/3-bodyweight ceiling

Grade can also be calculated automatically from a route's elevation gain and
distance, instead of entered directly.

## The math

Built on the Pandolf equation (US Army Research Institute of Environmental
Medicine, 1977), the standard model for estimating the metabolic cost of load
carriage:

```
M = 1.5W + 2(W+L)(L/W)² + η(W+L)(1.5V² + 0.35VG)
```

Where `W` is body weight (kg), `L` is load (kg), `V` is speed (m/s), `G` is
grade (%), and `η` is a terrain coefficient.

Two adjustments on top of the base equation:

- **Modern correction** — the raw 1977 equation is known to under-count burn
  at higher loads and speeds relative to more recent research. This scales
  the load-carriage portion of the cost (not resting metabolism) by the
  load-to-bodyweight ratio. Optional, toggled by checkbox.
- **Downhill floor** — the raw equation's grade term can imply implausibly
  low (or negative) expenditure on steep descents. Downhill cost is floored
  at roughly 70% of flat-ground walking cost.

This is an estimate, not a measurement. It doesn't account for individual
metabolic rate, fitness level, or pack fit.

## Running it

It's a single static HTML file with no build step and no dependencies.

```bash
open index.html
```

or serve it with any static file host / GitHub Pages.

Inputs are saved to `localStorage` on your own device between visits.
Nothing is sent to a server; there's no backend.

## License

MIT — see [LICENSE](LICENSE).
