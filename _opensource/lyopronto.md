---
title: "LyoPRONTO maintainer"
excerpt: "Ongoing maintenace of Python package for lyophilization simulation and process optimization"
date: 2025-11-31
collection: opensource
category: contribution
---

I did not author [LyoPRONTO](https://github.com/LyoHUB/LyoPRONTO), but I am responsible for getting it released with an open source license and hosted on GitHub, as well as ongoing improvements and maintenance. I also maintain the [web interface](https://lyopronto.geddes.rcac.purdue.edu), which originally kept its own copy of the Python backend but with [PR #9](https://github.com/LyoHUB/LyoPRONTO/pull/9) can now rely on the regular version of LyoPRONTO.

On the basis of an AI-generated test suite, I assembled a test suite with 100% code coverage in [PR \#10](https://github.com/LyoHUB/LyoPRONTO/pull/10). 

The package's newer online interface is at [https://lyopronto2.geddes.rcac.purdue.edu/](https://lyopronto2.geddes.rcac.purdue.edu/), which adds more features but more importantly is written in Python to improve maintainability for the next scientist to come along. It also incorporates a Julia backend, which will allow faster parameter fitting and design space computations in future.