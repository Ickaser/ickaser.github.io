---
title: "Unit-aware plotting"
# excerpt: "Short description of portfolio item number 1<br/><img src='/images/500x300.png'>"
excerpt: "Series of contributions to improve unit-aware plotting with Plots.jl, Unitful.jl, and Latexify.jl"
date: 2025-09-30
collection: opensource
category: contribution
---


Plots.jl [PR \#5098](https://github.com/JuliaPlots/Plots.jl/pull/5098), improving support for unit-aware plotting with Unitful.jl

Unitful.jl [PR \#795](https://github.com/JuliaPhysics/Unitful.jl/pull/795) takes the glue package UnitfulLatexify.jl and makes it instead an extension Unitful.jl which loads when Latexify.jl is also loaded. This involved also programmatically generateing LaTeX from Julia, then setting up a system to render the LaTeX and convert to an image for use in the online documentation. This also necessitated [PR \#344](https://github.com/korsbo/Latexify.jl/pull/344) to Latexify.jl.

This finally allowed [PR \#5174](https://github.com/JuliaPlots/Plots.jl/pull/5174) to Plots.jl, which removed UnitfulLatexify as a separate dependency, as well as [PR \#5143](https://github.com/JuliaPlots/Plots.jl/pull/5143).

