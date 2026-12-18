# Bacterial data explorer

> **Source code release planned** — This repository currently contains documentation only. I built this working prototype at CAMaCS, University of Warwick. Subject to university permission, I plan to share the application code with a synthetic example that keeps the original research data private.

A researcher working on statistical predictions needed to see how the patterns in a bacterial dataset changed as they explored it. I built a Python application with Panel so the research team could change the plots themselves.

## A typical exploration

![Synthetic example showing groups A and B diverging after hiding C and rescaling the vertical axis.](assets/compare.png)

Suppose two bacterial groups appear to follow similar trends, but a third dominates the plot. A researcher can hide the third group, change the variables on the axes and adjust the scales to inspect the remaining groups. The plot updates as the controls change.

The user can explore a question without asking a developer to rewrite the plotting script each time. The application supports visual exploration before modelling. It does not itself establish whether a trend has predictive value.

## Working with the researchers

I was the sole software developer. I met with colleagues in physics and biology to understand what they needed to see, demonstrated the application and incorporated feedback on the interface. I chose the architecture and the Python and Panel stack.

When the available data limited the scope of the original prediction work, I focused on making the plotting controls useful for a wider range of exploratory questions.

## Demonstration and privacy

The figure uses invented values to illustrate the controls. No research observations are shown.
