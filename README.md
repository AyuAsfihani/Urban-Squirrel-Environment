# Do Environmental Factors Predict Squirrel Behaviour? — An End-to-End Analytics Pipeline

**© 2026 Ayu Asfihani. All rights reserved.** This repository is a portfolio summary shared for
recruitment and professional-review purposes only. No part of the content or figures below may
be reproduced, redistributed, or reused without written permission from the author. This project
was completed as part of a four-person university team (Group W02G06); the summary below
focuses on the methodology and results, and the full pipeline credits all contributors.

> 🔒 \\\*\\\*This is a summary-only repository.\\\*\\\* No source code, no data, and no notebook/scripts are
> published here — see \\\[Access the full pipeline](#access-the-full-pipeline) at the bottom.

## Summary

!\[Do Environmental Factors Predict Urban Squirrel Behaviour — Analytics Pipeline](environmental\_factors\_poster.png)

The poster above covers the full scope: problem/goal, data resource, tools, the 5-stage
methodology (preprocessing, correlation, clustering, classification, evidence convergence), and
results.

## Why this project is in the portfolio

A recurring question in operational analytics in retail footfall, insurance claims timing, or
wildlife management alike is whether *situational/contextual conditions* (time, weather,
location) meaningfully predict *behavioural outcomes*. This project used a public wildlife
observation dataset as a rigorous testbed for that general question, running a statistically
disciplined analysis including correlation, clustering, and two independent classifiers, and reporting
an **honest answer, including a negative result**, rather than searching for a headline finding.

## Headline result

The core hypothesis was not supported. Mutual-information scores between environmental features
and behaviour were consistently near zero; clustering explained only \~25–29% of variance with no
clean spherical structure; both classifiers landed at \~49–53% test accuracy, indistinguishable
from a coin flip. This null result was cross-validated three independent ways (correlation,
clustering, and two different classifier families) before concluding the features themselves,
not the modelling choices, were the limiting factor.

**Business takeaway:** demonstrates the discipline to design a falsifiable test, run it end to
end with correct leakage controls, and report a negative result transparently rather than
overfitting a narrative to the data, a skill directly relevant to fraud/risk analytics, where a
false "signal" is often more costly than an honest null.

\---

## Access the Full Pipeline

The full Jupyter notebook, preprocessing/clustering/modelling scripts, intermediate datasets, and
complete written report are in a private repository, shared selectively with recruiters and
hiring teams evaluating me for a Business Analyst / Data Analyst role. **Get in touch and I'll
grant access**, reach me via the contact details on my LinkedIn/CV.

*Ayu Asfihani · Master of Data Science, University of Melbourne · July 2026*

