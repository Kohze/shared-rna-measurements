# Reusing coding RNA can reverse the measured association between transcript leaders and ribosome occupancy

Robin Gounder and Samuel Schmidt · Preprint · 24 December 2026

[Read the paper](article.pdf) · [Download the immutable release](https://github.com/Kohze/shared-rna-measurements/releases/tag/preprint-2026-12-29)

This repository contains the paper, its XeLaTeX source and the figures. The paper includes the affiliations, references and AI assistance disclosure. External datasets and the complete analysis workflow are outside this manuscript package.

## Building the paper

Compile article.tex twice with XeLaTeX. The main font is Times New Roman. TeX Gyre Termes is the fallback where Times New Roman is unavailable. References are included in the source. Keep the figures directory alongside article.tex.

## Verifying this edition

Check the PDF and source archive against SHA256SUMS.txt in the release. To verify GitHub's signed release attestation, run the following command with GitHub CLI.

    gh release verify preprint-2026-12-29 --repo Kohze/shared-rna-measurements
