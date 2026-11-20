---
layout: article
title: "Can Protein Motion Help Rank Binding Affinity?"
description: "An exploratory MISATO study tests whether zigzag persistence adds to ligand rankings on held-out protein targets."
date: 2026-11-19 00:00:00 -0500
topics:
  - Binding affinity
  - Molecular dynamics
  - Zigzag persistence
---

Given several small molecules that bind the same protein, can a short simulation of each bound complex help tell us which binds more strongly? A single structure shows how a ligand fits in a pocket. A molecular dynamics trajectory shows how the pocket and ligand move together. I wanted to know whether the order of those movements adds information to a binding affinity model that already uses molecular structure and conventional summaries of motion.

## Following loops through a trajectory

I represented the binding pocket and its ligand as a contact complex at each saved frame. Nearby atoms were joined by edges, and triples of mutually connected atoms formed filled triangles. The first homology group, H₁, describes the independent loops left after accounting for those triangles. A loop class can continue through changes in the contacts that represent it.

To compare consecutive frames, I mapped both contact complexes into their simplicial union. Zigzag persistence summarizes which loop classes continue through those maps and for how long. I converted the resulting time intervals into persistence landscapes, which give the model a numerical summary of where short- and long-lived classes occur along the trajectory.

## A ranking test on held-out proteins

The follow-up paired simulations from MISATO with measurements from BindingDB. Within each protein’s assay series, the task was to rank ligands by their measured binding strength. I kept whole protein targets out of training and validation and calculated Spearman rank correlation separately within each held-out assay. Each target contributed equally to the average. [MISATO dataset paper](https://doi.org/10.1038/s43588-024-00627-2) · [BindingDB assay data](https://www.bindingdb.org/rwd/bind/chemsearch/marvin/Download.jsp)

I compared three versions of the same neural network. The baseline used ligand fingerprints, pocket geometry, and conventional molecular dynamics and framewise topology summaries. The second model added zigzag landscapes computed in the original frame order. The third added landscapes recomputed after shuffling those same frames. The shuffle preserved the sampled structures and changed which frames were adjacent when computing the zigzag.

## What the pilot found

The exploratory test included 116 complexes across 19 held-out targets. The models gave the following mean within-assay Spearman correlations.

- **0.326** for the baseline
- **0.362** with landscapes from the original frame order
- **0.297** with landscapes from shuffled frames

The ordered model gained **0.036** in mean Spearman over the baseline. The 95% paired bootstrap interval across targets ran from **−0.075 to +0.163**. The ordered model improved the ranking on six targets, worsened it on ten, and tied on three. Its mean advantage over the shuffled model was **0.065**, with a 95% interval of **−0.080 to +0.226**.

Only two test series met the planned minimum of eight ligands per assay. The 19-target exploratory analysis included series with five or more ligands, which gave broader coverage at the cost of having fewer compounds to rank in many assays. The observed mean differences leave room for either a benefit or a loss on new targets.

## What the shuffle tells us

In an earlier check on 18 MISATO complexes, I counted how many loop classes spanned a 20-frame window. At a 4.5 Å contact cutoff, the mean count was 0.29 in the original frame order and 0.16 after shuffling. The average number of loop classes per frame was the same in both cases because the shuffle used the same frames.

That check shows that the descriptor responds to frame order in those trajectories. The ranking experiment asked whether that sensitivity helps order ligands by measured affinity. So far, the average gain is uncertain, and the number of held-out assays with enough matched ligands limits what the pilot can establish.
