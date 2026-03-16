---
title: "Composable (dimensional) transforms"
excerpt: "Enable mapping from real numbers to dimensional quantities and composite types in TransformVariables.jl"
date: 2025-04-30
collection: opensource
category: contribution
---

TransformVariables.jl [PR \#128]("https://github.com/tpapp/TransformVariables.jl/pull/128") added a feature which waited 2 years to be implemented, and made it possible to use Unitful.jl with TransformVariables.jl.

Further [PR \#163](https://github.com/tpapp/TransformVariables.jl/pull/163) allowed transforms to generate composite types from tuples or NamedTuples, which is useful for nested parameter structs (as used in LyoPronto.jl).