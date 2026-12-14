# Fed-Batch Bioreactor Simulator

An interactive simulator of a fed-batch bioreactor in which Chinese hamster ovary (CHO) cells produce a monoclonal antibody, the most common process for manufacturing biologic drugs. You choose a feeding strategy, temperature shift and oxygen-transfer capacity, then watch an animated vessel and six process charts over a 14-day run.

**Live demo:** _add your GitHub Pages link here_

## Features

- **Kinetic cell-culture model:** Monod growth on glucose with lactate and oxygen limitation, a density limit, and death from starvation, lactate, low oxygen and culture age.
- **Metabolism:** glucose uptake for growth and maintenance; lactate produced during fast growth and consumed once growth slows (the "lactate shift").
- **Product formation:** non-growth-associated antibody production, with higher specific productivity at lower temperature.
- **Four feeding strategies:** batch, daily bolus, continuous feed, and closed-loop glucose control to a setpoint. Every feed correctly dilutes cells, metabolites and product, and the tank's volume limit is enforced.
- **Temperature shift:** a biphasic process (37 °C, then 31–36 °C) that trades growth for productivity.
- **Oxygen transfer:** a dissolved-oxygen controller raises kLa (agitation and sparging) to hold 40% DO until it reaches its maximum. Low maximum kLa reproduces the oxygen limitation seen at large scale; O₂ enrichment raises the driving force.
- **Process KPIs:** final titer, kilograms of antibody per 2,000 L batch, peak viable cell density, integrated viable cell density (IVCD), harvest viability and peak lactate.
- **Run comparison:** pin a run and every later change is shown against it, with dashed curves and KPI deltas.

No libraries and no build step: one `index.html` file of plain JavaScript, SVG and Canvas.

## Model

| Quantity | Equation |
| --- | --- |
| Growth rate | μ = μmax · f(T) · G/(Ks+G) · Ki/(Ki+L) · DO/(K_DO+DO) · (1 − X/Xmax) |
| Viable cells | dX/dt = (μ − kd − F/V) · X |
| Glucose | dG/dt = −(μ/Y + m) · X + F/V · (G_feed − G) |
| Antibody | dP/dt = qP(T) · X − F/V · P |
| Oxygen | OUR = qO₂ · X; DO held at 40% while required kLa ≤ maximum kLa |

The ODEs are integrated with explicit Euler steps of 0.002 days. Parameters are typical literature-scale values chosen to give realistic behavior (peak density of 15–20 million cells/mL and titers of 3–4 g/L for fed-batch). They are not fitted to any real cell line or process.

## Things to try

1. Compare batch with fed-batch.
2. Add a temperature shift on day 5, then try day 2.
3. Run the oxygen-limited scale-up scenario, then switch on O₂ enrichment.
4. Switch to glucose control and compare residual glucose with the daily bolus.

## Ideas for extending it

- Fit the model parameters to published CHO fed-batch data with SciPy and report the fit quality.
- Add glutamine, ammonia and pH with base addition.
- Run a design-of-experiments sweep (feed rate × shift day) and plot a response surface for titer.
- Add a simple economic model: cost of goods per gram of antibody.
