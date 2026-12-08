# Supplementary material (Phase II, AI-aided pair: Gurmehak Khera + Elif Beyza Gökdemir)

Visualizations and findings that did not fit into the presentation. The main story is in the slides: the top AudioSet labels, the layer score, the input-only baseline, the frequency profile and the perturbation test.
Notebook: `notebooks/phase2/ai_pair/Phase2_A_clean_errors_AI_pair.ipynb`.

## S1. Nearest neighbours per layer (Part A, section 1b)

![kNN share](viz_plots/phase2_A_knn_share.png)

For every steady clip we count how many of its 10 nearest neighbours (all 2000 clips, same layer) belong to engine, airplane or train.
At every layer from 1 on, the wrong clips have more engine-like neighbours than the recognised clips (layer 6: about 0.17 vs 0.06; layer 12: about 0.09 vs 0.01). Layer 0 is meaningless, because all clips have the same vector there.
**Why it is in the supplement:** it shows the same thing as the layer score, from a different angle, so it is a robustness check and not a new finding. At layer 12 the wrong clips have only about 9 % engine-like neighbours, which is consistent with the layer score: they are still mostly surrounded by their own class.

## S2. t-SNE of the representation at layers 2, 6 and 12 (section 1c)

![t-SNE](viz_plots/phase2_A_tsne_layers.png)

The steady classes, the engine-like classes and two animal classes (dog, rooster) as a control. X marks a wrong prediction. At layer 2 the classes overlap, at layer 6 clusters appear, and at layer 12 they are clearly separated. The wrong wind clips are spread between train, airplane and crackling fire, while the wrong vacuum cleaner clips mostly stay inside the vacuum cleaner cluster.
**Discussion:** the picture supports that the final decision does not follow from nearness in the representation alone (the vacuum cleaner clips stay in their cluster, yet the prediction is airplane or train). t-SNE distances and cluster sizes are not exact, so we use it only to see whether clips mix.

## S3. Two example clips with attention rollout and gradient saliency (section 2)

![Wrong clip](viz_plots/phase2_A_explanation_wrong_clip.png)
![Recognised clip](viz_plots/phase2_A_explanation_recognised_clip.png)

A vacuum cleaner clip read as airplane (top AudioSet label "Jet engine") and a recognised vacuum cleaner clip. The wrong clip has a narrow tonal line at about mel bin 107 that sweeps down at 4 s; rollout puts weight on that top band and on the sweep, while the saliency is concentrated in a small spot. The recognised clip has a similar line, but its weight is more spread out.
**Discussion:** these are two hand-picked examples and only an illustration. The group-level plots are the evidence.

## S4. Listening panel (section 5)

A menu-based panel: choose a layer, a class and wrong or correct, then press the button to hear the clip, see its place in the t-SNE map, see both explanation maps, and hear its three nearest neighbours.
Use: listening to wrong steady clips and their neighbours to check, by ear, whether the clip sounds like its neighbours or like an engine. *[add two or three clip indices and what you heard]*

## S5. Further views in the notebook appendix
A probability explorer (top 10 AudioSet probabilities of one clip), a confusion matrix with click-through to the clips, and a perturbation playground (filter a clip, add noise, and see the output change). They are for exploring the model and were not needed for the argument.

<!-- add after the re-run: phase2_A_top_labels.png (top AudioSet label of the wrong clips), and the per-class table (section 2d) -->
