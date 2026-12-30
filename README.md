# SatMAE: Masked Autoencoders for Satellite Imagery

Reproduction and extension of *SatMAE* (NeurIPS 2022): self-supervised pre-training on satellite imagery.
 
> **Status:** work in progress.

## Overview
Labelled satellite data is expensive, while unlabelled imagery is plentiful. SatMAE adapts the Masked Autoencoder (MAE) to temporal and multi-spectral satellite images: part of the input is hidden and the model learns to reconstruct it.
 
The paper's main additions to MAE:
 
- a temporal encoding (year, month, hour) for image time series
- grouping of spectral bands, each group with its own patch embedding and encoding
- independent masking across time or band groups

## Scope of this project
 
This is a simplified reproduction, not a full replication of the paper.
 
| | Paper | This project |
|---|---|---|
| Setting | Temporal and multi-spectral | TODO |
| Dataset | fMoW, fMoW-Sentinel | TODO |
| Backbone | ViT-Large | TODO |
| Pre-training | Up to 800 epochs (fMoW RGB) | TODO |

## Method
Diagram and short explanation.

## Experiments
Dataset, baseline, metrics.

## Results
Table and figures.

## Extension
Hypothesis, experiment, conclusion.

## How to run
```bash
git clone https://github.com/<your-username>/satmae-satellite-imagery.git
cd satmae-satellite-imagery
pip install -r requirements.txt
jupyter notebook notebooks/satmae_project.ipynb
```

## Limitations

## Credits and AI usage
- **My contributions:** TODO
- **External code and models:** TODO
- **AI assistance:** Claude (Anthropic), used to understand MAE and positional encoding, discuss extension ideas and draft the repository template.
  
## Reference
Cong et al., "SatMAE: Pre-training Transformers for Temporal and
Multi-Spectral Satellite Imagery", NeurIPS 2022. arXiv:2207.08051
