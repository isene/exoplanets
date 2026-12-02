# Changelog

## 0.2.1 (2026-12-02)

- The habitable zone follows the star's temperature (Kopparapu and
  others, 2014). The old fixed limits put Kepler-186 f outside the zone
  and TRAPPIST-1 g too; now TRAPPIST-1 e, f and g and Kepler-186 f sit
  in it, as the papers say. For the Sun the zone runs 0.95 to 1.68 AU, so
  Mars is inside its outer edge.

## 0.2.0 (2026-12-02)

- `exoplanets --find TEXT` opens where `/` would go. When nothing
  matches, it opens as usual.
- A star's name opens its whole system, with the habitable zone: from
  `/`, from `--find`, and as the first argument. A planet's name opens
  on the planet, as before.
- `/` reads names spelled out: `51 Pegasi b`, `Proxima Centauri b`,
  `Upsilon Andromedae`, `Tau Boötis b`. The archive writes them `51 Peg
  b`, `Proxima Cen b`, and so on, and those still work.
- `exoplanets --png FILE [--find TEXT] [--size 120x50]` writes the view
  as a picture and exits, with no terminal: the diagram with the planet
  ringed, or the system with its zone. This uses glow, the suite's
  image library, which is now a dependency.
