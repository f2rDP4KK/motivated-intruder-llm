# Operationalizing the Motivated Intruder: Codebook and Dataset

This repository contains the supplementary artifacts for the paper "Operationalizing the Motivated Intruder: A Codebook-Guided Inference Framework for Semantic Input Privacy in LLMs". It provides the executable system instructions (the privacy codebook) and the adversarial prompt dataset used in the evaluation methodology.

These materials are provided to facilitate reproducibility and further research into semantic sanitization and deductive privacy inference.

## Repository Contents

### 1. System Instructions (The Privacy Codebook)
Located in the `system_instructions/` directory. These text files contain the verbatim prompts executed via the reference model (Gemini 2.5 Pro) during the evaluation.

* `sanitize.txt`: The core sanitization cascade instruction enforcing the principle of minimal sufficient abstraction.
* `pii_classification.txt`: The automated detection prompt used to classify standalone (syntactic) and semantic linkage risks based on GDPR Art. 4/9 and trade secret definitions.
* `quality_classification.txt`: The utility evaluation prompt used to operationalize the metrics of moderate and severe utility loss.

### 2. Adversarial Stresstest Dataset
Located in the `dataset/` directory.

* `adversarial_stresstest_dataset.csv`: This file contains the held-out partition ($N=27$) used to evaluate the system's robustness against deep semantic leakage. It includes complex scenarios (e.g., career coaching, detailed legal inquiries) where downstream utility relies heavily on the preservation of specific semantic data.

## Usage Notes
The system instructions rely on a delimiter-based injection scheme. When implementing these prompts, user data should be injected at runtime into the specific placeholders marked by the `===TEXT_START===` and `===TEXT_END===` tokens, as detailed within the prompt text.

## Citation
If you utilize this codebook or dataset in your research, please cite the original paper (To appear in Proceedings on Privacy Enhancing Technologies, PETS 2026):

```bibtex
@article{groetznertippe2026,
  title={Operationalizing the Motivated Intruder: A Codebook-Guided Inference Framework for Semantic Input Privacy in LLMs},
  author={Gr{\"o}tzner, Michael Maximilian and Tippe, Pascal},
  journal={Proceedings on Privacy Enhancing Technologies (PoPETs)},
  volume={2026},
  number={3},
  year={2026},
  month={July}
}
```

## License
This project is licensed under the [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/) License.