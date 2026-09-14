# Supplementary Figure S1 — Interactive WBGT map

Interactive map of the wet-bulb globe temperature (WBGT) proxy across combinations of
air temperature and relative humidity, supplementing:

> Meixner B, Sperlich B. *Modeling Marathon Performance on the Basis of Course and
> Weather: Evidence from the World Marathon Majors.* Journal of Applied Physiology.

**Live version:** https://benemeixner.github.io/marathon-wbgt-supplement/

The page is a single self-contained HTML file with no external dependencies, so it also
works offline: download `index.html` and open it in any modern browser.

WBGT is computed as in the manuscript, following Kakamu et al. (2017):

    WBGT = 0.567 · Ta + 0.393 · VP + 3.94
    VP   = RH/100 · 6.105 · exp(17.27 · Ta / (237.7 + Ta))

where Ta is air temperature (°C) and RH is relative humidity (%). The index excludes
globe temperature, radiant load and wind speed, and should be read as an approximate
heat-stress index rather than a measured WBGT.

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
