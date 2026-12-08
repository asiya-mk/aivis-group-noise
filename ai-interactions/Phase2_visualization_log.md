# AI Interaction Log, Phase II (AI-aided pair: Gurmehak Khera + Elif Beyza Gökdemir)

Part A (errors on clean audio), notebook: `notebooks/phase2/ai_pair/Phase2_A_clean_errors_AI_pair.ipynb`.
The table of all prompts is in `phase2_AI_interaction_log.csv`; this file lists the visualization suggestions, our decisions and what we read from the plots.

## Important Prompts Used
* Asked what to do in Phase II as the AI-aided pair, and which question and visualization technique fit our model and data best.
* Asked the AI to add the analysis (layers, attention rollout, gradient saliency, perturbations) to our notebook, with checks.
* Asked for the meaning of each plot, for ways to deal with the fact that our error group is chosen by the model's own mistakes, and for an interactive view where we can listen to the clips.

## Our question and expectation
Phase I showed that steady, noise-like sounds (wind, vacuum cleaner, crackling fire) are often predicted as engine, airplane or train.
**Expectation:** the model reads steady, low-frequency, noise-like energy as engine-like. We compare 35 wrong steady clips with 57 recognised ones.

## AI Suggestions & Decisions & reflection

* **Suggestion:** Look at the raw top AudioSet label of the wrong clips, before opening the model.
  * **Decision:** **Accepted** (added after the first results came in, see the failure below).
  * For 19 of the 35 wrong clips the top label is the general label "Vehicle" (wind 10, vacuum cleaner 5, crackling fire 4), and for 8 vacuum cleaner clips it is "Jet engine". The Phase I mapping leaves parent labels out on purpose, so "Vehicle" is mapped to engine, airplane or train through weak child labels (median confidence about 0.08). So the model does not say "engine" with confidence; it says "vehicle-like noise" and the mapping forces a pick.

* **Suggestion:** A per-layer score: similarity of a clip to its own class minus similarity to the engine-like group, for wrong and recognised clips.
  * **Decision:** **Accepted.** It answers *where* in the model the wrong clips differ.

  ![Layer score](../viz_plots/phase2_A_layer_score.png)

  * **X-axis:** layer (0 = input embedding, which is 0 for every clip by construction). **Y-axis:** similarity to own class minus similarity to engine-like clips; high means the clip sits with its own class.
  * **Reading:** the groups separate at layer 1 (about 0.24 vs -0.07) and layer 2 (0.41 vs 0.06), and the gap stays about 0.3 up to layer 12 (0.58 vs 0.26). The wrong clips differ from the first layers on and are still, on average, closer to their own class at layer 12.

* **Suggestion:** A second view without class centres: the share of engine-like clips among each clip's 10 nearest neighbours.
  * **Decision:** **Accepted**, as a cross-check (shown in `suppl.md`). It agrees with the layer score (layer 6: about 0.17 vs 0.06; layer 12: about 0.09 vs 0.01).

* **Suggestion:** (after we asked about the selection effect) An input-only baseline: the same score computed from the average log-mel spectrum of each clip, without the network.
  * **Decision:** **Accepted.** The wrong clips were chosen because the model got them wrong, so they might simply be unusual clips.

  ![Input-only baseline](../viz_plots/phase2_A_input_baseline.png)

  * **Dashed lines:** the input-only score. **Solid lines:** the model's layers.
  * **Reading:** the input-only gap (about 0.43 vs 0.04, so 0.39) is as large as the model's gap at layer 12 (0.58 vs 0.26, so 0.32). The wrong clips are spectrally engine-like before the model sees them; the model moves both groups toward their own classes but does not create the difference. The two scales are not identical, so we compare the size of the gap.

* **Suggestion:** Frequency profile and box plots of attention rollout and gradient saliency (share of weight per frequency band, weight on the low bands and on padding, agreement between the two methods), with Mann-Whitney tests.
  * **Decision:** **Accepted.**

  ![Frequency profile](../viz_plots/phase2_A_frequency_profile.png)
  ![Group measures](../viz_plots/phase2_A_group_measures.png)

  * **Reading:** the rollout profiles of all groups are almost the same. For gradient saliency, the wrong clips put slightly more weight on the lowest bands (low-band share 0.278 vs 0.233, p < 0.0001), but the distributions overlap. Rollout low-band share differs only a little (0.302 vs 0.281, p = 0.004). The padding difference is statistically detectable but about one percentage point. The agreement between rollout and saliency is moderate (median 0.58 for wrong, 0.46 for recognised clips).
  * **Limit:** five tests were run, and the wrong group has a different class mix (wind 14, vacuum cleaner 16, crackling fire 5) than the recognised group (7, 24, 26), so we added a per-class table.
  * **Check that we ran:** saliency of the trained model vs a random model correlates 0.15, 0.01, -0.35, -0.2, -0.07, so the maps depend on the learned weights.

