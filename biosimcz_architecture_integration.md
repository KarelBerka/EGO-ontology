# Biosim.cz Architecture Integration Guide: Ensemble Generators Ontology (EGO)

This document provides the exact technical specification to integrate the **Ensemble Generators Ontology (EGO)** into the [BioSim CZ Architecture](https://biosimcz-architecture.biodata.ceitec.cz/#system-system) specification and CESNET Invenio repository metadata model.

---

## 1. Architectural Position in BioSim CZ

In the current BioSim CZ Architecture document:
- Section **3.2.2 Type-specific metadata** lists `experiment_type: ensemble` with schema `schemas/experiment/types/experiment_ensemble.yaml` as a **Placeholder (out of scope)** for the prototype.
- Section **3.2.3 MD Experiment metadata** defines engine-agnostic MD fields (`simulation_setup`, `thermodynamic_state`, `temporal_extent`, `system`).

To officially support ensemble data from ML generators (BioEmu, ESMFlow, SAM(t), AlphaFlow, SPEAD, etc.) and physical ensembles, we **activate `experiment_type: ensemble`** and add **Section 3.2.4 Ensemble Experiment Metadata**.

---

## 2. Specification Updates to `biosimcz-architecture`

### Update to Section 3.2.2: Type-specific Metadata Table

Update the status of `ensemble` from *Placeholder* to **Defined**:

| Experiment type | `experiment_type` | Schema file | Status |
| :--- | :--- | :--- | :--- |
| **MD** | `MD` | `schemas/experiment/types/experiment_md.yaml` | Defined in prototype |
| **Coarse-grained** | `CG` | `schemas/experiment/types/experiment_cg.yaml` | Placeholder |
| **Ensemble** | **`ensemble`** | **`schemas/experiment/types/experiment_ensemble.yaml`** | **Defined via EGO** |

---

### New Section 3.2.4: Ensemble Experiment Metadata (`schemas/experiment/types/experiment_ensemble.yaml`)

The `ensemble` experiment type groups fields into four logical sections:
1. **Generator Setup** (`generator_setup`)
2. **Generation Parameters** (`generation_parameters`)
3. **System** (`system`)
4. **Ensemble Descriptors & Quality** (`descriptors_and_quality`)

#### 3.2.4.1 Generator Setup (`generator_setup`)
| Field | Type | Description | EGO / MOLSIM Mapping |
| :--- | :--- | :--- | :--- |
| `generator_category` | vocabulary | `vocabularies/ensemble/generator_category.yaml`<br/>Category of generator (e.g. `score_diffusion`, `flow_matching`, `msa_subsampling`, `latent_vae`, `transformer_autoregressive`, `explicit_md`, `enhanced_sampling`). | `EGO:010000` |
| `software` | vocabulary | `vocabularies/ensemble/software.yaml`<br/>Generator software name (e.g. `BioEmu`, `ESMFlow`, `SAM_t`, `AlphaFlow`, `SPEAD_ColabFold`, `DynamicVAE`). | `EGO:012000` |
| `software_version` | keyword | Version string or git commit hash of generator. | — |
| `model_checkpoint` | keyword | Pretrained model weight identifier or URI. | — |
| `stochastic_seed` | long | Random seed for stochastic sampling. | `EGO:000105` |

#### 3.2.4.2 Generation Parameters (`generation_parameters`)
| Field | Type | Description | EGO / MOLSIM Mapping |
| :--- | :--- | :--- | :--- |
| `number_of_samples` | long | Total number of generated structural conformations ($N$). | `EGO:000102` / `MOLSIM_001167` |
| `diffusion_steps` | long | Optional. Number of reverse diffusion timesteps (BioEmu, Str2Str). | `EGO:000101` |
| `flow_step_size` | double | Optional. ODE solver step size $dt$ for flow matching (ESMFlow, AlphaFlow). | `EGO:000102` |
| `msa_subsampling_depth` | long | Optional. MSA depth limit `max_seq` (AF2-MSA, ColabFold, SPEAD). | `EGO:000103` |
| `latent_temperature` | double | Optional. Latent sampling temperature scale $T_{latent}$ (DynamicVAE). | `EGO:000104` |
| `guidance_weight` | double | Optional. Classifier-free guidance weight $w$. | `EGO:000101` |

#### 3.2.4.3 System (`system`)
| Field | Type | Description | EGO / MOLSIM Mapping |
| :--- | :--- | :--- | :--- |
| `total_atoms` | long | Total number of atoms per conformation. | `MOLSIM_001122` |
| `conformation_format` | vocabulary | Structure format (`PDB`, `mmCIF`, `DCD`, `NetCDF`). | `EDAM:format_1476` |
| `clash_score` | double | **Optional**. Physical Clash Score / Steric Overlap Ratio ($<2.0\text{ \AA}$). | `EGO:044100` |

#### 3.2.4.4 Ensemble Descriptors & Quality (`descriptors_and_quality`)
| Field | Type | Description | EGO Mapping |
| :--- | :--- | :--- | :--- |
| `rmsf_profile` | fulltext / URI | Link or array of per-residue RMSF flexibility values. | `EGO:041200` |
| `dfi_profile` | fulltext / URI | Link or array of per-residue Dynamical Flexibility Index values. | `EGO:041300` |
| `dccm_matrix` | fulltext / URI | Link or 2D array of Dynamic Cross-Correlation Matrix. | `EGO:041400` |
| `wasserstein_distance_w2` | double | 2-Wasserstein statistical distance $W_2$ against reference MD. | `EGO:041500` |

---

## 3. Schema File (`schemas/experiment/types/experiment_ensemble.yaml`)

Here is the ready-to-use YAML schema definition for CESNET Invenio:

```yaml
# schemas/experiment/types/experiment_ensemble.yaml
$schema: "http://json-schema.org/draft-07/schema#"
title: "Ensemble Experiment Metadata Schema"
type: object
required:
  - experiment_type
  - generator_setup
  - generation_parameters
  - system
properties:
  experiment_type:
    type: string
    const: "ensemble"
  
  generator_setup:
    type: object
    required:
      - generator_category
      - software
    properties:
      generator_category:
        type: string
        description: "Vocabulary term from vocabularies/ensemble/generator_category.yaml"
      software:
        type: string
        description: "Vocabulary term from vocabularies/ensemble/software.yaml"
      software_version:
        type: string
      model_checkpoint:
        type: string
      stochastic_seed:
        type: integer

  generation_parameters:
    type: object
    required:
      - number_of_samples
    properties:
      number_of_samples:
        type: integer
        minimum: 1
      diffusion_steps:
        type: integer
      flow_step_size:
        type: number
      msa_subsampling_depth:
        type: integer
      latent_temperature:
        type: number
      guidance_weight:
        type: number

  system:
    type: object
    required:
      - total_atoms
      - conformation_format
    properties:
      total_atoms:
        type: integer
      conformation_format:
        type: string
      clash_score:
        type: number
        description: "Optional physical steric clash score (<2.0 Angstrom violations ratio)"

  descriptors_and_quality:
    type: object
    properties:
      rmsf_profile:
        type: string
      dfi_profile:
        type: string
      dccm_matrix:
        type: string
      wasserstein_distance_w2:
        type: number
```

---

## 4. Controlled Vocabularies to Add

Create the following YAML files under `vocabularies/ensemble/`:

### `vocabularies/ensemble/generator_category.yaml`
```yaml
- id: score_diffusion
  label: Score and Diffusion Generator (EGO:012100)
- id: flow_matching
  label: Flow Matching Generator (EGO:012200)
- id: msa_subsampling
  label: Subsampling ML Generator (EGO:012300)
- id: latent_vae
  label: Variational Latent Space Generator (EGO:012400)
- id: transformer_autoregressive
  label: Transformer Autoregressive Generator (EGO:012500)
- id: explicit_md
  label: Explicit Solvent Molecular Dynamics (EGO:011100)
- id: enhanced_sampling
  label: Enhanced Sampling MD (EGO:011200)
- id: coarse_grained
  label: Coarse-Grained MD (EGO:011300)
```

### `vocabularies/ensemble/software.yaml`
```yaml
- id: BioEmu
  label: BioEmu
- id: ESMFlow
  label: ESMFlow
- id: SAM_t
  label: SAM(t)
- id: AlphaFlow
  label: AlphaFlow
- id: SPEAD_ColabFold
  label: SPEAD / ColabFold Subsampling
- id: DynamicVAE
  label: DynamicVAE
- id: GROMACS
  label: GROMACS
- id: AMBER
  label: AMBER
- id: OpenMM
  label: OpenMM
```

---

## 5. Summary of PR / Repository Changes

To integrate EGO into `biosimcz-architecture`:
1. Add `schemas/experiment/types/experiment_ensemble.yaml`.
2. Add controlled vocabulary files in `vocabularies/ensemble/`.
3. Update Section 3.2.2 and add Section 3.2.4 in `docs/metadata_model.md` (or index Markdown file).
4. Update JSON-LD context export to include `@vocab: http://biosim.cz/ontology/EGO_`.
