# RS-VL-Paper-Awesome

Curated paper atlas for remote sensing vision-language research.

This repository collects and organizes papers on remote sensing vision-language learning, with an emphasis on single-image and temporal tasks that use text, language prompts, semantic attributes, knowledge graphs, CLIP-style models, multimodal large language models, or other vision-language alignment mechanisms.

Repository name: `RS-VL-Paper-Awesome`

## Scope

The repository focuses on literature lists rather than model code. It is designed as a working reference for tracking research directions, publication years, paper links, code links, notes, and BibTeX entries.

Covered topics include:

- Remote sensing vision-language foundation models
- Image-text retrieval
- Image captioning
- Visual question answering
- Text-aware scene classification
- Language-guided object detection
- Visual grounding and referring localization
- Referring, reasoning, and language-guided segmentation
- Temporal and aerial video vision-language understanding

## Repository Structure

```text
docs/   Markdown literature lists
xml/    Spreadsheet exports generated from selected Markdown lists
```

The Markdown files are the primary records. The `.xlsx` files are spreadsheet versions for filtering, sorting, and quick inspection.

## Main Literature Lists

| Topic | Markdown |
|---|---|
| Unified remote sensing vision-language foundation models | [2021-2026_遥感统一视觉语言基础模型_按时间排序_含数据集与综述.md](docs/2021-2026_遥感统一视觉语言基础模型_按时间排序_含数据集与综述.md) |
| Image-text retrieval | [remote_sensing_image_text_retrieval_2021_2026_uniform_chronological_verified.md](docs/remote_sensing_image_text_retrieval_2021_2026_uniform_chronological_verified.md) |
| Image captioning | [remote_sensing_image_captioning_2021_2026_uniform_chronological_verified.md](docs/remote_sensing_image_captioning_2021_2026_uniform_chronological_verified.md) |
| Single-image VQA | [remote_sensing_single_image_vqa_2021_2026_uniform_format.md](docs/remote_sensing_single_image_vqa_2021_2026_uniform_format.md) |
| Text-aware scene classification | [rs_single_image_text_aware_scene_classification.md](docs/rs_single_image_text_aware_scene_classification.md) |
| Language-guided object detection | [rs_single_image_language_guided_remote_sensing_object_detection.md](docs/rs_single_image_language_guided_remote_sensing_object_detection.md) |
| Visual grounding / referring localization | [rs_single_image_visual_grounding_methods.md](docs/rs_single_image_visual_grounding_methods.md) |
| Referring and reasoning segmentation | [rs_single_image_referring_reasoning_segmentation.md](docs/rs_single_image_referring_reasoning_segmentation.md) |
| Language-guided segmentation | [rs_single_image_language_guided_remote_sensing_segmentation.md](docs/rs_single_image_language_guided_remote_sensing_segmentation.md) |
| Temporal vision-language papers | [remote_sensing_temporal_vision_language_2021_2026_preserve_all_reclassified_supplemented.md](docs/remote_sensing_temporal_vision_language_2021_2026_preserve_all_reclassified_supplemented.md) |
| Aerial video vision-language papers | [remote_sensing_aerial_video_vision_language_2021_2026_preserve_all_reclassified_supplemented.md](docs/remote_sensing_aerial_video_vision_language_2021_2026_preserve_all_reclassified_supplemented.md) |

## Spreadsheet Exports

| Topic | Spreadsheet |
|---|---|
| Text-aware scene classification | [rs_single_image_text_aware_scene_classification_table.xlsx](xml/rs_single_image_text_aware_scene_classification_table.xlsx) |
| Language-guided object detection | [rs_single_image_language_guided_remote_sensing_object_detection_table.xlsx](xml/rs_single_image_language_guided_remote_sensing_object_detection_table.xlsx) |
| Visual grounding / referring localization | [rs_single_image_visual_grounding_methods_table.xlsx](xml/rs_single_image_visual_grounding_methods_table.xlsx) |
| Referring and reasoning segmentation | [rs_single_image_referring_reasoning_segmentation_table.xlsx](xml/rs_single_image_referring_reasoning_segmentation_table.xlsx) |
| Language-guided segmentation | [rs_single_image_language_guided_remote_sensing_segmentation_table.xlsx](xml/rs_single_image_language_guided_remote_sensing_segmentation_table.xlsx) |

## Record Format

Most Markdown records use the following format:

````markdown
**1. Paper Title,** ***Venue Year***
- Paper: paper link
- Code: code link or None
- Note: short scope note
```bibtex
@article{citation_key,
  title={...},
  author={...},
  journal={...},
  year={...}
}
```
````

Spreadsheet exports generally include:

- `No`
- `SourceOrder`
- `OriginalNo`
- `Method`
- `Title`
- `HeadingTitle`
- `Venue`
- `Year`
- `Paper`
- `Code`
- `Note`
- `EntryType`
- `CitationKey`
- `Authors`
- `Publication`
- `DOI`
- `BibTeX`

## Curation Notes

- Records are organized chronologically when possible.
- Within the same year, some lists are alphabetized by title, while others preserve the latest manually curated order.
- `None` or blank code links mean that no stable public implementation was recorded at the time of curation.
- Some broader foundation-model, benchmark, review, or application papers are retained when they provide relevant vision-language evaluation or task framing.
- Bibliographic metadata should be checked against the official paper page before formal citation.

## Suggested Repository Rename

If this project is moved out of its original fork history into a new repository, the recommended name is:

```text
RS-VL-Paper-Awesome
```

Alternative names:

- `Remote-Sensing-Vision-Language-Papers`
- `Awesome-RS-Vision-Language`
- `RS-Vision-Language-Survey`

`RS-VL-Paper-Awesome` is the selected name because it is concise, recognizable, and clearly signals a curated literature collection.

## Disclaimer

This repository is a literature curation resource. It does not claim ownership of the listed papers, codebases, or datasets. Please cite the original authors and official publications when using any referenced work.
