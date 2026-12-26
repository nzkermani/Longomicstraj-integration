# LongOmicsTraj Integration

**Context-aware multiomics integration through probabilistic biological states and dependencies**

LongOmicsTraj Integration is a proposed research extension of [LongOmicsTraj](https://github.com/nzkermani/LongOmicsTraj) and [LongOmicsTrajSpatial](https://github.com/nzkermani/LongOmicsTrajSpatial). Its aim is to integrate heterogeneous molecular and clinical measurements while retaining continuous effect sizes, uncertainty in biological states, and patient-, tissue-, time- and space-specific information.

> **Development status:** Research concept and methodological roadmap. The integration engine described here is not yet implemented or benchmarked.

## Framework overview

![LongOmicsTraj context-aware multiomics integration graphical abstract](docs/framework.png)

*Conceptual architecture, not experimental results. Directed edges represent proposed statistical dependencies, not established causal relationships.*

## Integration scenarios

| Design | Proposed strategy |
| --- | --- |
| Horizontal | Compare shared molecular measurements across cohorts using cohort-specific effects. |
| Vertical | Jointly model multiple assays measured in the same biological units. |
| Diagonal | Connect unpaired assays through independently supported biological anchors; do not infer individual correspondence without evidence. |
| Mosaic | Use partially overlapping assays and biological units as bridges, with explicit missingness and uncertainty. |
| Cross | Model modality and cohort effects jointly across multiple multiomic datasets. |

Time, tissue and spatial location are additional axes that may occur in any of these designs.

## Core methodological components

1. **Modality-specific observation models:** retain quantitative features, measurement uncertainty and missingness.
2. **Biological integration graph:** connect samples and features through documented patient identifiers, molecular relationships, pathways and anatomical or temporal coordinates.
3. **Probabilistic Ordinal Trajectory States (OTS):** represent the uncertainty of ordered molecular changes without discarding continuous effect sizes.
4. **Shared and modality-specific signals:** preserve both concordant and discordant molecular information.
5. **Context-dependent dependency networks:** estimate relationships between states across modalities, time and space.
6. **Task-specific integration assessment:** quantify added value relative to appropriate reference models.

## Scientific outputs

- Biological discovery and interpretable molecular signatures
- Patient stratification and dynamic prediction
- Spatial and cross-tissue inference
- Missing measurement estimation with uncertainty
- Assessment of incremental integration value

## Evaluation principles

The framework will be assessed against tuned single-modality models, clinical references where applicable, simple late fusion, and relevant established integration methods. Validation will be biological-unit disjoint, and preprocessing and model selection will be performed within training folds. Comparisons with and without OTS will test the incremental contribution of the state representation. No integration will be assumed beneficial without evidence.

## Development roadmap

- [ ] Define a unified data model and integration-design validator.
- [ ] Establish probabilistic state estimation and uncertainty propagation.
- [ ] Develop vertical and horizontal integration.
- [ ] Extend to mosaic and knowledge-guided diagonal integration.
- [ ] Develop context-dependent cross-modal state networks.
- [ ] Evaluate dynamic integration value and spatial/temporal generalisation.
- [ ] Benchmark against appropriate reference methods and independent datasets.

## Related projects

- [LongOmicsTraj](https://github.com/nzkermani/LongOmicsTraj) — trajectory analysis and querying
- [LongOmicsTrajSpatial](https://github.com/nzkermani/LongOmicsTrajSpatial) — spatial extension

**Research lead:** Nazanin Zounemat-Kermani
