# Team Noise: Can a Sound Transformer Tell Animals from Other Sounds?

Group project for the JKU *AI and Visualization* lab (WS26). We use visualization to explain a pretrained sound classifier and find where and why it fails (VIS4AI), and we compare working with and without generative AI (AI4VIS).

## Task

We look at environmental sound classification, mainly whether a model can tell animal sounds apart from other kinds of sounds. We study which sounds get mixed up, both inside the animal group (e.g. hen vs. rooster) and between animal and non-animal sounds.

- **Phase I (black box):** errors, confusions and confidence on clean audio, and how the model reacts to changed inputs (volume, white noise, mixing two clips, human imitations, lyrebird mimicry).
- **Phase II (inside the model):** layer representations, nearest neighbours, attention rollout and Integrated Gradients, to explain the confusions found in Phase I.

## Model

Audio Spectrogram Transformer (AST), checkpoint [`MIT/ast-finetuned-audioset-10-10-0.4593`](https://huggingface.co/MIT/ast-finetuned-audioset-10-10-0.4593). AST turns a clip into a log-mel spectrogram, cuts it into 16×16 patches and runs them through 12 Transformer layers (768-d tokens). It was trained on AudioSet and scores 527 labels independently (sigmoid). We use it as-is, without fine-tuning.

AudioSet labels are mapped to ESC-50 classes in [`src/label_map.py`](src/label_map.py); the prediction is the class with the highest mapped score. 3 of the 50 classes have no matching label. Hen is mapped only to "Cluck" and rooster only to "Crowing, cock-a-doodle-doo"; the shared label "Chicken, rooster" is left out.

## Data

- **ESC-50** ([`ashraq/esc50`](https://huggingface.co/datasets/ashraq/esc50)): 2,000 clips of 5 s, 50 classes × 40 clips, in 5 groups (animals, natural soundscapes, human non-speech, domestic, urban).
- **Perturbed animal clips (Phase I):** 40 animal clips (4 per class) × 37 versions: clean, 5 volume levels, 6 white-noise SNRs, and 5 distractor sounds (siren, engine, rain, crying baby, partner animal) mixed in at 5 levels. Code: [`src/perturb.py`](src/perturb.py), [`src/experiments.py`](src/experiments.py).
- **Human imitations:** 8 files of people imitating animals (Freesound), cut into 20 windows of 5 s.
- **Superb lyrebird:** 7 recordings of a bird that mimics other animals (xeno-canto), cut into 159 windows of 5 s.

Audio files are not in the repo (see [Data and Colab](#data-and-colab)). All model predictions are in `results/`.

## Team and pairs

| Pair | Members | Phase I | Phase II |
|---|---|---|---|
| Pair 1 | Asiya Meshitbay (k12648788), Rachid Derar (k12236997) | **AI-aided** | human-only |
| Pair 2 | Gurmehak Khera (k12646286), Elif Beyza Gökdemir (k12454512) | human-only | **AI-aided** |

## Repository structure

```
notebooks/
  00_setup_colab.ipynb                 shared setup: mounts Drive, clones the repo
  phase1/
    ai_aided_pair/                     Pair 1 (Asiya, Rachid), with GenAI
      Asiya's notebook.ipynb           predictions, perturbations, imitations, lyrebird
      Derar_viz_notebook2.ipynb        Phase I visualizations (Plotly)
    human_only_pair/                   Pair 2 (Gurmehak, Elif), without GenAI
      Human_Only_Pair.ipynb            clean-audio errors, confusion matrix, margins
  phase2/
    ai_aided_pair/                     Pair 2 (Gurmehak, Elif), with GenAI
      Phase2_AI_Pair.ipynb             Part A: steady sounds read as vehicles (Elif)
                                       Part B: attention rollout vs. Integrated Gradients (Gurmehak)
      Phase2_AI_Pair_supplementary_interactive.ipynb   interactive views that did not make the main story
    human_only_pair/                   Pair 1 (Asiya, Rachid), without GenAI
      Asiya's_notebook_ph2.ipynb       hen vs. rooster: UMAP and kNN across layers
      derar_notebook_phase2.ipynb      mixes across layers: hijack gap, cosine similarity, PCA
    phase2_results/                    figures saved by the human-only Phase II notebooks
src/                                   shared code used by all notebooks
  esc.py                               model loading, prediction, ESC-50 scores
  label_map.py                         AudioSet → ESC-50 mapping
  perturb.py                           volume, noise, mixing, windowing
  experiments.py                       perturbation settings and runner
  paths.py                             repo and Drive paths
results/                               model predictions (CSV)
  baseline_predictions.csv             clean ESC-50, all 2,000 clips
  perturbation_predictions.csv         1,480 perturbed animal clips
  imitations_predictions.csv           human imitations
  lyrebird_predictions.csv             lyrebird recordings
viz_plots/                             exported figures (Phase I AI-aided pair, Phase II AI-aided pair: phase2_A_*)
ai-interactions/                       GenAI records, separated by phase
  phase1/                              Pair 1: prompt log (CSV) and visualization log
  phase2/                              Pair 2: prompt log (CSV) and visualization log
  ai_log_template.csv                  log format we used
presentation/
  Team_Noise_final_slides.pdf          final slide deck
ai_reflection_midpoint.md              GenAI reflection, Phase I (AI-aided: Asiya, Rachid)
ai_reflection_final.md                 GenAI reflection, Phase II (AI-aided: Gurmehak, Elif)
suppl.md                               supplementary Phase II figures of the AI-aided pair
docs/                                  meeting notes
team-info.json, workload.json          course files
```

The 10-minute presentation video is submitted on Moodle (the file is larger than GitHub's 100 MB limit).

## Main findings

- On clean audio animals are 99% right (396/400). Errors sit in short sounds (mouse click) and steady sounds (wind, vacuum cleaner, crackling fire); 35 of the 63 steady-sound errors land on airplane, engine or train.
- Volume does not matter and equal-loudness white noise keeps 95% accuracy, but a second real sound drops exact accuracy to 54.5%. In 443 of 455 mixing mistakes the model names the mixed-in sound. Hen loses all 20 mixes with rooster, even when 10 dB louder.
- Inside the model, mixes stay close to both sounds until layer 8 and move toward the mixed-in sound only between layers 8 and 12. Hens form their own cluster, with roosters as the nearest neighbours.
- Attention rollout stays flat in every mix; Integrated Gradients moves away from the animal as the mix gets more harmful. In hen + rooster mixes the hen is still heard ("Cluck" rises), but "Crowing" scores higher.
- The engine-like signal of misread steady sounds is already present in the raw spectrum, before the network.

## Data and Colab

Audio, perturbed audio and large outputs (embeddings, attention maps) are in the shared Google Drive folder:
https://drive.google.com/drive/folders/10wj1_zowv9ZjvUMIf7q7ltezllEfGiwc?usp=drive_link

1. Open the Drive folder and choose "Add shortcut to Drive", so Colab can see it.
2. Run [`notebooks/00_setup_colab.ipynb`](notebooks/00_setup_colab.ipynb). It mounts Drive, clones this repo and creates the data folders.
3. Run the notebooks from the repo root (`/content/aivis-group-noise`), so `src/` can be imported.

Locally, set `AIVIS_DRIVE_DIR` to a folder with the same layout (`data/`, `perturbed/`, `results/`); otherwise `drive_local/` in the repo is used. Dependencies: [`requirements.txt`](requirements.txt).

## Timeline

| Date | Milestone |
|---|---|
| 21.10.2026 | Group registered |
| 28.10.2026 | Model and task registered |
| 11.11.2026 | Midpoint (Phase I) |
| 09.12.2026 | Final submission (Phase II) |
