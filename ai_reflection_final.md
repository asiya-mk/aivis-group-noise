# AI reflection (Phase II)

**Phase II AI-aided pair:** Elif Beyza Gökdemir (K12454512) and Gurmehak Khera (K12646286)
(Phase I AI-aided pair: Asiya Meshitbay K12648788 and Rachid Derar K12236997, see `ai_reflection_midpoint.md`.)

## Elif: Part A

I used Claude (Sonnet 5.5, claude.ai) as the main assistant for AI-pair phase.

Where it helped most: AI was fastest for organisation and planning. Starting from our own Phase I results, it proposed the hypothesis ("steady sounds are read as engine-like"), the error group (wind, vacuum cleaner, crackling fire) and two techniques that answer different questions: layer embeddings ("where in the network?") and attention/saliency ("what in the spectrogram?"). A perturbation check ("does the model really use it?") followed later. It also wrote the code for extracting the layer representations and gave advice whenever I was stuck on what to do next.

Where it helped least: It tended to overbuild. Answers and code were very detailed and often went far beyond the question: a probability explorer, a confusion click-through, a perturbation playground and a layer slider, plus long notebook sections. We lost time first understanding what it had produced and then reducing it to a few clear ideas. In the end I kept only the listening panel in the notebook, moved the other views to a supplementary notebook and cut the presentation to the points that carry the findings.

Mistakes of the AI that we caught:
- Our first perturbation measure counted only AudioSet labels containing "engine". The top-label chart showed that most wrong clips are labelled "Vehicle", so the measure was too narrow. We repeated the test with measures that follow the label mapping and kept the first version as a failed design.
- Its first reading of the final perturbation table said the low-frequency cut affects wrong clips more. The printed numbers showed a drop of about 60 % in both groups; the wrong clips only start about ten times higher. We corrected the interpretation.
- A test of the patch-grid orientation expected exactly one patch (20) but gave a neighbouring one (19). The test was too strict, not the code wrong, so we replaced it with a test at four positions with one patch of tolerance.
- The first interactive view (click on a plot) did nothing in Colab. We replaced it with drop-down menus and a button.

The groups in Part A are defined by the model's own mistakes, so differences might just come from unusual clips. Asking what we can do about this "selection effect" led to the input-only baseline (the same score computed from the raw spectrum, without the network). It became our main Part A finding: the gap between wrong and recognised clips is already in the input (0.39), as large as the model's gap at the last layer (0.32). Other human decisions were choosing which techniques stay, reading every plot against the printed numbers, and cutting everything that did not answer the question.

At the start I asked for a whole analysis at once. Later I asked for small steps, a check next to every piece of code, an explanation of why a technique was chosen, and shorter versions. This worked much better.

Best practices I found:
- Ask for a test or sanity check with every piece of code.
- Compare the AI's interpretation with the printed numbers before writing it down.
- Ask why it suggests something, and ask for the simple version first.
- Keep failed designs and report them honestly.
- Decide early what to leave out.

After this project I believe even more that it is important to test the code and the information AI gives every time, and to look at the plots carefully. AI saved time on organisation and advice, but part of that time went into understanding and checking what it produced.

## Gurmehak: Part B

In Phase I I was in the human-only pair, so in Phase II I could directly compare working with and without AI. I used Claude Opus 5.5 as the main assistant and ChatGPT once for early ideas on plot types.

The biggest help was in the analysis design. After reading our repository the AI suggested that I look at the spectrogram (attention rollout and Integrated Gradients) instead of the embeddings the human-only pair was already using. It also suggested a way to make the maps measurable: in a mix we know both sounds, so we can compute how much of the model's attention falls on the animal. This turned heatmaps into numbers I could compare across conditions.

The AI also caused problems. It could not run its own code, so my first Colab run was the first real test. Its notebook settings made Colab hang until it fixed them. Its deletion test did not work: deleting random parts of the spectrogram hurt the model as much as deleting the important parts, so we report that test as a failed design. A plotting bug also swapped the colours in one figure.

What I learned is to never trust results before checking them. Before interpreting anything, I made sure our predictions matched the Phase I results exactly. When the AI drafted the findings, I checked every number against the tables, and that check also led to our main hen finding: the model still hears the hen, but its label scores lower than "Crowing".

Compared with Phase I, the AI let me go much further in less time, but the time I saved went into checking its work.

## Pair summary: comparison with the human-only pair

- **Questions and directions (points 1a, 1b).** Both pairs started from the same Phase I findings (hijacking by competing sounds, hen against rooster, steady sounds read as vehicles). The AI suggested looking at the input space (attention, gradients) and at the clean-audio failure mode, and later at filtering the sound to test whether the model really uses a frequency region. The human-only pair stayed in the representation space (layer geometry, hen neighbours) and went deeper there, for example on the late hijack between layers 8 and 12.
- **Visualization designs (points 2a, 2b).** The AI-aided pair tried more alternatives (rollout against gradients, a listening panel, filter tests) but also got unsuitable suggestions and bugs (a Colab widget that failed, a deletion test that was out of distribution, swapped colours). The human-only pair used a few direct static charts.
- **Findings (points 3a, 3b).** Both pairs reached the same picture: white noise is ignored, the order of harm is the same (engine harmless, crying baby worst), and the hen is still represented as a hen. Part A found that the steady-sound errors are mostly inherited from the input. The AI contributed to misinterpretations at times (see Part A), which we caught by checking against the printed numbers.