* **Suggestion:** A perturbation check: filter or change the sound of every steady clip (cut below 300 Hz, three controls) and see how the outputs move, to test whether the model really uses the low frequencies.
  * **Decision:** **Accepted, then refined (a failed first design).**

  ![Perturbation, first try](../viz_plots/phase2_A_perturbation_first_try.png)

  * **First try:** the "engine score" counted only labels with "engine" in the name. It is tiny (median 0.041 for wrong, 0.003 for recognised clips) and the changes are mixed: cutting below 300 Hz lowers it (0.041 to 0.019), but so do the controls (cut above 2000 Hz: 0.032, noise: 0.030), and reducing the low band by 20 dB even raises it (0.063). The measure was too narrow, because most wrong clips are labelled "Vehicle". We kept this plot as a failed design.
  * **Second try:** outputs that follow the label mapping (engine-like score, "Vehicle" probability, own-class score), same four changes.

  ![Perturbation, second try](../viz_plots/phase2_A_perturbation_second_try.png)

  * **Reading (medians from the printed table):**
    * **"Vehicle" probability:** the wrong clips start at 0.195, the recognised clips at 0.021. Cutting everything below 300 Hz lowers it to 0.048 for the wrong clips (-0.115) and to 0.003 for the recognised clips (-0.013), which is a drop of about 60 % in both groups. Cutting above 2000 Hz or reducing the low band by 20 dB changes it hardly at all. Noise (SNR 10 dB) lowers it for the wrong clips to 0.063 (-0.117).
    * **Engine-like score:** 0.080 for the wrong clips, 0.004 for the recognised ones. The low cut lowers the wrong clips' score to 0.045 (-0.025), but the controls do about the same (cut above 2000 Hz: -0.022, noise: -0.015), and reducing the low band by 20 dB even raises it (+0.017).
    * **Own-class score:** the recognised clips lose it when the frequencies above 2000 Hz are cut (0.092 to 0.025) or noise is added (0.092 to 0.063). The wrong clips start at 0.013 and hardly move.
  * **Finding:** the "Vehicle" output depends on the content below 300 Hz in both groups, and not on the content above 2000 Hz. The wrong clips have about ten times more "Vehicle" probability to begin with, so the same relative drop is a larger absolute drop. Low-frequency content therefore does not separate wrong from recognised clips by itself; the wrong clips are the ones that carry much more vehicle-like, low-frequency energy to start with, which agrees with the input-only baseline. The recognised clips rely on the high frequencies for their own class, which fits the frequency profile of the gradient saliency (recognised clips more on the highest band). The engine-like score shows no effect that is specific to the low frequencies.
  * **Limits:** noise lowers "Vehicle" as much as the low cut, a 20 dB cut of the same band does not, removing a band can create an unnatural spectrogram, and the recognised clips start near 0, so absolute changes are not comparable between the groups.

* **Suggestion:** An interactive listening panel (pick a clip, hear it, see its place in the map and its three nearest neighbours).
  * **Decision:** **Refined.** The first version used clicks on a plotly map and showed nothing in Colab; the replacement uses dropdown menus and a button. We used it to listen to wrong clips and their neighbours (see `suppl.md`).

## Failure patterns we saw
1. The AI proposed a measure that looked reasonable but was too narrow for our data (first perturbation test).
2. A check was stricter than the situation allowed (patch-grid test expected exactly patch 20, we saw 19).
3. An interactive element worked in the AI's own test but not in Colab.
4. The AI produced more views than the assignment needs; we kept a core and moved the rest to an appendix.

## Best practices we found
* Ask for a check next to every new piece of code and run it.
* Compare each number with the plot and with the Phase I table yourself.
* Keep failed designs in the notebook and say why they failed.
* Ask the AI for caveats (selection effect, class mix) and test them instead of accepting the first interpretation.
