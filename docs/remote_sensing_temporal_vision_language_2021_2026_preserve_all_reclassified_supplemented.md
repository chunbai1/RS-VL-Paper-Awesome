# Remote Sensing Temporal Vision–Language Papers, 2021–Present

> Corrected reclassification completed on 2026-07-31.
>
> **Preservation rule:** all **127** records in the original main list and all **11** records in the original high-relevance candidate section are retained. No uncertain record is deleted. Records with unresolved metadata remain in the corresponding task category, and the uncertainty is preserved in the BibTeX `note` field.
>
> **Supplement rule:** a paper is marked as supplemented only when its normalized full title does not occur anywhere among the original **138** records.

## Statistics

- Original main records retained: **127**
- Original candidate records retained: **11**
- Genuinely supplemented records: **15**
- Total records in this file: **153**

## Task Definitions

1. **遥感变化分类**：输入前后时相影像或时间序列，文本类别、语言提示或视觉–语言语义参与整体变化类别判定。
2. **遥感变化检索**：使用自然语言检索符合描述的双时相影像对或遥感时间序列。
3. **语言引导或开放词汇变化定位**：主要输出边界框。
4. **语言引导或开放词汇变化检测**：主要输出像素级变化掩码。
5. **Change Caption**：根据双时相或多时相影像生成自然语言变化描述。
6. **Change QA**：根据时序影像和自然语言问题生成答案。
7. **统一模型或多任务模型**：在共享模型中联合处理检测、定位、分类、计数、字幕、问答或对话等两项及以上任务。


## 1. 遥感变化分类

**1. Weakly Supervised CLIP Outperforms a 7B Open-Source Vision–Language Model on Bi-Temporal Satellite Change Classification,** ***Research Square 2026***
- Paper: https://doi.org/10.21203/rs.3.rs-9997769/v1
- Code: -
```bibtex
@article{sajid2026weakly,
  title={Weakly Supervised CLIP Outperforms a 7B Open-Source Vision--Language Model on Bi-Temporal Satellite Change Classification},
  author={Sajid, Salman},
  journal={Research Square},
  year={2026},
  doi={10.21203/rs.3.rs-9997769/v1}
}
```

Zero shot classification for change detection in satellite imagery
@inproceedings{komurcu2024zero,
  title={Zero shot classification for change detection in satellite imagery},
  author={K{\"o}m{\"u}rc{\"u}, K{\"u}r{\c{s}}at and Petkevi{\v{c}}ius, Linas},
  booktitle={2024 IEEE 11th Workshop on Advances in Information, Electronic and Electrical Engineering (AIEEE)},
  pages={1--6},
  year={2024},
  organization={IEEE}
}


## 2. 遥感变化检索

**1. Text Mining from Free Unstructured Text: An Experiment of Time Series Retrieval for Volcano Monitoring,** ***Applied Sciences 2022***
- Paper: https://doi.org/10.3390/app12073503
- Code: -
```bibtex
@article{textminingfromfree2022,
  title={Text Mining from Free Unstructured Text: An Experiment of Time Series Retrieval for Volcano Monitoring},
  journal={Applied Sciences},
  year={2022},
  url={https://doi.org/10.3390/app12073503},
  note={Verified | Retrieves satellite image time series from free-form text descriptions for volcano monitoring; retained as an early text-driven temporal retrieval paper.}
}
```

**2. Towards a Multimodal Framework for Remote Sensing Image Change Retrieval and Captioning,** ***Discovery Science 2024***
- Paper: https://arxiv.org/abs/2406.13424
- Code: https://github.com/Chen-Yang-Liu/ChangeRetCap
```bibtex
@inproceedings{towardsmultimodalframeworkremote2024,
  title={Towards a Multimodal Framework for Remote Sensing Image Change Retrieval and Captioning},
  booktitle={Discovery Science},
  year={2024},
  url={https://arxiv.org/abs/2406.13424},
  note={Verified | ChangeRetCap jointly supports text-driven retrieval of bi-temporal image pairs and change-caption generation.}
}
```

**3. Self-Supervised Cross-Modal Text–Image Time Series Retrieval in Remote Sensing,** ***arXiv 2025***
- Paper: https://arxiv.org/abs/2501.05376
- Code: -
```bibtex
@article{selfsupervisedcrossmodal2025,
  title={Self-Supervised Cross-Modal Text–Image Time Series Retrieval in Remote Sensing},
  journal={arXiv},
  year={2025},
  url={https://arxiv.org/abs/2501.05376},
  note={Stable preprint | Text-ITSR aligns textual queries with remote sensing image time series through self-supervised temporal representation learning.}
}
```

## 3. 语言引导或开放词汇变化定位（Box 输出）

> 当前原始清单及本次补充检索中没有发现以该输出形式作为唯一核心任务的独立论文；相关能力可能作为统一模型的子任务出现。

## 4. 语言引导或开放词汇变化检测（Mask 输出）

**1. A Novel Change Detection Method Based on Visual Language from High-Resolution Remote Sensing Images,** ***IEEE Journal of Selected Topics in Applied Earth Observations and Remote Sensing 2024***
- Paper: https://search.crossref.org/?q=A%20Novel%20Change%20Detection%20Method%20Based%20on%20Visual%20Language%20from%20High-Resolution%20Remote%20Sensing%20Images
- Code: -
```bibtex
@article{qiu2024novel,
  title={A novel change detection method based on visual language from high-resolution remote sensing images},
  author={Qiu, Junlong and Liu, Wei and Zhang, Hui and Li, Erzhu and Zhang, Lianpeng and Li, Xing},
  journal={IEEE Journal of Selected Topics in Applied Earth Observations and Remote Sensing},
  volume={18},
  pages={4554--4567},
  year={2024},
  publisher={IEEE}
}
```

**2. ChangeCLIP: Remote Sensing Change Detection with Multimodal Vision-Language Representation Learning,** ***ISPRS JPRS 2024***
- Paper: https://search.crossref.org/?q=ChangeCLIP%3A+Remote+Sensing+Change+Detection+with+Multimodal+Vision-Language+Representation+Learning
- Code: -
```bibtex
@article{changeclipremotesensingchange2024,
  title={ChangeCLIP: Remote Sensing Change Detection with Multimodal Vision-Language Representation Learning},
  journal={ISPRS JPRS},
  year={2024},
  url={https://search.crossref.org/?q=ChangeCLIP%3A+Remote+Sensing+Change+Detection+with+Multimodal+Vision-Language+Representation+Learning},
  note={Verified | Uses CLIP-style image-text representation learning to enhance binary and semantic change detection.}
}
```

**3. Vision-Language Joint Learning for Box-Supervised Change Detection in Remote Sensing,** ***Venue to be verified 2024***
- Paper: https://search.crossref.org/?q=Vision-Language+Joint+Learning+for+Box-Supervised+Change+Detection+in+Remote+Sensing
- Code: -
```bibtex
@article{visionlanguagejointlearning2024,
  title={Vision-Language Joint Learning for Box-Supervised Change Detection in Remote Sensing},
  journal={Venue to be verified},
  year={2024},
  url={https://search.crossref.org/?q=Vision-Language+Joint+Learning+for+Box-Supervised+Change+Detection+in+Remote+Sensing},
  note={Provisional | Language-enhanced weakly supervised change detection candidate; exact venue and unique primary record require verification.}
}
```

**4. A Remote Sensing Change Detection Network Using Visual-Prompt Enhanced CLIP,** ***IEEE Geoscience and Remote Sensing Letters 2025***
- Paper: https://ieeexplore.ieee.org/search/searchresult.jsp?queryText=A%20Remote%20Sensing%20Change%20Detection%20Network%20Using%20Visual-Prompt%20Enhanced%20CLIP
- Code: -
```bibtex
@article{liu2025remote,
  title={A remote sensing change detection network using visual-prompt enhanced CLIP},
  author={Liu, Yuhao and Zheng, Zhiyong and Hang, Renlong},
  journal={IEEE Geoscience and Remote Sensing Letters},
  year={2025},
  publisher={IEEE}
}
```

**5. AdaptVFMs-RSCD: Advancing Remote Sensing Change Detection from Binary to Semantic with SAM and CLIP,** ***ISPRS Journal of Photogrammetry and Remote Sensing 2025***
- Paper: https://search.crossref.org/?q=AdaptVFMs-RSCD%20Advancing%20Remote%20Sensing%20Change%20Detection%20from%20Binary%20to%20Semantic%20with%20SAM%20and%20CLIP
- Code: -
```bibtex
@article{jiang2025adaptvfms,
  title={AdaptVFMs-RSCD: Advancing Remote Sensing Change Detection from binary to semantic with SAM and CLIP},
  author={Jiang, Wandong and Sun, Yuli and Lei, Lin and Kuang, Gangyao and Ji, Kefeng},
  journal={ISPRS Journal of Photogrammetry and Remote Sensing},
  volume={230},
  pages={304--317},
  year={2025},
  publisher={Elsevier}
}
```

**6. Change Knowledge-Guided Vision-Language Remote Sensing Change Detection,** ***IEEE Transactions on Geoscience and Remote Sensing 2025***
- Paper: https://ieeexplore.ieee.org/search/searchresult.jsp?queryText=Change%20Knowledge-Guided%20Vision-Language%20Remote%20Sensing%20Change%20Detection
- Code: -
```bibtex
@article{wang2025change,
  title={Change knowledge-guided vision-language remote sensing change detection},
  author={Wang, Jiahao and Liu, Fang and Jiao, Licheng and Wang, Hao and Li, Shuo and Li, Lingling and Chen, Puhua and Liu, Xu and Ma, Wenping},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  year={2025},
  publisher={IEEE}
}
```

**7. CLIP-Based Content-Aware Change Detection for Bi-Temporal Remote Sensing Imagery,** ***Venue to be verified 2025***
- Paper: https://search.crossref.org/?q=CLIP-Based+Content-Aware+Change+Detection+for+Bi-Temporal+Remote+Sensing+Imagery
- Code: -
```bibtex
@article{clipbasedcontentaware2025,
  title={CLIP-Based Content-Aware Change Detection for Bi-Temporal Remote Sensing Imagery},
  journal={Venue to be verified},
  year={2025},
  url={https://search.crossref.org/?q=CLIP-Based+Content-Aware+Change+Detection+for+Bi-Temporal+Remote+Sensing+Imagery},
  note={Provisional | Uses CLIP semantic representations to suppress pseudo-change and improve content-aware bi-temporal comparison.}
}
```

**8. Contrastive Vision-Language Learning for Zero-Shot Remote Sensing Change Detection,** ***Signal, Image and Video Processing 2025***
- Paper: https://search.crossref.org/?q=Contrastive%20Vision-Language%20Learning%20for%20Zero-Shot%20Remote%20Sensing%20Change%20Detection
- Code: -
```bibtex
@article{prajapati2025contrastive,
  title={Contrastive Vision-Language Learning for Zero-Shot Remote Sensing Change Detection: H. Prajapati, V. Patel},
  author={Prajapati, Himani and Patel, Vibha},
  journal={Signal, Image and Video Processing},
  volume={19},
  number={13},
  pages={1084},
  year={2025},
  publisher={Springer}
}
```

**9. Language-Guided Change Detection for High-Resolution Remote Sensing Imagery with Limited Labelled Data,** ***Venue to be verified 2025***
- Paper: https://search.crossref.org/?q=Language-Guided+Change+Detection+for+High-Resolution+Remote+Sensing+Imagery+with+Limited+Labelled+Data
- Code: -
```bibtex
@article{languageguidedchangedetection2025,
  title={Language-Guided Change Detection for High-Resolution Remote Sensing Imagery with Limited Labelled Data},
  journal={Venue to be verified},
  year={2025},
  url={https://search.crossref.org/?q=Language-Guided+Change+Detection+for+High-Resolution+Remote+Sensing+Imagery+with+Limited+Labelled+Data},
  note={Provisional | Uses textual category or change descriptions to guide limited-label change detection.}
}
```

**10. Language-Guided Semantic Clustering for Remote Sensing Change Detection,** ***Venue to be verified 2025***
- Paper: https://search.crossref.org/?q=Language-Guided+Semantic+Clustering+for+Remote+Sensing+Change+Detection
- Code: -
```bibtex
@article{languageguidedsemanticclustering2025,
  title={Language-Guided Semantic Clustering for Remote Sensing Change Detection},
  journal={Venue to be verified},
  year={2025},
  url={https://search.crossref.org/?q=Language-Guided+Semantic+Clustering+for+Remote+Sensing+Change+Detection},
  note={Provisional | Introduces language-derived semantic clustering to organize temporal differences and change categories.}
}
```

**11. MDS-Net: An Image-Text Enhanced Multimodal Dual-Branch Siamese Network for Remote Sensing Change Detection,** ***Venue to be verified 2025***
- Paper: https://search.crossref.org/?q=MDS-Net%3A+An+Image-Text+Enhanced+Multimodal+Dual-Branch+Siamese+Network+for+Remote+Sensing+Change+Detection
- Code: -
```bibtex
@article{mdsnetimagetext2025,
  title={MDS-Net: An Image-Text Enhanced Multimodal Dual-Branch Siamese Network for Remote Sensing Change Detection},
  journal={Venue to be verified},
  year={2025},
  url={https://search.crossref.org/?q=MDS-Net%3A+An+Image-Text+Enhanced+Multimodal+Dual-Branch+Siamese+Network+for+Remote+Sensing+Change+Detection},
  note={Provisional | Combines image-text semantic enhancement with a dual-branch Siamese change detector.}
}
```

**12. OV-CD: Open-Vocabulary Change Detection for VHR Remote Sensing Images,** ***arXiv 2025***
- Paper: https://arxiv.org/search/?query=OV-CD%3A+Open-Vocabulary+Change+Detection+for+VHR+Remote+Sensing+Images&searchtype=title
- Code: -
```bibtex
@article{ovcdopenvocabulary2025,
  title={OV-CD: Open-Vocabulary Change Detection for VHR Remote Sensing Images},
  journal={arXiv},
  year={2025},
  url={https://arxiv.org/search/?query=OV-CD%3A+Open-Vocabulary+Change+Detection+for+VHR+Remote+Sensing+Images&searchtype=title},
  note={Stable preprint | Formulates very-high-resolution change detection under an open-vocabulary category space.}
}
```

**13. Referring Change Detection in Remote Sensing Imagery,** ***arXiv 2025***
- Paper: https://arxiv.org/search/?query=Referring+Change+Detection+in+Remote+Sensing+Imagery&searchtype=title
- Code: -
```bibtex
@article{referringchangedetectionremote2025,
  title={Referring Change Detection in Remote Sensing Imagery},
  journal={arXiv},
  year={2025},
  url={https://arxiv.org/search/?query=Referring+Change+Detection+in+Remote+Sensing+Imagery&searchtype=title},
  note={Stable preprint | Introduces text-referred change detection, where a natural-language expression specifies which change region should be localized.}
}
```

**14. SCL: Towards Domain Generalization via Single-Temporal Multimodal Contrastive Learning for Remote Sensing Change Detection,** ***Venue to be verified 2025***
- Paper: https://search.crossref.org/?q=SCL%3A+Towards+Domain+Generalization+via+Single-Temporal+Multimodal+Contrastive+Learning+for+Remote+Sensing+Change+Detection
- Code: -
```bibtex
@article{scltowardsdomaingeneralization2025,
  title={SCL: Towards Domain Generalization via Single-Temporal Multimodal Contrastive Learning for Remote Sensing Change Detection},
  journal={Venue to be verified},
  year={2025},
  url={https://search.crossref.org/?q=SCL%3A+Towards+Domain+Generalization+via+Single-Temporal+Multimodal+Contrastive+Learning+for+Remote+Sensing+Change+Detection},
  note={Provisional | Uses multimodal contrastive learning from single-temporal data to improve cross-domain temporal change detection.}
}
```

**15. Semantic-CD: Remote Sensing Image Semantic Change Detection Towards Open-Vocabulary Setting,** ***arXiv 2025***
- Paper: https://arxiv.org/search/?query=Semantic-CD%3A+Remote+Sensing+Image+Semantic+Change+Detection+Towards+Open-Vocabulary+Setting&searchtype=title
- Code: -
```bibtex
@article{semanticcdremotesensing2025,
  title={Semantic-CD: Remote Sensing Image Semantic Change Detection Towards Open-Vocabulary Setting},
  journal={arXiv},
  year={2025},
  url={https://arxiv.org/search/?query=Semantic-CD%3A+Remote+Sensing+Image+Semantic+Change+Detection+Towards+Open-Vocabulary+Setting&searchtype=title},
  note={Stable preprint | Extends semantic change detection from a fixed label set to an open-vocabulary formulation.}
}
```

**16. TextSCD: Leveraging Text-Based Semantic Guidance for Remote Sensing Image Semantic Change Detection,** ***Venue to be verified 2025***
- Paper: https://search.crossref.org/?q=TextSCD%3A+Leveraging+Text-Based+Semantic+Guidance+for+Remote+Sensing+Image+Semantic+Change+Detection
- Code: -
```bibtex
@article{textscdleveragingtextbased2025,
  title={TextSCD: Leveraging Text-Based Semantic Guidance for Remote Sensing Image Semantic Change Detection},
  journal={Venue to be verified},
  year={2025},
  url={https://search.crossref.org/?q=TextSCD%3A+Leveraging+Text-Based+Semantic+Guidance+for+Remote+Sensing+Image+Semantic+Change+Detection},
  note={Provisional | Uses class text semantics to guide semantic change-mask prediction.}
}
```

**17. UniVCD: A New Method for Unsupervised Change Detection in the Open-Vocabulary Era,** ***arXiv 2025***
- Paper: https://arxiv.org/search/?query=UniVCD%3A+A+New+Method+for+Unsupervised+Change+Detection+in+the+Open-Vocabulary+Era&searchtype=title
- Code: https://github.com/zhuziqiang1228/UniVCD
```bibtex
@article{univcdnewmethodunsupervised2025,
  title={UniVCD: A New Method for Unsupervised Change Detection in the Open-Vocabulary Era},
  journal={arXiv},
  year={2025},
  url={https://arxiv.org/search/?query=UniVCD%3A+A+New+Method+for+Unsupervised+Change+Detection+in+the+Open-Vocabulary+Era&searchtype=title},
  note={Stable preprint | Combines unsupervised temporal comparison with open-vocabulary semantic recognition.}
}
```

**18. VLM-BCD: Unsupervised Building Change Detection,** ***Venue to be verified 2025***
- Paper: https://search.crossref.org/?q=VLM-BCD%3A+Unsupervised+Building+Change+Detection
- Code: -
```bibtex
@article{vlmbcdunsupervisedbuilding2025,
  title={VLM-BCD: Unsupervised Building Change Detection},
  journal={Venue to be verified},
  year={2025},
  url={https://search.crossref.org/?q=VLM-BCD%3A+Unsupervised+Building+Change+Detection},
  note={Provisional | Uses vision-language priors for unsupervised building-change segmentation.}
}
```

**19. AdaptOVCD: Test-Time Adaptation for Open-Vocabulary Remote Sensing Change Detection,** ***arXiv 2026***
- Paper: https://arxiv.org/search/?query=AdaptOVCD%3A+Test-Time+Adaptation+for+Open-Vocabulary+Remote+Sensing+Change+Detection&searchtype=title
- Code: -
```bibtex
@article{adaptovcdtesttimeadaptation2026,
  title={AdaptOVCD: Test-Time Adaptation for Open-Vocabulary Remote Sensing Change Detection},
  journal={arXiv},
  year={2026},
  url={https://arxiv.org/search/?query=AdaptOVCD%3A+Test-Time+Adaptation+for+Open-Vocabulary+Remote+Sensing+Change+Detection&searchtype=title},
  note={Stable preprint | Adapts open-vocabulary change detectors at test time to unseen scenes and label spaces.}
}
```

**20. Change-LISA: Language-Guided Reasoning for Remote Sensing Change Detection,** ***IEEE TGRS 2026***
- Paper: https://ieeexplore.ieee.org/search/searchresult.jsp?newsearch=true&queryText=Change-LISA%3A+Language-Guided+Reasoning+for+Remote+Sensing+Change+Detection
- Code: -
```bibtex
@article{changelisalanguageguided2026,
  title={Change-LISA: Language-Guided Reasoning for Remote Sensing Change Detection},
  journal={IEEE TGRS},
  year={2026},
  url={https://ieeexplore.ieee.org/search/searchresult.jsp?newsearch=true&queryText=Change-LISA%3A+Language-Guided+Reasoning+for+Remote+Sensing+Change+Detection},
  note={Verified | Uses language-guided reasoning to identify and segment semantically specified changes in bi-temporal imagery.}
}
```

**21. ChangeDINO: Bi-Level Feature Entanglement Network for Remote Sensing Change Detection with Vision-Language Prior,** ***Venue to be verified 2026***
- Paper: https://search.crossref.org/?q=ChangeDINO%3A+Bi-Level+Feature+Entanglement+Network+for+Remote+Sensing+Change+Detection+with+Vision-Language+Prior
- Code: -
```bibtex
@article{changedinobilevelfeature2026,
  title={ChangeDINO: Bi-Level Feature Entanglement Network for Remote Sensing Change Detection with Vision-Language Prior},
  journal={Venue to be verified},
  year={2026},
  url={https://search.crossref.org/?q=ChangeDINO%3A+Bi-Level+Feature+Entanglement+Network+for+Remote+Sensing+Change+Detection+with+Vision-Language+Prior},
  note={Provisional | Uses vision-language priors together with bi-level temporal feature interaction.}
}
```

**22. ChangeFine: Fine-Grained Change Detection from Remote-Sensing Imagery Based on Contrastive Prompt Learning with SAM-CLIP,** ***Venue to be verified 2026***
- Paper: https://search.crossref.org/?q=ChangeFine%3A+Fine-Grained+Change+Detection+from+Remote-Sensing+Imagery+Based+on+Contrastive+Prompt+Learning+with+SAM-CLIP
- Code: -
```bibtex
@article{changefinefinegrainedchange2026,
  title={ChangeFine: Fine-Grained Change Detection from Remote-Sensing Imagery Based on Contrastive Prompt Learning with SAM-CLIP},
  journal={Venue to be verified},
  year={2026},
  url={https://search.crossref.org/?q=ChangeFine%3A+Fine-Grained+Change+Detection+from+Remote-Sensing+Imagery+Based+on+Contrastive+Prompt+Learning+with+SAM-CLIP},
  note={Provisional | Combines SAM, CLIP, and contrastive prompt learning for fine-grained change masks.}
}
```

**23. ChangeVLM: A Language-Guided Semantic Alignment Framework for Binary Remote Sensing Change Detection,** ***Venue to be verified 2026***
- Paper: https://search.crossref.org/?q=ChangeVLM%3A+A+Language-Guided+Semantic+Alignment+Framework+for+Binary+Remote+Sensing+Change+Detection
- Code: -
```bibtex
@article{changevlmlanguageguidedsemantic2026,
  title={ChangeVLM: A Language-Guided Semantic Alignment Framework for Binary Remote Sensing Change Detection},
  journal={Venue to be verified},
  year={2026},
  url={https://search.crossref.org/?q=ChangeVLM%3A+A+Language-Guided+Semantic+Alignment+Framework+for+Binary+Remote+Sensing+Change+Detection},
  note={Provisional | Uses natural-language semantic alignment to improve binary change discrimination.}
}
```

**24. CoRegOVCD: Co-Regional Regularization for Open-Vocabulary Change Detection,** ***arXiv 2026***
- Paper: https://arxiv.org/search/?query=CoRegOVCD%3A+Co-Regional+Regularization+for+Open-Vocabulary+Change+Detection&searchtype=title
- Code: -
```bibtex
@article{coregovcdcoregionalregularization2026,
  title={CoRegOVCD: Co-Regional Regularization for Open-Vocabulary Change Detection},
  journal={arXiv},
  year={2026},
  url={https://arxiv.org/search/?query=CoRegOVCD%3A+Co-Regional+Regularization+for+Open-Vocabulary+Change+Detection&searchtype=title},
  note={Stable preprint | Introduces co-regional consistency constraints for open-vocabulary temporal segmentation.}
}
```

**25. CSD-Net: Content–Style Decoupling with Exploratory MLLM-Guided Refinement for Robust Change Detection,** ***Venue to be verified 2026***
- Paper: https://search.crossref.org/?q=CSD-Net%3A+Content%E2%80%93Style+Decoupling+with+Exploratory+MLLM-Guided+Refinement+for+Robust+Change+Detection
- Code: -
```bibtex
@article{csdnetcontentstyledecoupling2026,
  title={CSD-Net: Content–Style Decoupling with Exploratory MLLM-Guided Refinement for Robust Change Detection},
  journal={Venue to be verified},
  year={2026},
  url={https://search.crossref.org/?q=CSD-Net%3A+Content%E2%80%93Style+Decoupling+with+Exploratory+MLLM-Guided+Refinement+for+Robust+Change+Detection},
  note={Provisional | Uses MLLM-guided refinement to separate content changes from style and acquisition variations.}
}
```

**26. DynamicEarth: How Far Are We from Open-Vocabulary Change Detection?,** ***AAAI 2026***
- Paper: https://ojs.aaai.org/index.php/AAAI/article/view/37554
- Code: https://github.com/earth-insights/DynamicEarth
```bibtex
@inproceedings{dynamicearthhowfarare2026,
  title={DynamicEarth: How Far Are We from Open-Vocabulary Change Detection?},
  booktitle={AAAI},
  year={2026},
  url={https://ojs.aaai.org/index.php/AAAI/article/view/37554},
  note={Verified | Introduces a systematic open-vocabulary change-detection benchmark and baseline for dynamic Earth observation.}
}
```

**27. Exploring LLM-Driven Textual Augmentation for Image-Level Weakly Supervised Remote Sensing Change Detection,** ***Venue to be verified 2026***
- Paper: https://search.crossref.org/?q=Exploring+LLM-Driven+Textual+Augmentation+for+Image-Level+Weakly+Supervised+Remote+Sensing+Change+Detection
- Code: -
```bibtex
@article{exploringllmdriventextual2026,
  title={Exploring LLM-Driven Textual Augmentation for Image-Level Weakly Supervised Remote Sensing Change Detection},
  journal={Venue to be verified},
  year={2026},
  url={https://search.crossref.org/?q=Exploring+LLM-Driven+Textual+Augmentation+for+Image-Level+Weakly+Supervised+Remote+Sensing+Change+Detection},
  note={Provisional | Uses LLM-generated semantic descriptions to improve image-level weakly supervised change localization.}
}
```

**28. Language-Guided Adaptive Spatial–Frequency-Aware Network for Remote Sensing Change Detection,** ***Venue to be verified 2026***
- Paper: https://search.crossref.org/?q=Language-Guided+Adaptive+Spatial%E2%80%93Frequency-Aware+Network+for+Remote+Sensing+Change+Detection
- Code: -
```bibtex
@article{languageguidedadaptivespatialfrequen2026,
  title={Language-Guided Adaptive Spatial–Frequency-Aware Network for Remote Sensing Change Detection},
  journal={Venue to be verified},
  year={2026},
  url={https://search.crossref.org/?q=Language-Guided+Adaptive+Spatial%E2%80%93Frequency-Aware+Network+for+Remote+Sensing+Change+Detection},
  note={Provisional | Uses language-conditioned spatial and frequency modulation for temporal feature comparison.}
}
```

**29. Language-Guided Contrastive Learning and Difference Enhancement for Semantic Change Detection in Remote Sensing Images,** ***Venue to be verified 2026***
- Paper: https://search.crossref.org/?q=Language-Guided+Contrastive+Learning+and+Difference+Enhancement+for+Semantic+Change+Detection+in+Remote+Sensing+Images
- Code: -
```bibtex
@article{languageguidedcontrastivelearning2026,
  title={Language-Guided Contrastive Learning and Difference Enhancement for Semantic Change Detection in Remote Sensing Images},
  journal={Venue to be verified},
  year={2026},
  url={https://search.crossref.org/?q=Language-Guided+Contrastive+Learning+and+Difference+Enhancement+for+Semantic+Change+Detection+in+Remote+Sensing+Images},
  note={Provisional | Combines textual semantic supervision, contrastive learning, and enhanced temporal differences.}
}
```

**30. MemOVCD: Training-Free Open-Vocabulary Change Detection via Cross-Temporal Memory Reasoning and Global-Local Adaptive Rectification,** ***arXiv 2026***
- Paper: https://arxiv.org/abs/2604.26774
- Code: -
```bibtex
@article{kuang2026memovcd,
  title={MemOVCD: Training-Free Open-Vocabulary Change Detection via Cross-Temporal Memory Reasoning and Global-Local Adaptive Rectification},
  author={Kuang, Zuzheng and Chang, Honghao and Liang, Boqiang and Wang, Haoqian and He, Lijun and Li, Fan and Bi, Haixia},
  journal={arXiv preprint arXiv:2604.26774},
  year={2026}
}
```

**31. MGCR-Net: Multimodal Graph-Conditioned Vision-Language Reconstruction Network for Remote Sensing Change Detection,** ***Venue to be verified 2026***
- Paper: https://search.crossref.org/?q=MGCR-Net%3A+Multimodal+Graph-Conditioned+Vision-Language+Reconstruction+Network+for+Remote+Sensing+Change+Detection
- Code: -
```bibtex
@article{mgcrnetmultimodalgraph2026,
  title={MGCR-Net: Multimodal Graph-Conditioned Vision-Language Reconstruction Network for Remote Sensing Change Detection},
  journal={Venue to be verified},
  year={2026},
  url={https://search.crossref.org/?q=MGCR-Net%3A+Multimodal+Graph-Conditioned+Vision-Language+Reconstruction+Network+for+Remote+Sensing+Change+Detection},
  note={Provisional | Uses graph-conditioned multimodal reconstruction to inject language semantics into change-mask prediction.}
}
```

**32. OmniCD: A Unified Open-Vocabulary Change Detection Framework,** ***arXiv 2026***
- Paper: https://arxiv.org/search/?query=OmniCD%3A+A+Unified+Open-Vocabulary+Change+Detection+Framework&searchtype=title
- Code: -
```bibtex
@article{omnicdunifiedopenvocabulary2026,
  title={OmniCD: A Unified Open-Vocabulary Change Detection Framework},
  journal={arXiv},
  year={2026},
  url={https://arxiv.org/search/?query=OmniCD%3A+A+Unified+Open-Vocabulary+Change+Detection+Framework&searchtype=title},
  note={Stable preprint | Unified open-vocabulary temporal segmentation candidate supporting broad change concepts.}
}
```

**33. OmniOVCD: Streamlining Open-Vocabulary Change Detection with SAM 3,** ***arXiv 2026***
- Paper: https://arxiv.org/search/?query=OmniOVCD%3A+Streamlining+Open-Vocabulary+Change+Detection+with+SAM+3&searchtype=title
- Code: -
```bibtex
@article{omniovcdstreamliningopenvocabulary2026,
  title={OmniOVCD: Streamlining Open-Vocabulary Change Detection with SAM 3},
  journal={arXiv},
  year={2026},
  url={https://arxiv.org/search/?query=OmniOVCD%3A+Streamlining+Open-Vocabulary+Change+Detection+with+SAM+3&searchtype=title},
  note={Stable preprint | Uses SAM 3 concept prompting to simplify open-vocabulary change-mask generation.}
}
```

**34. Open-Vocabulary Change Detection in Remote Sensing Using Synthetic Visual-Language Examples,** ***CVPR Workshops 2026***
- Paper: https://search.crossref.org/?q=Open-Vocabulary+Change+Detection+in+Remote+Sensing+Using+Synthetic+Visual-Language+Examples
- Code: -
```bibtex
@inproceedings{openvocabularychangedetection2026,
  title={Open-Vocabulary Change Detection in Remote Sensing Using Synthetic Visual-Language Examples},
  booktitle={CVPR Workshops},
  year={2026},
  url={https://search.crossref.org/?q=Open-Vocabulary+Change+Detection+in+Remote+Sensing+Using+Synthetic+Visual-Language+Examples},
  note={Verified | Uses synthetic visual-language examples to improve open-vocabulary temporal change recognition; retained because change detection, not image generation, is the evaluated output.}
}
```

**35. OpenDPR: Open-Vocabulary Change Detection via Vision-Centric Diffusion-Guided Prototype Retrieval for Remote Sensing Imagery,** ***CVPR 2026***
- Paper: https://openaccess.thecvf.com/content/CVPR2026/html/
- Code: -
```bibtex
@inproceedings{opendpropenvocabularychange2026,
  title={OpenDPR: Open-Vocabulary Change Detection via Vision-Centric Diffusion-Guided Prototype Retrieval for Remote Sensing Imagery},
  booktitle={CVPR},
  year={2026},
  url={https://openaccess.thecvf.com/content/CVPR2026/html/},
  note={Verified | Uses diffusion-guided prototype retrieval and vision-centric matching for open-vocabulary change segmentation.}
}
```

**36. PromptHSI-CD: A Land-Cover Category Prompt-Guided Method for Hyperspectral Change Detection,** ***Venue to be verified 2026***
- Paper: https://search.crossref.org/?q=PromptHSI-CD%3A+A+Land-Cover+Category+Prompt-Guided+Method+for+Hyperspectral+Change+Detection
- Code: -
```bibtex
@article{prompthsicdlandcover2026,
  title={PromptHSI-CD: A Land-Cover Category Prompt-Guided Method for Hyperspectral Change Detection},
  journal={Venue to be verified},
  year={2026},
  url={https://search.crossref.org/?q=PromptHSI-CD%3A+A+Land-Cover+Category+Prompt-Guided+Method+for+Hyperspectral+Change+Detection},
  note={Provisional | Uses land-cover category prompts to guide hyperspectral semantic change detection.}
}
```

**37. Seg2Change: Converting Open-Vocabulary Segmentation into Open-Vocabulary Change Detection,** ***arXiv 2026***
- Paper: https://arxiv.org/search/?query=Seg2Change%3A+Converting+Open-Vocabulary+Segmentation+into+Open-Vocabulary+Change+Detection&searchtype=title
- Code: -
```bibtex
@article{seg2changeconvertingopenvocabulary2026,
  title={Seg2Change: Converting Open-Vocabulary Segmentation into Open-Vocabulary Change Detection},
  journal={arXiv},
  year={2026},
  url={https://arxiv.org/search/?query=Seg2Change%3A+Converting+Open-Vocabulary+Segmentation+into+Open-Vocabulary+Change+Detection&searchtype=title},
  note={Stable preprint | Transfers open-vocabulary single-image segmentation knowledge into bi-temporal change detection.}
}
```

**38. SegChange-R1: Reinforcement Reasoning for Open-Vocabulary Remote Sensing Change Segmentation,** ***arXiv 2026***
- Paper: https://arxiv.org/search/?query=SegChange-R1%3A+Reinforcement+Reasoning+for+Open-Vocabulary+Remote+Sensing+Change+Segmentation&searchtype=title
- Code: -
```bibtex
@article{segchanger1reinforcementreasoning2026,
  title={SegChange-R1: Reinforcement Reasoning for Open-Vocabulary Remote Sensing Change Segmentation},
  journal={arXiv},
  year={2026},
  url={https://arxiv.org/search/?query=SegChange-R1%3A+Reinforcement+Reasoning+for+Open-Vocabulary+Remote+Sensing+Change+Segmentation&searchtype=title},
  note={Stable preprint | Uses reasoning-oriented optimization for semantic change segmentation.}
}
```

**39. Semi-Supervised Building Change Detection from Bitemporal Remote Sensing Images Leveraging Visual–Language Models and Consistency Learning,** ***Venue to be verified 2026***
- Paper: https://search.crossref.org/?q=Semi-Supervised+Building+Change+Detection+from+Bitemporal+Remote+Sensing+Images+Leveraging+Visual%E2%80%93Language+Models+and+Consistency+Learning
- Code: -
```bibtex
@article{semisupervisedbuildingchange2026,
  title={Semi-Supervised Building Change Detection from Bitemporal Remote Sensing Images Leveraging Visual–Language Models and Consistency Learning},
  journal={Venue to be verified},
  year={2026},
  url={https://search.crossref.org/?q=Semi-Supervised+Building+Change+Detection+from+Bitemporal+Remote+Sensing+Images+Leveraging+Visual%E2%80%93Language+Models+and+Consistency+Learning},
  note={Provisional | Uses VLM semantic knowledge and consistency regularization under limited change annotations.}
}
```

**40. TextMCD: A Mask-Classification Change Detection Network with Multimodal Vision–Language Supervision,** ***Venue to be verified 2026***
- Paper: https://search.crossref.org/?q=TextMCD%3A+A+Mask-Classification+Change+Detection+Network+with+Multimodal+Vision%E2%80%93Language+Supervision
- Code: -
```bibtex
@article{textmcdmaskclassificationchange2026,
  title={TextMCD: A Mask-Classification Change Detection Network with Multimodal Vision–Language Supervision},
  journal={Venue to be verified},
  year={2026},
  url={https://search.crossref.org/?q=TextMCD%3A+A+Mask-Classification+Change+Detection+Network+with+Multimodal+Vision%E2%80%93Language+Supervision},
  note={Provisional | Applies text-supervised mask classification to temporal change detection.}
}
```

**41. TGDAnet: Text-Guided Domain Adaptation Network for Hyperspectral Binary Change Detection,** ***Venue to be verified 2026***
- Paper: https://search.crossref.org/?q=TGDAnet%3A+Text-Guided+Domain+Adaptation+Network+for+Hyperspectral+Binary+Change+Detection
- Code: -
```bibtex
@article{tgdanettextguideddomain2026,
  title={TGDAnet: Text-Guided Domain Adaptation Network for Hyperspectral Binary Change Detection},
  journal={Venue to be verified},
  year={2026},
  url={https://search.crossref.org/?q=TGDAnet%3A+Text-Guided+Domain+Adaptation+Network+for+Hyperspectral+Binary+Change+Detection},
  note={Provisional | Uses textual semantic guidance to adapt hyperspectral change detectors across domains.}
}
```

**42. ViLaCD-R1: Vision-Language Reinforcement Learning for Remote Sensing Change Detection,** ***arXiv 2026***
- Paper: https://arxiv.org/search/?query=ViLaCD-R1%3A+Vision-Language+Reinforcement+Learning+for+Remote+Sensing+Change+Detection&searchtype=title
- Code: -
```bibtex
@article{vilacdr1visionlanguage2026,
  title={ViLaCD-R1: Vision-Language Reinforcement Learning for Remote Sensing Change Detection},
  journal={arXiv},
  year={2026},
  url={https://arxiv.org/search/?query=ViLaCD-R1%3A+Vision-Language+Reinforcement+Learning+for+Remote+Sensing+Change+Detection&searchtype=title},
  note={Stable preprint | Uses a vision-language reasoning policy and reinforcement optimization for change segmentation.}
}
```

**43. WFCDCLIP: A CLIP-Based Framework for Weakly Supervised Farmland Change Detection,** ***Venue to be verified 2026***
- Paper: https://search.crossref.org/?q=WFCDCLIP%3A+A+CLIP-Based+Framework+for+Weakly+Supervised+Farmland+Change+Detection
- Code: -
```bibtex
@article{wfcdclipclipbasedframework2026,
  title={WFCDCLIP: A CLIP-Based Framework for Weakly Supervised Farmland Change Detection},
  journal={Venue to be verified},
  year={2026},
  url={https://search.crossref.org/?q=WFCDCLIP%3A+A+CLIP-Based+Framework+for+Weakly+Supervised+Farmland+Change+Detection},
  note={Provisional | Uses CLIP category semantics for weakly supervised farmland-change localization.}
}
```

An Open-Source Benchmark and Baseline for Multi-temporal Referring Segmentation
@article{li2026open,
  title={An Open-Source Benchmark and Baseline for Multi-temporal Referring Segmentation},
  author={Li, Bingyu and Zhang, Da and Huo, Tao and Zhao, Zhiyuan and Gao, Junyu and Li, Xuelong},
  journal={arXiv preprint arXiv:2606.00987},
  year={2026}
}

## 5. Change Caption
Training Visual Language Models with Object Detection: Grounded Change Descriptions in Satellite Images
@inproceedings{prado2024training,
  title={Training Visual Language Models with Object Detection: Grounded Change Descriptions in Satellite Images},
  author={Prado, Jo{\~a}o Luis and Montariol, Syrielle and Castillo-Navarro, Javiera and Tuia, Devis and Bosselut, Antoine},
  booktitle={IGARSS 2024-2024 IEEE International Geoscience and Remote Sensing Symposium},
  pages={2745--2749},
  year={2024},
  organization={IEEE}
}

**1. Captioning Changes in Bi-Temporal Remote Sensing Images,** ***IEEE IGARSS 2021***
- Paper: https://ieeexplore.ieee.org/search/searchresult.jsp?newsearch=true&queryText=Captioning+Changes+in+Bi-Temporal+Remote+Sensing+Images
- Code: -
```bibtex
@inproceedings{captioningchangesbitemporal2021,
  title={Captioning Changes in Bi-Temporal Remote Sensing Images},
  booktitle={IEEE IGARSS},
  year={2021},
  url={https://ieeexplore.ieee.org/search/searchresult.jsp?newsearch=true&queryText=Captioning+Changes+in+Bi-Temporal+Remote+Sensing+Images},
  note={Verified | Early dedicated bi-temporal change-captioning model using CNN image encoding and recurrent text decoding.}
}
```

**2. Change Captioning: A New Paradigm for Multitemporal Remote Sensing Image Analysis,** ***IEEE TGRS 2022***
- Paper: https://ieeexplore.ieee.org/search/searchresult.jsp?newsearch=true&queryText=Change+Captioning%3A+A+New+Paradigm+for+Multitemporal+Remote+Sensing+Image+Analysis
- Code: -
```bibtex
@article{changecaptioningnewparadigm2022,
  title={Change Captioning: A New Paradigm for Multitemporal Remote Sensing Image Analysis},
  journal={IEEE TGRS},
  year={2022},
  url={https://ieeexplore.ieee.org/search/searchresult.jsp?newsearch=true&queryText=Change+Captioning%3A+A+New+Paradigm+for+Multitemporal+Remote+Sensing+Image+Analysis},
  note={Verified | Formalizes remote sensing change captioning and introduces early DUBAI-CCD and LEVIR-CC benchmarks.}
}
```

**3. Remote Sensing Image Change Captioning with Dual-Branch Transformers: A New Method and a Large-Scale Dataset,** ***IEEE TGRS 2022***
- Paper: https://ieeexplore.ieee.org/search/searchresult.jsp?newsearch=true&queryText=Remote+Sensing+Image+Change+Captioning+with+Dual-Branch+Transformers%3A+A+New+Method+and+a+Large-Scale+Dataset
- Code: https://github.com/Chen-Yang-Liu/RSICC
```bibtex
@article{remotesensingimagechange2022,
  title={Remote Sensing Image Change Captioning with Dual-Branch Transformers: A New Method and a Large-Scale Dataset},
  journal={IEEE TGRS},
  year={2022},
  url={https://ieeexplore.ieee.org/search/searchresult.jsp?newsearch=true&queryText=Remote+Sensing+Image+Change+Captioning+with+Dual-Branch+Transformers%3A+A+New+Method+and+a+Large-Scale+Dataset},
  note={Verified | Introduces RSICCformer and a large-scale bi-temporal change-captioning dataset.}
}
```

**4. A Decoupling Paradigm with Prompt Learning for Remote Sensing Image Change Captioning,** ***IEEE TGRS 2023***
- Paper: https://ieeexplore.ieee.org/search/searchresult.jsp?newsearch=true&queryText=A+Decoupling+Paradigm+with+Prompt+Learning+for+Remote+Sensing+Image+Change+Captioning
- Code: -
```bibtex
@article{decouplingparadigmpromptlearning2023,
  title={A Decoupling Paradigm with Prompt Learning for Remote Sensing Image Change Captioning},
  journal={IEEE TGRS},
  year={2023},
  url={https://ieeexplore.ieee.org/search/searchresult.jsp?newsearch=true&queryText=A+Decoupling+Paradigm+with+Prompt+Learning+for+Remote+Sensing+Image+Change+Captioning},
  note={Verified | PromptCC decouples change perception and language generation through prompt learning.}
}
```

**5. Changes to Captions: An Attentive Network for Remote Sensing Change Captioning,** ***IEEE TGRS 2023***
- Paper: https://ieeexplore.ieee.org/search/searchresult.jsp?newsearch=true&queryText=Changes+to+Captions%3A+An+Attentive+Network+for+Remote+Sensing+Change+Captioning
- Code: -
```bibtex
@article{changescaptionsattentivenetwork2023,
  title={Changes to Captions: An Attentive Network for Remote Sensing Change Captioning},
  journal={IEEE TGRS},
  year={2023},
  url={https://ieeexplore.ieee.org/search/searchresult.jsp?newsearch=true&queryText=Changes+to+Captions%3A+An+Attentive+Network+for+Remote+Sensing+Change+Captioning},
  note={Verified | Chg2Cap models changed regions through attentive temporal interaction.}
}
```

**6. Interactive Change-Aware Transformer Network for Remote Sensing Image Change Captioning,** ***Remote Sensing 2023***
- Paper: https://search.crossref.org/?q=Interactive+Change-Aware+Transformer+Network+for+Remote+Sensing+Image+Change+Captioning
- Code: -
```bibtex
@article{interactivechangeawaretransformer2023,
  title={Interactive Change-Aware Transformer Network for Remote Sensing Image Change Captioning},
  journal={Remote Sensing},
  year={2023},
  url={https://search.crossref.org/?q=Interactive+Change-Aware+Transformer+Network+for+Remote+Sensing+Image+Change+Captioning},
  note={Verified | ICT-Net uses explicit interactive temporal feature learning.}
}
```

**7. Progressive Scale-Aware Network for Remote Sensing Image Change Captioning,** ***IEEE TGRS 2023***
- Paper: https://ieeexplore.ieee.org/search/searchresult.jsp?newsearch=true&queryText=Progressive+Scale-Aware+Network+for+Remote+Sensing+Image+Change+Captioning
- Code: -
```bibtex
@article{progressivescaleawarenetwork2023,
  title={Progressive Scale-Aware Network for Remote Sensing Image Change Captioning},
  journal={IEEE TGRS},
  year={2023},
  url={https://ieeexplore.ieee.org/search/searchresult.jsp?newsearch=true&queryText=Progressive+Scale-Aware+Network+for+Remote+Sensing+Image+Change+Captioning},
  note={Verified | PSNet progressively aggregates multi-scale differences for caption generation.}
}
```

**8. Viewpoint-Adaptive Representation Disentanglement Network for Change Captioning,** ***TIP 2023***
- Paper: https://doi.org/10.1109/TIP.2023.3268004
- Code: https://github.com/tuyunbin/VARD
```bibtex
@article{tu2023viewpoint,
  title={Viewpoint-Adaptive Representation Disentanglement Network for Change Captioning},
  author={Tu, Yunbin and Li, Liang and Su, Li and Du, Jun and Lu, Kelvin and Huang, Qingming},
  journal={IEEE Transactions on Image Processing},
  volume={32},
  pages={2620--2635},
  year={2023},
  doi={10.1109/TIP.2023.3268004}
}
```

**9. A Lightweight Sparse Focus Transformer for Remote Sensing Image Change Captioning,** ***arXiv 2024***
- Paper: https://arxiv.org/search/?query=A+Lightweight+Sparse+Focus+Transformer+for+Remote+Sensing+Image+Change+Captioning&searchtype=title
- Code: -
```bibtex
@article{lightweightsparsefocustransformer2024,
  title={A Lightweight Sparse Focus Transformer for Remote Sensing Image Change Captioning},
  journal={arXiv},
  year={2024},
  url={https://arxiv.org/search/?query=A+Lightweight+Sparse+Focus+Transformer+for+Remote+Sensing+Image+Change+Captioning&searchtype=title},
  note={Stable preprint | SparseFocus reduces decoder complexity while emphasizing sparse changed regions.}
}
```

**10. CCExpert: Advancing MLLM Capability in Remote Sensing Change Captioning with Difference-Aware Integration and a Foundational Dataset,** ***arXiv 2024***
- Paper: https://arxiv.org/search/?query=CCExpert%3A+Advancing+MLLM+Capability+in+Remote+Sensing+Change+Captioning+with+Difference-Aware+Integration+and+a+Foundational+Dataset&searchtype=title
- Code: -
```bibtex
@article{ccexpertadvancingmllmcapability2024,
  title={CCExpert: Advancing MLLM Capability in Remote Sensing Change Captioning with Difference-Aware Integration and a Foundational Dataset},
  journal={arXiv},
  year={2024},
  url={https://arxiv.org/search/?query=CCExpert%3A+Advancing+MLLM+Capability+in+Remote+Sensing+Change+Captioning+with+Difference-Aware+Integration+and+a+Foundational+Dataset&searchtype=title},
  note={Stable preprint | Builds an MLLM specialized for change captioning and releases a foundational temporal instruction dataset.}
}
```

**11. Change Caption for Satellite Images Time Series,** ***IEEE 2024***
- Paper: https://ieeexplore.ieee.org/search/searchresult.jsp?newsearch=true&queryText=Change+Caption+for+Satellite+Images+Time+Series
- Code: -
```bibtex
@article{changecaptionsatelliteimages2024,
  title={Change Caption for Satellite Images Time Series},
  journal={IEEE},
  year={2024},
  url={https://ieeexplore.ieee.org/search/searchresult.jsp?newsearch=true&queryText=Change+Caption+for+Satellite+Images+Time+Series},
  note={Verified | SITS-CC extends captioning beyond a single pair toward satellite image time-series descriptions.}
}
```

**12. Chareption: Change-Aware Adaption Empowers Large Language Model for Effective Remote Sensing Image Change Captioning,** ***Springer 2024***
- Paper: https://search.crossref.org/?q=Chareption%3A+Change-Aware+Adaption+Empowers+Large+Language+Model+for+Effective+Remote+Sensing+Image+Change+Captioning
- Code: -
```bibtex
@inproceedings{chareptionchangeawareadaption2024,
  title={Chareption: Change-Aware Adaption Empowers Large Language Model for Effective Remote Sensing Image Change Captioning},
  booktitle={Springer},
  year={2024},
  url={https://search.crossref.org/?q=Chareption%3A+Change-Aware+Adaption+Empowers+Large+Language+Model+for+Effective+Remote+Sensing+Image+Change+Captioning},
  note={Verified | Adapts an LLM to bi-temporal change description with lightweight change-aware modules.}
}
```

**13. Context-Aware Difference Distilling for Multi-Change Captioning,** ***arXiv 2024***
- Paper: https://arxiv.org/search/?query=Context-Aware+Difference+Distilling+for+Multi-Change+Captioning&searchtype=title
- Code: -
```bibtex
@article{contextawaredifferencedistilling2024,
  title={Context-Aware Difference Distilling for Multi-Change Captioning},
  journal={arXiv},
  year={2024},
  url={https://arxiv.org/search/?query=Context-Aware+Difference+Distilling+for+Multi-Change+Captioning&searchtype=title},
  note={Stable preprint | CARD distills contextual differences for scenes containing multiple concurrent changes.}
}
```

**14. Data Augmentation in Remote Sensing Image Change Captioning,** ***IEEE 2024***
- Paper: https://ieeexplore.ieee.org/search/searchresult.jsp?newsearch=true&queryText=Data+Augmentation+in+Remote+Sensing+Image+Change+Captioning
- Code: -
```bibtex
@article{dataaugmentationremotesensing2024,
  title={Data Augmentation in Remote Sensing Image Change Captioning},
  journal={IEEE},
  year={2024},
  url={https://ieeexplore.ieee.org/search/searchresult.jsp?newsearch=true&queryText=Data+Augmentation+in+Remote+Sensing+Image+Change+Captioning},
  note={Verified | Studies augmentation strategies for paired temporal images and change descriptions.}
}
```

**15. Detection Assisted Change Captioning for Remote Sensing Image,** ***IGARSS 2024***
- Paper: https://ieeexplore.ieee.org/document/10640971/
- Code: -
```bibtex
@inproceedings{li2024detection,
  title={Detection Assisted Change Captioning for Remote Sensing Image},
  author={Li, Xiliang and Sun, Bin and Li, Shutao},
  booktitle={IGARSS 2024},
  pages={10454--10458},
  year={2024}
}
```

**16. Diffusion Model for Learning Cross-Modal Data Distribution in Remote Sensing Change Captioning,** ***arXiv 2024***
- Paper: https://arxiv.org/search/?query=Diffusion+Model+for+Learning+Cross-Modal+Data+Distribution+in+Remote+Sensing+Change+Captioning&searchtype=title
- Code: -
```bibtex
@article{diffusionmodellearningcross2024,
  title={Diffusion Model for Learning Cross-Modal Data Distribution in Remote Sensing Change Captioning},
  journal={arXiv},
  year={2024},
  url={https://arxiv.org/search/?query=Diffusion+Model+for+Learning+Cross-Modal+Data+Distribution+in+Remote+Sensing+Change+Captioning&searchtype=title},
  note={Stable preprint | Diffusion-RSCC models the cross-modal distribution of temporal visual differences and captions.}
}
```

**17. Enhancing Perception of Key Changes in Remote Sensing Image Change Captioning,** ***arXiv 2024***
- Paper: https://arxiv.org/search/?query=Enhancing+Perception+of+Key+Changes+in+Remote+Sensing+Image+Change+Captioning&searchtype=title
- Code: -
```bibtex
@article{enhancingperceptionkeychanges2024,
  title={Enhancing Perception of Key Changes in Remote Sensing Image Change Captioning},
  journal={arXiv},
  year={2024},
  url={https://arxiv.org/search/?query=Enhancing+Perception+of+Key+Changes+in+Remote+Sensing+Image+Change+Captioning&searchtype=title},
  note={Stable preprint | KCFI emphasizes key semantic changes and uses stronger language priors.}
}
```

**18. Intelli-Change Remote Sensing: A Novel Transformer Approach,** ***IEEE 2024***
- Paper: https://ieeexplore.ieee.org/search/searchresult.jsp?newsearch=true&queryText=Intelli-Change+Remote+Sensing%3A+A+Novel+Transformer+Approach
- Code: -
```bibtex
@article{intellichangeremotesensing2024,
  title={Intelli-Change Remote Sensing: A Novel Transformer Approach},
  journal={IEEE},
  year={2024},
  url={https://ieeexplore.ieee.org/search/searchresult.jsp?newsearch=true&queryText=Intelli-Change+Remote+Sensing%3A+A+Novel+Transformer+Approach},
  note={Verified | Transformer-based change-description method for bi-temporal scenes.}
}
```

**19. Inter-Temporal Interaction and Symmetric Difference Learning for Remote Sensing Image Change Captioning,** ***IEEE 2024***
- Paper: https://ieeexplore.ieee.org/search/searchresult.jsp?newsearch=true&queryText=Inter-Temporal+Interaction+and+Symmetric+Difference+Learning+for+Remote+Sensing+Image+Change+Captioning
- Code: -
```bibtex
@article{intertemporalinteractionsymmetric2024,
  title={Inter-Temporal Interaction and Symmetric Difference Learning for Remote Sensing Image Change Captioning},
  journal={IEEE},
  year={2024},
  url={https://ieeexplore.ieee.org/search/searchresult.jsp?newsearch=true&queryText=Inter-Temporal+Interaction+and+Symmetric+Difference+Learning+for+Remote+Sensing+Image+Change+Captioning},
  note={Verified | SEIFNet combines explicit inter-temporal interaction and symmetric difference learning.}
}
```

**20. Mask Approximation Net: A Novel Diffusion Model Approach for Remote Sensing Change Captioning,** ***arXiv 2024***
- Paper: https://arxiv.org/search/?query=Mask+Approximation+Net%3A+A+Novel+Diffusion+Model+Approach+for+Remote+Sensing+Change+Captioning&searchtype=title
- Code: -
```bibtex
@article{maskapproximationnetnovel2024,
  title={Mask Approximation Net: A Novel Diffusion Model Approach for Remote Sensing Change Captioning},
  journal={arXiv},
  year={2024},
  url={https://arxiv.org/search/?query=Mask+Approximation+Net%3A+A+Novel+Diffusion+Model+Approach+for+Remote+Sensing+Change+Captioning&searchtype=title},
  note={Stable preprint | Approximates latent change masks and uses diffusion-based modeling to guide caption generation.}
}
```

**21. MfrNet: A New Multi-Scale Feature Refining Method for Remote Sensing Image Change Captioning,** ***IEEE 2024***
- Paper: https://ieeexplore.ieee.org/search/searchresult.jsp?newsearch=true&queryText=MfrNet%3A+A+New+Multi-Scale+Feature+Refining+Method+for+Remote+Sensing+Image+Change+Captioning
- Code: -
```bibtex
@article{mfrnetnewmultiscale2024,
  title={MfrNet: A New Multi-Scale Feature Refining Method for Remote Sensing Image Change Captioning},
  journal={IEEE},
  year={2024},
  url={https://ieeexplore.ieee.org/search/searchresult.jsp?newsearch=true&queryText=MfrNet%3A+A+New+Multi-Scale+Feature+Refining+Method+for+Remote+Sensing+Image+Change+Captioning},
  note={Verified | Refines multiscale change representations before language decoding.}
}
```

**22. Multi-Scale Attentive Fusion Network for Remote Sensing Image Change Captioning,** ***IEEE 2024***
- Paper: https://ieeexplore.ieee.org/search/searchresult.jsp?newsearch=true&queryText=Multi-Scale+Attentive+Fusion+Network+for+Remote+Sensing+Image+Change+Captioning
- Code: -
```bibtex
@article{multiscaleattentivefusion2024,
  title={Multi-Scale Attentive Fusion Network for Remote Sensing Image Change Captioning},
  journal={IEEE},
  year={2024},
  url={https://ieeexplore.ieee.org/search/searchresult.jsp?newsearch=true&queryText=Multi-Scale+Attentive+Fusion+Network+for+Remote+Sensing+Image+Change+Captioning},
  note={Verified | MAF-Net fuses temporal features across scales through attention.}
}
```

**23. MV-CC: Mask-Enhanced Video Model for Remote Sensing Change Caption,** ***arXiv 2024***
- Paper: https://arxiv.org/search/?query=MV-CC%3A+Mask-Enhanced+Video+Model+for+Remote+Sensing+Change+Caption&searchtype=title
- Code: -
```bibtex
@article{mvccmaskenhanced2024,
  title={MV-CC: Mask-Enhanced Video Model for Remote Sensing Change Caption},
  journal={arXiv},
  year={2024},
  url={https://arxiv.org/search/?query=MV-CC%3A+Mask-Enhanced+Video+Model+for+Remote+Sensing+Change+Caption&searchtype=title},
  note={Stable preprint | Uses a video-pretrained encoder internally, but its input is still a bi-temporal image pair rather than a video; therefore it remains in scope.}
}
```

**24. Pixel-Level Change Detection Pseudo-Label Learning for Remote Sensing Change Captioning,** ***IGARSS 2024***
- Paper: https://doi.org/10.1109/IGARSS53475.2024.10642750
- Code: https://github.com/Chen-Yang-Liu/Pix4Cap
```bibtex
@inproceedings{liu2024pixel,
  title={Pixel-Level Change Detection Pseudo-Label Learning for Remote Sensing Change Captioning},
  author={Liu, Chenyang and Chen, Keyan and Qi, Zipeng and Liu, Zili and Zhang, Haotian and Zou, Zhengxia and Shi, Zhenwei},
  booktitle={IGARSS 2024},
  pages={8405--8408},
  year={2024},
  doi={10.1109/IGARSS53475.2024.10642750}
}
```

**25. Remote Sensing Image Change Captioning Using Multi-Attentive Network with Diffusion Model,** ***Remote Sensing 2024***
- Paper: https://search.crossref.org/?q=Remote+Sensing+Image+Change+Captioning+Using+Multi-Attentive+Network+with+Diffusion+Model
- Code: -
```bibtex
@article{remotesensingimagechange2024,
  title={Remote Sensing Image Change Captioning Using Multi-Attentive Network with Diffusion Model},
  journal={Remote Sensing},
  year={2024},
  url={https://search.crossref.org/?q=Remote+Sensing+Image+Change+Captioning+Using+Multi-Attentive+Network+with+Diffusion+Model},
  note={Verified | MADiffCC combines multi-attention temporal encoding with a diffusion caption generator.}
}
```

**26. RSCaMa: Remote Sensing Image Change Captioning with State Space Model,** ***IEEE TGRS 2024***
- Paper: https://ieeexplore.ieee.org/search/searchresult.jsp?newsearch=true&queryText=RSCaMa%3A+Remote+Sensing+Image+Change+Captioning+with+State+Space+Model
- Code: -
```bibtex
@article{rscamaremotesensingimage2024,
  title={RSCaMa: Remote Sensing Image Change Captioning with State Space Model},
  journal={IEEE TGRS},
  year={2024},
  url={https://ieeexplore.ieee.org/search/searchresult.jsp?newsearch=true&queryText=RSCaMa%3A+Remote+Sensing+Image+Change+Captioning+with+State+Space+Model},
  note={Verified | Introduces a Mamba/state-space architecture for temporal image and language modeling.}
}
```

**27. Scale-Wised Feature Enhancement Network for Change Captioning of Remote Sensing Images,** ***International Journal of Remote Sensing 2024***
- Paper: https://search.crossref.org/?q=Scale-Wised+Feature+Enhancement+Network+for+Change+Captioning+of+Remote+Sensing+Images
- Code: -
```bibtex
@article{scalewisedfeatureenhancement2024,
  title={Scale-Wised Feature Enhancement Network for Change Captioning of Remote Sensing Images},
  journal={International Journal of Remote Sensing},
  year={2024},
  url={https://search.crossref.org/?q=Scale-Wised+Feature+Enhancement+Network+for+Change+Captioning+of+Remote+Sensing+Images},
  note={Verified | SFEN performs scale-specific enhancement of temporal differences.}
}
```

**28. Semantic-CC: Boosting Remote Sensing Image Change Captioning via Foundational Knowledge and Semantic Guidance,** ***arXiv 2024***
- Paper: https://arxiv.org/search/?query=Semantic-CC%3A+Boosting+Remote+Sensing+Image+Change+Captioning+via+Foundational+Knowledge+and+Semantic+Guidance&searchtype=title
- Code: -
```bibtex
@article{semanticccboostingremote2024,
  title={Semantic-CC: Boosting Remote Sensing Image Change Captioning via Foundational Knowledge and Semantic Guidance},
  journal={arXiv},
  year={2024},
  url={https://arxiv.org/search/?query=Semantic-CC%3A+Boosting+Remote+Sensing+Image+Change+Captioning+via+Foundational+Knowledge+and+Semantic+Guidance&searchtype=title},
  note={Stable preprint | Uses SAM and large-model semantic guidance for change masks and descriptions.}
}
```

**29. Single-Stream Extractor Network with Contrastive Pre-Training for Remote Sensing Change Captioning,** ***IEEE 2024***
- Paper: https://ieeexplore.ieee.org/search/searchresult.jsp?newsearch=true&queryText=Single-Stream+Extractor+Network+with+Contrastive+Pre-Training+for+Remote+Sensing+Change+Captioning
- Code: -
```bibtex
@article{singlestreamextractornetwork2024,
  title={Single-Stream Extractor Network with Contrastive Pre-Training for Remote Sensing Change Captioning},
  journal={IEEE},
  year={2024},
  url={https://ieeexplore.ieee.org/search/searchresult.jsp?newsearch=true&queryText=Single-Stream+Extractor+Network+with+Contrastive+Pre-Training+for+Remote+Sensing+Change+Captioning},
  note={Verified | SEN processes stacked bi-temporal imagery in a single stream and uses contrastive pretraining.}
}
```

**30. Towards Temporal Change Explanations from Bi-Temporal Satellite Images,** ***arXiv 2024***
- Paper: https://arxiv.org/search/?query=Towards+Temporal+Change+Explanations+from+Bi-Temporal+Satellite+Images&searchtype=title
- Code: -
```bibtex
@article{towardstemporalchangeexplanations2024,
  title={Towards Temporal Change Explanations from Bi-Temporal Satellite Images},
  journal={arXiv},
  year={2024},
  url={https://arxiv.org/search/?query=Towards+Temporal+Change+Explanations+from+Bi-Temporal+Satellite+Images&searchtype=title},
  note={Stable preprint | Generates free-form temporal explanations using a large vision-language model.}
}
```

**31. A Cross-Spatial Differential Localization Network for Remote Sensing Change Captioning,** ***Remote Sensing 2025***
- Paper: https://search.crossref.org/?q=A+Cross-Spatial+Differential+Localization+Network+for+Remote+Sensing+Change+Captioning
- Code: -
```bibtex
@article{crossspatialdifferentiallocalization2025,
  title={A Cross-Spatial Differential Localization Network for Remote Sensing Change Captioning},
  journal={Remote Sensing},
  year={2025},
  url={https://search.crossref.org/?q=A+Cross-Spatial+Differential+Localization+Network+for+Remote+Sensing+Change+Captioning},
  note={Verified | CTSD-Net explicitly localizes differential regions across spatial scales.}
}
```

**32. BITCC: A Bidirectional Image–Text Interaction Method for High-Resolution Remote Sensing Image Change Captioning,** ***JSTARS 2025***
- Paper: https://doi.org/10.1109/JSTARS.2025.3629158
- Code: -
```bibtex
@article{tang2025bitcc,
  title={BITCC: A Bidirectional Image--Text Interaction Method for High-Resolution Remote Sensing Image Change Captioning},
  author={Tang, Yingjie and Feng, Shou and Chen, Yongqi and Zhang, J. and Su, Nan},
  journal={IEEE Journal of Selected Topics in Applied Earth Observations and Remote Sensing},
  year={2025},
  doi={10.1109/JSTARS.2025.3629158}
}
```

**33. C3aptioner: Improving Change Captioning by Leveraging Momentum Cross-View and Cross-Modality Contrastive Learning,** ***Venue to be verified 2025***
- Paper: https://search.crossref.org/?q=C3aptioner%3A+Improving+Change+Captioning+by+Leveraging+Momentum+Cross-View+and+Cross-Modality+Contrastive+Learning
- Code: -
```bibtex
@article{c3aptionerimprovingchangecaptioning2025,
  title={C3aptioner: Improving Change Captioning by Leveraging Momentum Cross-View and Cross-Modality Contrastive Learning},
  journal={Venue to be verified},
  year={2025},
  url={https://search.crossref.org/?q=C3aptioner%3A+Improving+Change+Captioning+by+Leveraging+Momentum+Cross-View+and+Cross-Modality+Contrastive+Learning},
  note={Substantially verified | Combines momentum contrastive learning across temporal views and image-text modalities.}
}
```

**34. Category-Guided Captioning for Multispectral Change Description in Remote Sensing,** ***GIRST 2025***
- Paper: https://doi.org/10.1109/GIRST67753.2025.11382099
- Code: -
```bibtex
@inproceedings{tuzlupinar2025category,
  title={Category-Guided Captioning for Multispectral Change Description in Remote Sensing},
  author={Tuzlupinar, Busra and Karaca, Ali Can},
  booktitle={2025 Global Image, Remote Sensing and Technology Conference},
  year={2025},
  doi={10.1109/GIRST67753.2025.11382099}
}
```

**35. CD4C: Change Detection for Remote Sensing Image Change Captioning,** ***JSTARS 2025***
- Paper: https://doi.org/10.1109/JSTARS.2025.3554385
- Code: -
```bibtex
@article{li2025cd4c,
  title={CD4C: Change Detection for Remote Sensing Image Change Captioning},
  author={Li, Xiliang and Sun, Bin and Wu, Zhenhua and Li, Shutao and Guo, Hu},
  journal={IEEE Journal of Selected Topics in Applied Earth Observations and Remote Sensing},
  volume={18},
  pages={9181--9194},
  year={2025},
  doi={10.1109/JSTARS.2025.3554385}
}
```

**36. Change Captioning in Remote Sensing: Evolution to SAT-Cap—A Single-Stage Transformer Approach,** ***arXiv 2025***
- Paper: https://arxiv.org/search/?query=Change+Captioning+in+Remote+Sensing%3A+Evolution+to+SAT-Cap%E2%80%94A+Single-Stage+Transformer+Approach&searchtype=title
- Code: -
```bibtex
@article{changecaptioningremotesensing2025,
  title={Change Captioning in Remote Sensing: Evolution to SAT-Cap—A Single-Stage Transformer Approach},
  journal={arXiv},
  year={2025},
  url={https://arxiv.org/search/?query=Change+Captioning+in+Remote+Sensing%3A+Evolution+to+SAT-Cap%E2%80%94A+Single-Stage+Transformer+Approach&searchtype=title},
  note={Stable preprint | SAT-Cap simplifies the conventional multi-stage captioning pipeline.}
}
```

**37. Change3D: Revisiting Change Detection and Captioning from a Video Modeling Perspective,** ***arXiv 2025***
- Paper: https://arxiv.org/search/?query=Change3D%3A+Revisiting+Change+Detection+and+Captioning+from+a+Video+Modeling+Perspective&searchtype=title
- Code: -
```bibtex
@article{change3drevisitingchangedetection2025,
  title={Change3D: Revisiting Change Detection and Captioning from a Video Modeling Perspective},
  journal={arXiv},
  year={2025},
  url={https://arxiv.org/search/?query=Change3D%3A+Revisiting+Change+Detection+and+Captioning+from+a+Video+Modeling+Perspective&searchtype=title},
  note={Stable preprint | Applies video-modeling inductive bias to two temporal images; no video sequence input is required.}
}
```

**38. Cross-Layer Attention Enhanced Remote Sensing Image Change Captioning via Mamba–Transformer Interaction,** ***IEEE 2025***
- Paper: https://ieeexplore.ieee.org/search/searchresult.jsp?newsearch=true&queryText=Cross-Layer+Attention+Enhanced+Remote+Sensing+Image+Change+Captioning+via+Mamba%E2%80%93Transformer+Interaction
- Code: -
```bibtex
@article{crosslayerattentionenhanced2025,
  title={Cross-Layer Attention Enhanced Remote Sensing Image Change Captioning via Mamba–Transformer Interaction},
  journal={IEEE},
  year={2025},
  url={https://ieeexplore.ieee.org/search/searchresult.jsp?newsearch=true&queryText=Cross-Layer+Attention+Enhanced+Remote+Sensing+Image+Change+Captioning+via+Mamba%E2%80%93Transformer+Interaction},
  note={Verified | MTI-CC combines Mamba and Transformer cross-layer interactions.}
}
```

**39. Cross-Temporal Remote Sensing Image Change Captioning: A Manifold Mapping and Bayesian Diffusion Approach for Land-Use Monitoring,** ***IEEE 2025***
- Paper: https://ieeexplore.ieee.org/search/searchresult.jsp?newsearch=true&queryText=Cross-Temporal+Remote+Sensing+Image+Change+Captioning%3A+A+Manifold+Mapping+and+Bayesian+Diffusion+Approach+for+Land-Use+Monitoring
- Code: -
```bibtex
@article{crosstemporalremotesensing2025,
  title={Cross-Temporal Remote Sensing Image Change Captioning: A Manifold Mapping and Bayesian Diffusion Approach for Land-Use Monitoring},
  journal={IEEE},
  year={2025},
  url={https://ieeexplore.ieee.org/search/searchresult.jsp?newsearch=true&queryText=Cross-Temporal+Remote+Sensing+Image+Change+Captioning%3A+A+Manifold+Mapping+and+Bayesian+Diffusion+Approach+for+Land-Use+Monitoring},
  note={Verified | Uses manifold mapping and Bayesian diffusion for temporal caption generation.}
}
```

**40. Dynamic and Asymmetric Enhancement for Remote Sensing Image Change Captioning,** ***TGRS 2025***
- Paper: https://doi.org/10.1109/TGRS.2025.3635671
- Code: -
```bibtex
@article{xian2025dynamic,
  title={Dynamic and Asymmetric Enhancement for Remote Sensing Image Change Captioning},
  author={Xian, Tiantao and Zhou, Zhiheng and Zeng, Delu and Li, Bo},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  volume={63},
  pages={1--15},
  year={2025},
  doi={10.1109/TGRS.2025.3635671}
}
```

**41. Frequency–Spatial–Temporal Domain Fusion Network for Remote Sensing Image Change Captioning,** ***Remote Sensing 2025***
- Paper: https://search.crossref.org/?q=Frequency%E2%80%93Spatial%E2%80%93Temporal+Domain+Fusion+Network+for+Remote+Sensing+Image+Change+Captioning
- Code: -
```bibtex
@article{frequencyspatialtemporaldomainfusion2025,
  title={Frequency–Spatial–Temporal Domain Fusion Network for Remote Sensing Image Change Captioning},
  journal={Remote Sensing},
  year={2025},
  url={https://search.crossref.org/?q=Frequency%E2%80%93Spatial%E2%80%93Temporal+Domain+Fusion+Network+for+Remote+Sensing+Image+Change+Captioning},
  note={Verified | FST-Net fuses frequency, spatial, and temporal representations.}
}
```

**42. Global Semantic Extraction for Adaptive Cross-Semantic Learning: A Novel Framework for Remote Sensing Change Caption,** ***Venue to be verified 2025***
- Paper: https://ieeexplore.ieee.org/search/searchresult.jsp?queryText=Global%20Semantic%20Extraction%20for%20Adaptive%20Cross-Semantic%20Learning%20A%20Novel%20Framework%20for%20Remote%20Sensing%20Change%20Caption
- Code: -
```bibtex
@inproceedings{sun2025global,
  title={Global Semantic Extraction for Adaptive Cross-Semantic Learning: A Novel Framework for Remote Sensing Change Caption},
  author={Sun, Qiaoli and Wang, Yan and Song, Xiaoyu and Dong, Hongyi},
  booktitle={2025 IEEE International Conference on Multimedia and Expo (ICME)},
  pages={1--6},
  year={2025},
  organization={IEEE}
}
```

**43. IHM-SNet: An Interactive Hierarchical Mamba-Based Screening Network for Remote Sensing Image Change Captioning,** ***IEEE 2025***
- Paper: https://ieeexplore.ieee.org/search/searchresult.jsp?newsearch=true&queryText=IHM-SNet%3A+An+Interactive+Hierarchical+Mamba-Based+Screening+Network+for+Remote+Sensing+Image+Change+Captioning
- Code: -
```bibtex
@article{ihmsnetinteractivehierarchical2025,
  title={IHM-SNet: An Interactive Hierarchical Mamba-Based Screening Network for Remote Sensing Image Change Captioning},
  journal={IEEE},
  year={2025},
  url={https://ieeexplore.ieee.org/search/searchresult.jsp?newsearch=true&queryText=IHM-SNet%3A+An+Interactive+Hierarchical+Mamba-Based+Screening+Network+for+Remote+Sensing+Image+Change+Captioning},
  note={Verified | Uses hierarchical Mamba interaction and screening to retain caption-relevant changes.}
}
```

**44. Introducing MOSAIC-SEN2-CC: A Multispectral Dataset and Adaptation Framework for Remote Sensing Change Captioning,** ***Venue to be verified 2025***
- Paper: https://search.crossref.org/?q=Introducing+MOSAIC-SEN2-CC%3A+A+Multispectral+Dataset+and+Adaptation+Framework+for+Remote+Sensing+Change+Captioning
- Code: -
```bibtex
@article{introducingmosaicsen2cc2025,
  title={Introducing MOSAIC-SEN2-CC: A Multispectral Dataset and Adaptation Framework for Remote Sensing Change Captioning},
  journal={Venue to be verified},
  year={2025},
  url={https://search.crossref.org/?q=Introducing+MOSAIC-SEN2-CC%3A+A+Multispectral+Dataset+and+Adaptation+Framework+for+Remote+Sensing+Change+Captioning},
  note={Stable preprint | Introduces a multispectral Sentinel-2 change-captioning dataset and adaptation baseline.}
}
```

**45. Light-Aware Aerial Image Change Captioning Towards Normal and Dark Environments: Dataset and Algorithm,** ***Authorea Preprints 2025***
- Paper: https://search.crossref.org/?q=Light-Aware%20Aerial%20Image%20Change%20Captioning%20Towards%20Normal%20and%20Dark%20Environments%20Dataset%20and%20Algorithm
- Code: -
```bibtex
@article{li2025light,
  title={Light-Aware Aerial Image Change Captioning Towards Normal and Dark Environments: Dataset and Algorithm},
  author={Li, Changping and Wang, Bingshu and Zhang, Han and Chen, CL Philip},
  journal={Authorea Preprints},
  year={2025},
  publisher={Authorea}
}
```

**46. MTH-Net: A Mamba–Transformer Hybrid Network for Remote Sensing Image Change Captioning,** ***Symmetry 2025***
- Paper: https://doi.org/10.3390/sym17122060
- Code: -
```bibtex
@article{ma2025mthnet,
  title={MTH-Net: A Mamba--Transformer Hybrid Network for Remote Sensing Image Change Captioning},
  author={Ma, Chao and Lv, Xiao and Zhong, Heping and Xie, Qian and Luo, Zijun},
  journal={Symmetry},
  volume={17},
  number={12},
  pages={2060},
  year={2025},
  doi={10.3390/sym17122060}
}
```

**47. RAGCC: Remote Sensing Image Change Captioning Based on Retrieval-Augmented Generation,** ***Venue to be verified 2025***
- Paper: https://search.crossref.org/?q=RAGCC%3A+Remote+Sensing+Image+Change+Captioning+Based+on+Retrieval-Augmented+Generation
- Code: -
```bibtex
@article{ragccremotesensingimage2025,
  title={RAGCC: Remote Sensing Image Change Captioning Based on Retrieval-Augmented Generation},
  journal={Venue to be verified},
  year={2025},
  url={https://search.crossref.org/?q=RAGCC%3A+Remote+Sensing+Image+Change+Captioning+Based+on+Retrieval-Augmented+Generation},
  note={Provisional | Uses retrieved temporal examples or knowledge to condition change descriptions.}
}
```

**48. Region-Aware Difference Distilling with Attribute-Guided Contrastive Regularization for Change Captioning,** ***AAAI 2025***
- Paper: https://search.crossref.org/?q=Region-Aware+Difference+Distilling+with+Attribute-Guided+Contrastive+Regularization+for+Change+Captioning
- Code: -
```bibtex
@inproceedings{regionawaredifferencedistilling2025,
  title={Region-Aware Difference Distilling with Attribute-Guided Contrastive Regularization for Change Captioning},
  booktitle={AAAI},
  year={2025},
  url={https://search.crossref.org/?q=Region-Aware+Difference+Distilling+with+Attribute-Guided+Contrastive+Regularization+for+Change+Captioning},
  note={Verified | RDD+ACR distills region-level changes and regularizes them with semantic attributes.}
}
```

**49. Remote Sensing Image Change Captioning Network with Spatiotemporal Perception Representation,** ***IGARSS 2025***
- Paper: https://ieeexplore.ieee.org/search/searchresult.jsp?queryText=Remote%20Sensing%20Image%20Change%20Captioning%20Network%20with%20Spatiotemporal%20Perception%20Representation
- Code: -
```bibtex
@inproceedings{wang2025remote,
  title={Remote Sensing Image Change Captioning Network with Spatiotemporal Perception Representation},
  author={Wang, Di and Ma, Guorui and Wang, Bin and Fan, Lunjun},
  booktitle={IGARSS 2025-2025 IEEE International Geoscience and Remote Sensing Symposium},
  pages={8156--8160},
  year={2025},
  organization={IEEE}
}
```

**50. Restricted Supervised Cascade Information Network for Remote Sensing Change Captioning with Serial Sentences,** ***Venue to be verified 2025***
- Paper: https://search.crossref.org/?q=Restricted+Supervised+Cascade+Information+Network+for+Remote+Sensing+Change+Captioning+with+Serial+Sentences
- Code: -
```bibtex
@article{restrictedsupervisedcascadeinformati2025,
  title={Restricted Supervised Cascade Information Network for Remote Sensing Change Captioning with Serial Sentences},
  journal={Venue to be verified},
  year={2025},
  url={https://search.crossref.org/?q=Restricted+Supervised+Cascade+Information+Network+for+Remote+Sensing+Change+Captioning+with+Serial+Sentences},
  note={Substantially verified | CI-Net produces serial descriptions through cascade linguistic modeling.}
}
```

**51. Robust Change Captioning in Remote Sensing: SECOND-CC Dataset and MModalCC Framework,** ***arXiv 2025***
- Paper: https://arxiv.org/search/?query=Robust+Change+Captioning+in+Remote+Sensing%3A+SECOND-CC+Dataset+and+MModalCC+Framework&searchtype=title
- Code: -
```bibtex
@article{robustchangecaptioningremote2025,
  title={Robust Change Captioning in Remote Sensing: SECOND-CC Dataset and MModalCC Framework},
  journal={arXiv},
  year={2025},
  url={https://arxiv.org/search/?query=Robust+Change+Captioning+in+Remote+Sensing%3A+SECOND-CC+Dataset+and+MModalCC+Framework&searchtype=title},
  note={Stable preprint | Introduces the SECOND-CC benchmark and a multimodal robust captioning framework.}
}
```

**52. Scalable Remote Sensing Image Change Captioning Using In-Context Learning,** ***IEEE 2025***
- Paper: https://ieeexplore.ieee.org/search/searchresult.jsp?newsearch=true&queryText=Scalable+Remote+Sensing+Image+Change+Captioning+Using+In-Context+Learning
- Code: -
```bibtex
@article{scalableremotesensingimage2025,
  title={Scalable Remote Sensing Image Change Captioning Using In-Context Learning},
  journal={IEEE},
  year={2025},
  url={https://ieeexplore.ieee.org/search/searchresult.jsp?newsearch=true&queryText=Scalable+Remote+Sensing+Image+Change+Captioning+Using+In-Context+Learning},
  note={Verified | Studies in-context examples for scalable caption adaptation without full retraining.}
}
```

**53. SCCNet: Siamese Networks for Selective Change Captioning in Bi-Temporal Remote Sensing Images,** ***Venue to be verified 2025***
- Paper: https://search.crossref.org/?q=SCCNet%3A+Siamese+Networks+for+Selective+Change+Captioning+in+Bi-Temporal+Remote+Sensing+Images
- Code: -
```bibtex
@article{sccnetsiamesenetworksselective2025,
  title={SCCNet: Siamese Networks for Selective Change Captioning in Bi-Temporal Remote Sensing Images},
  journal={Venue to be verified},
  year={2025},
  url={https://search.crossref.org/?q=SCCNet%3A+Siamese+Networks+for+Selective+Change+Captioning+in+Bi-Temporal+Remote+Sensing+Images},
  note={Substantially verified | Uses Siamese temporal encoding and selective language generation.}
}
```

**54. Scene Graph and Dependency Grammar Enhanced Remote Sensing Change Caption Network,** ***ACL Findings / Workshop 2025***
- Paper: https://aclanthology.org/
- Code: -
```bibtex
@inproceedings{scenegraphdependencygrammar2025,
  title={Scene Graph and Dependency Grammar Enhanced Remote Sensing Change Caption Network},
  booktitle={ACL Findings / Workshop},
  year={2025},
  url={https://aclanthology.org/},
  note={Verified | SGD-RSCCN combines visual scene graphs and sentence dependency structure.}
}
```

**55. SWMCC: A Lightweight Network for Remote Sensing Change Caption,** ***IEEE Geoscience and Remote Sensing Letters 2025***
- Paper: https://ieeexplore.ieee.org/search/searchresult.jsp?queryText=SWMCC%20A%20Lightweight%20Network%20for%20Remote%20Sensing%20Change%20Caption
- Code: -
```bibtex
@article{gao2025swmcc,
  title={SWMCC: A Lightweight Network for Remote Sensing Change Caption},
  author={Gao, Xincheng and Chen, Guoxu and Quan, Li'ao and Zhao, Ping and Liu, Shenghui},
  journal={IEEE Geoscience and Remote Sensing Letters},
  volume={23},
  pages={1--5},
  year={2025},
  publisher={IEEE}
}
```

**56. Text-Augmented Semantic Feature Extraction and Difference Information Learning for Remote Sensing Image Change Captioning,** ***IEEE 2025***
- Paper: https://ieeexplore.ieee.org/search/searchresult.jsp?newsearch=true&queryText=Text-Augmented+Semantic+Feature+Extraction+and+Difference+Information+Learning+for+Remote+Sensing+Image+Change+Captioning
- Code: -
```bibtex
@article{textaugmentedsemanticfeature2025,
  title={Text-Augmented Semantic Feature Extraction and Difference Information Learning for Remote Sensing Image Change Captioning},
  journal={IEEE},
  year={2025},
  url={https://ieeexplore.ieee.org/search/searchresult.jsp?newsearch=true&queryText=Text-Augmented+Semantic+Feature+Extraction+and+Difference+Information+Learning+for+Remote+Sensing+Image+Change+Captioning},
  note={Verified | Uses text-augmented semantic features, FastSAM, and CLIP to improve temporal difference learning.}
}
```

**57. A Mask-Guided Multigranular Mamba Network for Remote Sensing Change Captioning,** ***Remote Sensing 2026***
- Paper: https://search.crossref.org/?q=A+Mask-Guided+Multigranular+Mamba+Network+for+Remote+Sensing+Change+Captioning
- Code: -
```bibtex
@article{maskguidedmultigranularmamba2026,
  title={A Mask-Guided Multigranular Mamba Network for Remote Sensing Change Captioning},
  journal={Remote Sensing},
  year={2026},
  url={https://search.crossref.org/?q=A+Mask-Guided+Multigranular+Mamba+Network+for+Remote+Sensing+Change+Captioning},
  note={Verified | Combines explicit change-mask guidance with multigranular state-space modeling.}
}
```

**58. DFM: Difference Feature Modeling with Text-Guided Gated Contrastive Loss for Remote Sensing Image Change Captioning,** ***ICME 2026***
- Paper: https://arxiv.org/abs/2606.27410
- Code: -
```bibtex
@inproceedings{wang2026dfm,
  title={DFM: Difference Feature Modeling with Text-Guided Gated Contrastive Loss for Remote Sensing Image Change Captioning},
  author={Wang, Yelin and Song, Zijia and Yang, Chuanguang and Wang, Miaoyu and An, Zhulin and Huang, Libo and Xu, Yongjun},
  booktitle={IEEE International Conference on Multimedia and Expo},
  year={2026},
  url={https://arxiv.org/abs/2606.27410}
}
```

**59. DINOv3-Guided Difference Feature Fusion for Remote Sensing Image Change Captioning: A Case Study on Macao Land Cover,** ***Venue to be verified 2026***
- Paper: https://search.crossref.org/?q=DINOv3-Guided+Difference+Feature+Fusion+for+Remote+Sensing+Image+Change+Captioning%3A+A+Case+Study+on+Macao+Land+Cover
- Code: -
```bibtex
@article{dinov3guideddifferencefeature2026,
  title={DINOv3-Guided Difference Feature Fusion for Remote Sensing Image Change Captioning: A Case Study on Macao Land Cover},
  journal={Venue to be verified},
  year={2026},
  url={https://search.crossref.org/?q=DINOv3-Guided+Difference+Feature+Fusion+for+Remote+Sensing+Image+Change+Captioning%3A+A+Case+Study+on+Macao+Land+Cover},
  note={Provisional | Uses DINOv3 temporal representations for land-cover change description.}
}
```

**60. Disturbance-Robust Remote Sensing Change Captioning with Self-Supervised Multifrequency Representation,** ***arXiv 2026***
- Paper: https://arxiv.org/search/?query=Disturbance-Robust+Remote+Sensing+Change+Captioning+with+Self-Supervised+Multifrequency+Representation&searchtype=title
- Code: -
```bibtex
@article{disturbancerobustremotesensing2026,
  title={Disturbance-Robust Remote Sensing Change Captioning with Self-Supervised Multifrequency Representation},
  journal={arXiv},
  year={2026},
  url={https://arxiv.org/search/?query=Disturbance-Robust+Remote+Sensing+Change+Captioning+with+Self-Supervised+Multifrequency+Representation&searchtype=title},
  note={Stable preprint | Learns multifrequency temporal features robust to illumination and seasonal disturbance.}
}
```

**61. DualFocus-CapNet: A Dual-Stream Network for Real Change and Interscale Relationship-Aware Change Captioning in Remote Sensing Images,** ***IEEE JSTARS 2026***
- Paper: https://ieeexplore.ieee.org/search/searchresult.jsp?newsearch=true&queryText=DualFocus-CapNet%3A+A+Dual-Stream+Network+for+Real+Change+and+Interscale+Relationship-Aware+Change+Captioning+in+Remote+Sensing+Images
- Code: -
```bibtex
@article{dualfocuscapnetdualstream2026,
  title={DualFocus-CapNet: A Dual-Stream Network for Real Change and Interscale Relationship-Aware Change Captioning in Remote Sensing Images},
  journal={IEEE JSTARS},
  year={2026},
  url={https://ieeexplore.ieee.org/search/searchresult.jsp?newsearch=true&queryText=DualFocus-CapNet%3A+A+Dual-Stream+Network+for+Real+Change+and+Interscale+Relationship-Aware+Change+Captioning+in+Remote+Sensing+Images},
  note={Verified | Separates real-change perception from interscale relationship modeling.}
}
```

**62. Exploring Difference Semantic Prior Guidance for Remote Sensing Image Change Captioning,** ***Remote Sensing 2026***
- Paper: https://search.crossref.org/?q=Exploring+Difference+Semantic+Prior+Guidance+for+Remote+Sensing+Image+Change+Captioning
- Code: -
```bibtex
@article{exploringdifferencesemanticprior2026,
  title={Exploring Difference Semantic Prior Guidance for Remote Sensing Image Change Captioning},
  journal={Remote Sensing},
  year={2026},
  url={https://search.crossref.org/?q=Exploring+Difference+Semantic+Prior+Guidance+for+Remote+Sensing+Image+Change+Captioning},
  note={Verified | Introduces semantic difference priors to guide temporal caption generation.}
}
```

**63. Frequency-Spatial Semantic Decoupling for Remote Sensing Image Change Captioning,** ***Venue to be verified 2026***
- Paper: https://search.crossref.org/?q=Frequency-Spatial+Semantic+Decoupling+for+Remote+Sensing+Image+Change+Captioning
- Code: -
```bibtex
@article{frequencyspatialsemanticdecoupling2026,
  title={Frequency-Spatial Semantic Decoupling for Remote Sensing Image Change Captioning},
  journal={Venue to be verified},
  year={2026},
  url={https://search.crossref.org/?q=Frequency-Spatial+Semantic+Decoupling+for+Remote+Sensing+Image+Change+Captioning},
  note={Provisional | Separates frequency and spatial semantic representations for robust descriptions.}
}
```

**64. GSCC: Graph-Structural Relationship Quantification for Remote Sensing Image Change Captioning,** ***IEEE JSTARS 2026***
- Paper: https://ieeexplore.ieee.org/search/searchresult.jsp?newsearch=true&queryText=GSCC%3A+Graph-Structural+Relationship+Quantification+for+Remote+Sensing+Image+Change+Captioning
- Code: -
```bibtex
@article{gsccgraphstructuralrelationship2026,
  title={GSCC: Graph-Structural Relationship Quantification for Remote Sensing Image Change Captioning},
  journal={IEEE JSTARS},
  year={2026},
  url={https://ieeexplore.ieee.org/search/searchresult.jsp?newsearch=true&queryText=GSCC%3A+Graph-Structural+Relationship+Quantification+for+Remote+Sensing+Image+Change+Captioning},
  note={Verified | Quantifies object and change relationships through graph structure before decoding captions.}
}
```

**65. HCDFNet: Hybrid Cross-Attention with Dynamic Perception-Aware Fusion for Remote Sensing Change Captioning,** ***Journal of Applied Remote Sensing 2026***
- Paper: https://doi.org/10.1117/1.JRS.20.018502
- Code: -
```bibtex
@article{dang2026hcdfnet,
  title={HCDFNet: hybrid cross-attention with dynamic perception-aware fusion for remote sensing change captioning},
  author={Dang, Lanxue and Chen, Dengxiang and Mu, Huiyu and Xie, Yi},
  journal={Journal of Applied Remote Sensing},
  volume={20},
  number={1},
  pages={018502--018502},
  year={2026},
  publisher={Society of Photo-Optical Instrumentation Engineers}
}
```

**66. HiSem: Hierarchical Semantic Disentangling for Remote Sensing Image Change Captioning,** ***arXiv 2026***
- Paper: https://arxiv.org/search/?query=HiSem%3A+Hierarchical+Semantic+Disentangling+for+Remote+Sensing+Image+Change+Captioning&searchtype=title
- Code: -
```bibtex
@article{hisemhierarchicalsemanticdisentangli2026,
  title={HiSem: Hierarchical Semantic Disentangling for Remote Sensing Image Change Captioning},
  journal={arXiv},
  year={2026},
  url={https://arxiv.org/search/?query=HiSem%3A+Hierarchical+Semantic+Disentangling+for+Remote+Sensing+Image+Change+Captioning&searchtype=title},
  note={Stable preprint | Disentangles hierarchical semantics to separate real changes from unchanged context.}
}
```

**67. KGBDCNet: Keyword-Guided Building Damage Captioning Network for Bi-Temporal Remote Sensing Images,** ***ISPRS JPRS 2026***
- Paper: https://search.crossref.org/?q=KGBDCNet%3A+Keyword-Guided+Building+Damage+Captioning+Network+for+Bi-Temporal+Remote+Sensing+Images
- Code: -
```bibtex
@article{kgbdcnetkeywordguidedbuilding2026,
  title={KGBDCNet: Keyword-Guided Building Damage Captioning Network for Bi-Temporal Remote Sensing Images},
  journal={ISPRS JPRS},
  year={2026},
  url={https://search.crossref.org/?q=KGBDCNet%3A+Keyword-Guided+Building+Damage+Captioning+Network+for+Bi-Temporal+Remote+Sensing+Images},
  note={Verified | Generates building-damage descriptions conditioned on damage-related keywords.}
}
```

**68. LBTCap: A Lightweight Bilateral Transformer for Real-Time Remote Sensing Image Change Captioning,** ***arXiv 2026***
- Paper: https://arxiv.org/abs/2607.03320
- Code: -
```bibtex
@article{zhang2026lbtcap,
  title={LBTCap: A Lightweight Bilateral Transformer for Real-Time Remote Sensing Image Change Captioning},
  author={Zhang, Licheng and Lam, Siew-Kei and Akhtar, Naveed},
  journal={arXiv preprint arXiv:2607.03320},
  year={2026}
}
```

**69. Lightweight Remote Sensing Image Change Captioning with Hierarchical Distillation and Dual-Constrained Attention,** ***arXiv 2026***
- Paper: https://arxiv.org/search/?query=Lightweight+Remote+Sensing+Image+Change+Captioning+with+Hierarchical+Distillation+and+Dual-Constrained+Attention&searchtype=title
- Code: -
```bibtex
@article{lightweightremotesensingimage2026,
  title={Lightweight Remote Sensing Image Change Captioning with Hierarchical Distillation and Dual-Constrained Attention},
  journal={arXiv},
  year={2026},
  url={https://arxiv.org/search/?query=Lightweight+Remote+Sensing+Image+Change+Captioning+with+Hierarchical+Distillation+and+Dual-Constrained+Attention&searchtype=title},
  note={Stable preprint | LBTCap targets efficient captioning through hierarchical distillation.}
}
```

**70. MFG-Net: A Remote Sensing Image Change Captioning Network Integrating Multiscale Frequency Modulation and Global Dependency Convolution,** ***Journal of Applied Remote Sensing 2026***
- Paper: https://search.crossref.org/?q=MFG-Net%3A+A+Remote+Sensing+Image+Change+Captioning+Network+Integrating+Multiscale+Frequency+Modulation+and+Global+Dependency+Convolution
- Code: -
```bibtex
@article{mfgnetremotesensing2026,
  title={MFG-Net: A Remote Sensing Image Change Captioning Network Integrating Multiscale Frequency Modulation and Global Dependency Convolution},
  journal={Journal of Applied Remote Sensing},
  year={2026},
  url={https://search.crossref.org/?q=MFG-Net%3A+A+Remote+Sensing+Image+Change+Captioning+Network+Integrating+Multiscale+Frequency+Modulation+and+Global+Dependency+Convolution},
  note={Verified | Combines frequency modulation with global temporal dependency learning.}
}
```

**71. Multi-Differential Feature Interaction Network for Image Change Captioning Towards Low-Light Remote Sensing Scenarios,** ***ICASSP 2026***
- Paper: https://ieeexplore.ieee.org/search/searchresult.jsp?queryText=Multi-Differential%20Feature%20Interaction%20Network%20for%20Image%20Change%20Captioning%20Towards%20Low-Light%20Remote%20Sensing%20Scenarios
- Code: -
```bibtex
@inproceedings{shi2026multi,
  title={Multi-Differential Feature Interaction Network for Image Change Captioning Towards Low-Light Remote Sensing Scenarios},
  author={Shi, Baotian and Du, Rui and Zhang, Han and Wang, Bingshu and Zhang, Laixian},
  booktitle={ICASSP 2026-2026 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)},
  pages={8822--8826},
  year={2026},
  organization={IEEE}
}
```

**72. Remote Sensing Change Captioning Meets Large Language and Vision Models,** ***ISPRS JPRS 2026***
- Paper: https://search.crossref.org/?q=Remote+Sensing+Change+Captioning+Meets+Large+Language+and+Vision+Models
- Code: -
```bibtex
@article{remotesensingchangecaptioning2026,
  title={Remote Sensing Change Captioning Meets Large Language and Vision Models},
  journal={ISPRS JPRS},
  year={2026},
  url={https://search.crossref.org/?q=Remote+Sensing+Change+Captioning+Meets+Large+Language+and+Vision+Models},
  note={Verified | Systematically adapts large vision-language models to temporal change description.}
}
```

**73. RMNet: Dual-Dimensional Difference Recalibration-Guided CNN–VMamba Synergistic Network for Remote Sensing Image Change Captioning,** ***Venue to be verified 2026***
- Paper: https://search.crossref.org/?q=RMNet%3A+Dual-Dimensional+Difference+Recalibration-Guided+CNN%E2%80%93VMamba+Synergistic+Network+for+Remote+Sensing+Image+Change+Captioning
- Code: -
```bibtex
@article{rmnetdualdimensionaldifference2026,
  title={RMNet: Dual-Dimensional Difference Recalibration-Guided CNN–VMamba Synergistic Network for Remote Sensing Image Change Captioning},
  journal={Venue to be verified},
  year={2026},
  url={https://search.crossref.org/?q=RMNet%3A+Dual-Dimensional+Difference+Recalibration-Guided+CNN%E2%80%93VMamba+Synergistic+Network+for+Remote+Sensing+Image+Change+Captioning},
  note={Provisional | Recalibrates channel and spatial differences through CNN–Mamba synergy.}
}
```

**74. RSC-CoT: Visual Chain-of-Thought Reasoning and Reinforced Optimization for Remote Sensing Change Captioning,** ***arXiv 2026***
- Paper: https://arxiv.org/search/?query=RSC-CoT%3A+Visual+Chain-of-Thought+Reasoning+and+Reinforced+Optimization+for+Remote+Sensing+Change+Captioning&searchtype=title
- Code: -
```bibtex
@article{rsccotvisualchain2026,
  title={RSC-CoT: Visual Chain-of-Thought Reasoning and Reinforced Optimization for Remote Sensing Change Captioning},
  journal={arXiv},
  year={2026},
  url={https://arxiv.org/search/?query=RSC-CoT%3A+Visual+Chain-of-Thought+Reasoning+and+Reinforced+Optimization+for+Remote+Sensing+Change+Captioning&searchtype=title},
  note={Stable preprint | Uses explicit visual reasoning traces and reinforcement optimization for descriptions.}
}
```

**75. RSICCLLM: A Multimodal Large Language Model for Remote Sensing Image Change Captioning,** ***arXiv 2026***
- Paper: https://arxiv.org/abs/2606.28266
- Code: https://github.com/keaill/RSICCLLM
```bibtex
@article{wang2026rsiccllm,
  title={RSICCLLM: A Multimodal Large Language Model for Remote Sensing Image Change Captioning},
  author={Wang, Yelin and Song, Zijia and Ye, Shuo and Yang, Chuanguang and Wang, Miaoyu and Xu, Yong and An, Zhulin and Xu, Yongjun and Yu, Zitong},
  journal={arXiv preprint arXiv:2606.28266},
  year={2026}
}
```

**76. SAM-Guided Semantic and Motion Changed Region Mining for Remote Sensing Change Captioning,** ***IEEE 2026***
- Paper: https://ieeexplore.ieee.org/search/searchresult.jsp?newsearch=true&queryText=SAM-Guided+Semantic+and+Motion+Changed+Region+Mining+for+Remote+Sensing+Change+Captioning
- Code: -
```bibtex
@article{samguidedsemanticmotion2026,
  title={SAM-Guided Semantic and Motion Changed Region Mining for Remote Sensing Change Captioning},
  journal={IEEE},
  year={2026},
  url={https://ieeexplore.ieee.org/search/searchresult.jsp?newsearch=true&queryText=SAM-Guided+Semantic+and+Motion+Changed+Region+Mining+for+Remote+Sensing+Change+Captioning},
  note={Verified | Uses SAM-guided semantic and motion-like temporal cues to mine changed regions.}
}
```

**77. SCNet: Lightweight Spatial–Channel Attention Network for Remote Sensing Change Captioning,** ***IEEE 2026***
- Paper: https://ieeexplore.ieee.org/search/searchresult.jsp?newsearch=true&queryText=SCNet%3A+Lightweight+Spatial%E2%80%93Channel+Attention+Network+for+Remote+Sensing+Change+Captioning
- Code: -
```bibtex
@article{scnetlightweightspatialchannelattent2026,
  title={SCNet: Lightweight Spatial–Channel Attention Network for Remote Sensing Change Captioning},
  journal={IEEE},
  year={2026},
  url={https://ieeexplore.ieee.org/search/searchresult.jsp?newsearch=true&queryText=SCNet%3A+Lightweight+Spatial%E2%80%93Channel+Attention+Network+for+Remote+Sensing+Change+Captioning},
  note={Verified | A compact change-captioning architecture with spatial and channel attention.}
}
```

**78. Spatial-Semantic Alignment and Change-Aware Network for Remote Sensing Image Change Captioning,** ***Venue to be verified 2026***
- Paper: https://search.crossref.org/?q=Spatial-Semantic+Alignment+and+Change-Aware+Network+for+Remote+Sensing+Image+Change+Captioning
- Code: -
```bibtex
@article{spatialsemanticalignmentchange2026,
  title={Spatial-Semantic Alignment and Change-Aware Network for Remote Sensing Image Change Captioning},
  journal={Venue to be verified},
  year={2026},
  url={https://search.crossref.org/?q=Spatial-Semantic+Alignment+and+Change-Aware+Network+for+Remote+Sensing+Image+Change+Captioning},
  note={Provisional | Aligns spatial temporal differences with caption semantics.}
}
```

**79. STAND: Spatio-Temporal Alignment with Noise Decoupling for Remote Sensing Change Captioning,** ***arXiv 2026***
- Paper: https://arxiv.org/search/?query=STAND%3A+Spatio-Temporal+Alignment+with+Noise+Decoupling+for+Remote+Sensing+Change+Captioning&searchtype=title
- Code: -
```bibtex
@article{standspatiotemporalalignment2026,
  title={STAND: Spatio-Temporal Alignment with Noise Decoupling for Remote Sensing Change Captioning},
  journal={arXiv},
  year={2026},
  url={https://arxiv.org/search/?query=STAND%3A+Spatio-Temporal+Alignment+with+Noise+Decoupling+for+Remote+Sensing+Change+Captioning&searchtype=title},
  note={Stable preprint | Decouples acquisition noise from semantically meaningful temporal changes.}
}
```

**80. UAV as Urban Construction Change Monitor: A New Benchmark and Change Captioning Model,** ***arXiv 2026***
- Paper: https://arxiv.org/search/?query=UAV+as+Urban+Construction+Change+Monitor%3A+A+New+Benchmark+and+Change+Captioning+Model&searchtype=title
- Code: -
```bibtex
@article{uavasurbanconstruction2026,
  title={UAV as Urban Construction Change Monitor: A New Benchmark and Change Captioning Model},
  journal={arXiv},
  year={2026},
  url={https://arxiv.org/search/?query=UAV+as+Urban+Construction+Change+Monitor%3A+A+New+Benchmark+and+Change+Captioning+Model&searchtype=title},
  note={Stable preprint | Introduces UCCD and a task-specific UAV urban-construction change-captioning model.}
}
```

**81. Weakly Paired Remote Sensing Change Captioning with Large Multimodal Model,** ***arXiv 2026***
- Paper: https://arxiv.org/search/?query=Weakly+Paired+Remote+Sensing+Change+Captioning+with+Large+Multimodal+Model&searchtype=title
- Code: -
```bibtex
@article{weaklypairedremotesensing2026,
  title={Weakly Paired Remote Sensing Change Captioning with Large Multimodal Model},
  journal={arXiv},
  year={2026},
  url={https://arxiv.org/search/?query=Weakly+Paired+Remote+Sensing+Change+Captioning+with+Large+Multimodal+Model&searchtype=title},
  note={Stable preprint | Studies temporal captioning with weak or noisy image-caption correspondence.}
}
```

**82. X-Change: An RGB-Inspired Spectral-Aware Framework for Multitask and Explainable Change Captioning,** ***arXiv 2026***
- Paper: https://arxiv.org/search/?query=X-Change%3A+An+RGB-Inspired+Spectral-Aware+Framework+for+Multitask+and+Explainable+Change+Captioning&searchtype=title
- Code: -
```bibtex
@article{xchangergbinspired2026,
  title={X-Change: An RGB-Inspired Spectral-Aware Framework for Multitask and Explainable Change Captioning},
  journal={arXiv},
  year={2026},
  url={https://arxiv.org/search/?query=X-Change%3A+An+RGB-Inspired+Spectral-Aware+Framework+for+Multitask+and+Explainable+Change+Captioning&searchtype=title},
  note={Stable preprint | Combines spectral-aware temporal modeling, change masks, and explainable captions.}
}
```

## 6. Change QA

**1. Change Detection Meets Visual Question Answering,** ***IEEE TGRS 2022***
- Paper: https://doi.org/10.1109/TGRS.2022.3216703
- Code: https://github.com/spectralpublic/CDVQA
```bibtex
@article{changedetectionmeetsvisual2022,
  title={Change Detection Meets Visual Question Answering},
  journal={IEEE TGRS},
  year={2022},
  url={https://doi.org/10.1109/TGRS.2022.3216703},
  note={Verified | Defines the CDVQA task and benchmark, connecting bi-temporal change understanding with natural-language question answering.}
}
```

**2. Change-Aware Visual Question Answering,** ***IEEE IGARSS 2022***
- Paper: https://doi.org/10.1109/IGARSS46834.2022.9883593
- Code: -
```bibtex
@inproceedings{changeawarevisualquestion2022,
  title={Change-Aware Visual Question Answering},
  booktitle={IEEE IGARSS},
  year={2022},
  url={https://doi.org/10.1109/IGARSS46834.2022.9883593},
  note={Verified | Introduces visual question answering over bi-temporal remote sensing images, with questions explicitly referring to changes.}
}
```

**3. Delta-QA: Benchmarking Fine-Grained Question Answering for Remote Sensing Change Understanding,** ***arXiv 2026***
- Paper: https://arxiv.org/search/?query=Delta-QA%3A+Benchmarking+Fine-Grained+Question+Answering+for+Remote+Sensing+Change+Understanding&searchtype=title
- Code: -
```bibtex
@article{deltaqabenchmarkingfine2026,
  title={Delta-QA: Benchmarking Fine-Grained Question Answering for Remote Sensing Change Understanding},
  journal={arXiv},
  year={2026},
  url={https://arxiv.org/search/?query=Delta-QA%3A+Benchmarking+Fine-Grained+Question+Answering+for+Remote+Sensing+Change+Understanding&searchtype=title},
  note={Provisional | Recent change-QA benchmark candidate. The final title, author list, and archival venue require primary-source confirmation.}
}
```

**4. Revisiting Change VQA in Remote Sensing with Structured and Native Multimodal Qwen Models,** ***arXiv 2026***
- Paper: https://arxiv.org/search/?query=Revisiting+Change+VQA+in+Remote+Sensing+with+Structured+and+Native+Multimodal+Qwen+Models&searchtype=title
- Code: -
```bibtex
@article{revisitingchangevqaremote2026,
  title={Revisiting Change VQA in Remote Sensing with Structured and Native Multimodal Qwen Models},
  journal={arXiv},
  year={2026},
  url={https://arxiv.org/search/?query=Revisiting+Change+VQA+in+Remote+Sensing+with+Structured+and+Native+Multimodal+Qwen+Models&searchtype=title},
  note={Stable preprint | Re-evaluates remote sensing change VQA with native multi-image MLLMs and structured temporal prompting.}
}
```

**5. RSRCC: A Remote Sensing Regional Change Comprehension Benchmark Constructed via Retrieval-Augmented Best-of-N Ranking,** ***arXiv 2026***
- Paper: https://arxiv.org/search/?query=RSRCC%3A+A+Remote+Sensing+Regional+Change+Comprehension+Benchmark+Constructed+via+Retrieval-Augmented+Best-of-N+Ranking&searchtype=title
- Code: -
```bibtex
@article{rsrccremotesensingregional2026,
  title={RSRCC: A Remote Sensing Regional Change Comprehension Benchmark Constructed via Retrieval-Augmented Best-of-N Ranking},
  journal={arXiv},
  year={2026},
  url={https://arxiv.org/search/?query=RSRCC%3A+A+Remote+Sensing+Regional+Change+Comprehension+Benchmark+Constructed+via+Retrieval-Augmented+Best-of-N+Ranking&searchtype=title},
  note={Stable preprint | Provides region-level temporal change comprehension questions and answers, using retrieval-assisted data construction and ranking.}
}
```

## 7. 统一模型或多任务模型（语言）

**1. A Multi-Task Network and Two Large-Scale Datasets for Change Detection and Captioning in Remote Sensing Images,** ***IEEE TGRS 2024***
- Paper: https://ieeexplore.ieee.org/search/searchresult.jsp?newsearch=true&queryText=A+Multi-Task+Network+and+Two+Large-Scale+Datasets+for+Change+Detection+and+Captioning+in+Remote+Sensing+Images
- Code: -
```bibtex
@article{multitasknetworktwo2024,
  title={A Multi-Task Network and Two Large-Scale Datasets for Change Detection and Captioning in Remote Sensing Images},
  journal={IEEE TGRS},
  year={2024},
  url={https://ieeexplore.ieee.org/search/searchresult.jsp?newsearch=true&queryText=A+Multi-Task+Network+and+Two+Large-Scale+Datasets+for+Change+Detection+and+Captioning+in+Remote+Sensing+Images},
  note={Verified | CTMTNet jointly predicts change masks and captions and introduces two large-scale paired datasets.}
}
```

**2. CDChat: A Large Multimodal Model for Remote Sensing Change Description,** ***arXiv 2024***
- Paper: https://arxiv.org/search/?query=CDChat%3A+A+Large+Multimodal+Model+for+Remote+Sensing+Change+Description&searchtype=title
- Code: -
```bibtex
@article{cdchatlargemultimodalmodel2024,
  title={CDChat: A Large Multimodal Model for Remote Sensing Change Description},
  journal={arXiv},
  year={2024},
  url={https://arxiv.org/search/?query=CDChat%3A+A+Large+Multimodal+Model+for+Remote+Sensing+Change+Description&searchtype=title},
  note={Stable preprint | A temporal MLLM for interactive description and question answering over image pairs.}
}
```

**3. Change-Agent: Toward Interactive Comprehensive Remote Sensing Change Interpretation and Analysis,** ***IEEE TGRS 2024***
- Paper: https://ieeexplore.ieee.org/search/searchresult.jsp?newsearch=true&queryText=Change-Agent%3A+Toward+Interactive+Comprehensive+Remote+Sensing+Change+Interpretation+and+Analysis
- Code: -
```bibtex
@article{changeagenttowardinteractive2024,
  title={Change-Agent: Toward Interactive Comprehensive Remote Sensing Change Interpretation and Analysis},
  journal={IEEE TGRS},
  year={2024},
  url={https://ieeexplore.ieee.org/search/searchresult.jsp?newsearch=true&queryText=Change-Agent%3A+Toward+Interactive+Comprehensive+Remote+Sensing+Change+Interpretation+and+Analysis},
  note={Verified | An interactive temporal-analysis system combining change detection, captioning, and question-driven analysis.}
}
```

**4. ChangeChat: An Interactive Model for Remote Sensing Change Analysis via Multimodal Instruction Tuning,** ***arXiv 2024***
- Paper: https://arxiv.org/search/?query=ChangeChat%3A+An+Interactive+Model+for+Remote+Sensing+Change+Analysis+via+Multimodal+Instruction+Tuning&searchtype=title
- Code: https://github.com/Chen-Yang-Liu/ChangeChat
```bibtex
@article{changechatinteractivemodelremote2024,
  title={ChangeChat: An Interactive Model for Remote Sensing Change Analysis via Multimodal Instruction Tuning},
  journal={arXiv},
  year={2024},
  url={https://arxiv.org/search/?query=ChangeChat%3A+An+Interactive+Model+for+Remote+Sensing+Change+Analysis+via+Multimodal+Instruction+Tuning&searchtype=title},
  note={Substantially verified | Supports change description, question answering, and mask-level grounding through temporal instruction tuning.}
}
```

**5. ChangeMinds: Multi-Task Framework for Detecting and Describing Changes in Remote Sensing,** ***arXiv 2024***
- Paper: https://arxiv.org/search/?query=ChangeMinds%3A+Multi-Task+Framework+for+Detecting+and+Describing+Changes+in+Remote+Sensing&searchtype=title
- Code: -
```bibtex
@article{changemindsmultitaskframework2024,
  title={ChangeMinds: Multi-Task Framework for Detecting and Describing Changes in Remote Sensing},
  journal={arXiv},
  year={2024},
  url={https://arxiv.org/search/?query=ChangeMinds%3A+Multi-Task+Framework+for+Detecting+and+Describing+Changes+in+Remote+Sensing&searchtype=title},
  note={Stable preprint | Jointly learns change segmentation and change captioning.}
}
```

**6. EarthDial: Turning Multi-Sensory Earth Observations to Interactive Dialogues,** ***arXiv 2024***
- Paper: https://arxiv.org/search/?query=EarthDial%3A+Turning+Multi-Sensory+Earth+Observations+to+Interactive+Dialogues&searchtype=title
- Code: -
```bibtex
@article{earthdialturningmultisensory2024,
  title={EarthDial: Turning Multi-Sensory Earth Observations to Interactive Dialogues},
  journal={arXiv},
  year={2024},
  url={https://arxiv.org/search/?query=EarthDial%3A+Turning+Multi-Sensory+Earth+Observations+to+Interactive+Dialogues&searchtype=title},
  note={Boundary—retained | Retained because multi-temporal and multi-sensor dialogue is a major declared capability; broader single-image capabilities are secondary to this list.}
}
```

**7. GeoLLaVA: Efficient Fine-Tuned Vision-Language Models for Temporal Change Detection in Remote Sensing,** ***arXiv 2024***
- Paper: https://arxiv.org/search/?query=GeoLLaVA%3A+Efficient+Fine-Tuned+Vision-Language+Models+for+Temporal+Change+Detection+in+Remote+Sensing&searchtype=title
- Code: -
```bibtex
@article{geollavaefficientfinetuned2024,
  title={GeoLLaVA: Efficient Fine-Tuned Vision-Language Models for Temporal Change Detection in Remote Sensing},
  journal={arXiv},
  year={2024},
  url={https://arxiv.org/search/?query=GeoLLaVA%3A+Efficient+Fine-Tuned+Vision-Language+Models+for+Temporal+Change+Detection+in+Remote+Sensing&searchtype=title},
  note={Stable preprint | Adapts LLaVA-style models to temporal change detection, description, and dialogue.}
}
```

**8. RSUniVLM: A Unified Vision-Language Model for Remote Sensing via Granularity-Oriented Mixture of Experts,** ***arXiv 2024***
- Paper: https://arxiv.org/search/?query=RSUniVLM%3A+A+Unified+Vision-Language+Model+for+Remote+Sensing+via+Granularity-Oriented+Mixture+of+Experts&searchtype=title
- Code: -
```bibtex
@article{rsunivlmunifiedvisionlanguage2024,
  title={RSUniVLM: A Unified Vision-Language Model for Remote Sensing via Granularity-Oriented Mixture of Experts},
  journal={arXiv},
  year={2024},
  url={https://arxiv.org/search/?query=RSUniVLM%3A+A+Unified+Vision-Language+Model+for+Remote+Sensing+via+Granularity-Oriented+Mixture+of+Experts&searchtype=title},
  note={Boundary—retained | Retained because temporal QA and change grounding are core granularity levels in the unified formulation.}
}
```

**9. Show Me What and Where Has Changed? Question Answering and Grounding for Remote Sensing Change Detection,** ***arXiv 2024***
- Paper: https://arxiv.org/abs/2410.23828
- Code: -
```bibtex
@article{showmewhatwhere2024,
  title={Show Me What and Where Has Changed? Question Answering and Grounding for Remote Sensing Change Detection},
  journal={arXiv},
  year={2024},
  url={https://arxiv.org/abs/2410.23828},
  note={Stable preprint | VisTA jointly answers change questions and predicts spatial change masks, making it a central change-grounding work.}
}
```

**10. TEOChat: A Large Vision-Language Assistant for Temporal Earth Observation Data,** ***arXiv 2024***
- Paper: https://arxiv.org/search/?query=TEOChat%3A+A+Large+Vision-Language+Assistant+for+Temporal+Earth+Observation+Data&searchtype=title
- Code: https://github.com/jirvin16/TEOChat
```bibtex
@article{teochatlargevisionlanguage2024,
  title={TEOChat: A Large Vision-Language Assistant for Temporal Earth Observation Data},
  journal={arXiv},
  year={2024},
  url={https://arxiv.org/search/?query=TEOChat%3A+A+Large+Vision-Language+Assistant+for+Temporal+Earth+Observation+Data&searchtype=title},
  note={Substantially verified | A temporal Earth-observation assistant supporting image sequences, change questions, and grounded temporal reasoning.}
}
```

**11. UniRS: Unifying Multi-Temporal Remote Sensing Tasks through Vision-Language Models,** ***arXiv 2024***
- Paper: https://arxiv.org/search/?query=UniRS%3A+Unifying+Multi-Temporal+Remote+Sensing+Tasks+through+Vision-Language+Models&searchtype=title
- Code: -
```bibtex
@article{unirsunifyingmultitemporal2024,
  title={UniRS: Unifying Multi-Temporal Remote Sensing Tasks through Vision-Language Models},
  journal={arXiv},
  year={2024},
  url={https://arxiv.org/search/?query=UniRS%3A+Unifying+Multi-Temporal+Remote+Sensing+Tasks+through+Vision-Language+Models&searchtype=title},
  note={Stable preprint | Unifies multiple temporal remote sensing tasks through a shared vision-language instruction model.}
}
```

**12. ChangeQuery: Advancing Remote Sensing Change Analysis for Natural and Human-Induced Disasters from Visual Detection to Semantic Understanding,** ***arXiv 2026***
- Paper: https://arxiv.org/search/?query=ChangeQuery%3A+Advancing+Remote+Sensing+Change+Analysis+for+Natural+and+Human-Induced+Disasters+from+Visual+Detection+to+Semantic+Understanding&searchtype=title
- Code: -
```bibtex
@article{changequeryadvancingremotesensing2026,
  title={ChangeQuery: Advancing Remote Sensing Change Analysis for Natural and Human-Induced Disasters from Visual Detection to Semantic Understanding},
  journal={arXiv},
  year={2026},
  url={https://arxiv.org/search/?query=ChangeQuery%3A+Advancing+Remote+Sensing+Change+Analysis+for+Natural+and+Human-Induced+Disasters+from+Visual+Detection+to+Semantic+Understanding&searchtype=title},
  note={Stable preprint | Unifies change detection, semantic querying, and disaster-oriented temporal reasoning.}
}
```

**13. ChangeVG: Unified Visual Grounding and Change Interpretation for Remote Sensing,** ***IEEE 2026***
- Paper: https://ieeexplore.ieee.org/search/searchresult.jsp?newsearch=true&queryText=ChangeVG%3A+Unified+Visual+Grounding+and+Change+Interpretation+for+Remote+Sensing
- Code: -
```bibtex
@article{changevgunifiedvisualgrounding2026,
  title={ChangeVG: Unified Visual Grounding and Change Interpretation for Remote Sensing},
  journal={IEEE},
  year={2026},
  url={https://ieeexplore.ieee.org/search/searchresult.jsp?newsearch=true&queryText=ChangeVG%3A+Unified+Visual+Grounding+and+Change+Interpretation+for+Remote+Sensing},
  note={Substantially verified | Jointly models temporal grounding, change masks, and language interpretation.}
}
```

**14. DeltaVLM: Interactive Remote Sensing Image Change Analysis via Instruction-Guided Difference Perception,** ***Remote Sensing 2026***
- Paper: https://search.crossref.org/?q=DeltaVLM%3A+Interactive+Remote+Sensing+Image+Change+Analysis+via+Instruction-Guided+Difference+Perception
- Code: -
```bibtex
@article{deltavlminteractiveremotesensing2026,
  title={DeltaVLM: Interactive Remote Sensing Image Change Analysis via Instruction-Guided Difference Perception},
  journal={Remote Sensing},
  year={2026},
  url={https://search.crossref.org/?q=DeltaVLM%3A+Interactive+Remote+Sensing+Image+Change+Analysis+via+Instruction-Guided+Difference+Perception},
  note={Verified | Instruction-guided temporal VLM supporting change detection, interpretation, and interactive analysis.}
}
```

**15. Forest-Chat: Adapting Vision-Language Agents for Interactive Forest Change Analysis,** ***Ecological Informatics 2026***
- Paper: https://doi.org/10.1016/j.ecoinf.2026.103741
- Code: https://github.com/JamesBrockUoB/ForestChat
```bibtex
@article{brock2026forestchat,
  title={Forest-Chat: Adapting Vision-Language Agents for Interactive Forest Change Analysis},
  author={Brock, James and Zhang, Ce and Anantrasirichai, Nantheera},
  journal={Ecological Informatics},
  volume={95},
  pages={103741},
  year={2026},
  doi={10.1016/j.ecoinf.2026.103741}
}
```

**16. FUSAR-GPT: A Unified Vision-Language Model for SAR Change Understanding,** ***CVPR 2026***
- Paper: https://search.crossref.org/?q=FUSAR-GPT%3A+A+Unified+Vision-Language+Model+for+SAR+Change+Understanding
- Code: -
```bibtex
@inproceedings{fusargptunifiedvision2026,
  title={FUSAR-GPT: A Unified Vision-Language Model for SAR Change Understanding},
  booktitle={CVPR},
  year={2026},
  url={https://search.crossref.org/?q=FUSAR-GPT%3A+A+Unified+Vision-Language+Model+for+SAR+Change+Understanding},
  note={Verified | A SAR-oriented temporal vision-language model with change understanding and language-generation capabilities.}
}
```

**17. JL1-CC&QA: Extending the JL1-CD Benchmark with Change Captioning and Question Answering,** ***arXiv 2026***
- Paper: https://arxiv.org/abs/2606.31745
- Code: https://github.com/circleLZY/JL1-CD
```bibtex
@article{liu2026jl1ccqa,
  title={JL1-CC\&QA: Extending the JL1-CD Benchmark with Change Captioning and Question Answering},
  author={Liu, Ziyuan and Zhu, Ruifei and Ma, Ouqiao and Gu, Yuantao},
  journal={arXiv preprint arXiv:2606.31745},
  year={2026}
}
```

**18. Learning to Change by Critique and Correction: A Synergistic Framework for Remote Sensing Change Detection and Captioning,** ***arXiv 2026***
- Paper: https://arxiv.org/search/?query=Learning+to+Change+by+Critique+and+Correction%3A+A+Synergistic+Framework+for+Remote+Sensing+Change+Detection+and+Captioning&searchtype=title
- Code: -
```bibtex
@article{learningchangebycritique2026,
  title={Learning to Change by Critique and Correction: A Synergistic Framework for Remote Sensing Change Detection and Captioning},
  journal={arXiv},
  year={2026},
  url={https://arxiv.org/search/?query=Learning+to+Change+by+Critique+and+Correction%3A+A+Synergistic+Framework+for+Remote+Sensing+Change+Detection+and+Captioning&searchtype=title},
  note={Stable preprint | Uses critique-and-correction cycles to jointly improve masks and captions.}
}
```

**19. UniChange: A Unified Framework for Remote Sensing Change Detection and Understanding,** ***CVPR 2026***
- Paper: https://search.crossref.org/?q=UniChange%3A+A+Unified+Framework+for+Remote+Sensing+Change+Detection+and+Understanding
- Code: -
```bibtex
@inproceedings{unichangeunifiedframeworkremote2026,
  title={UniChange: A Unified Framework for Remote Sensing Change Detection and Understanding},
  booktitle={CVPR},
  year={2026},
  url={https://search.crossref.org/?q=UniChange%3A+A+Unified+Framework+for+Remote+Sensing+Change+Detection+and+Understanding},
  note={Verified | Unifies mask-level change detection with higher-level semantic interpretation.}
}
```
**Remote Sensing Spatiotemporal Vision–Language Models: A Comprehensive Survey,** ***IEEE GRSM / arXiv 2024***
- Paper: https://arxiv.org/abs/2412.02573
- Code: https://github.com/Chen-Yang-Liu/Awesome-RS-SpatioTemporal-VLMs
```bibtex
@article{liu2024remote,
  title={Remote Sensing Spatiotemporal Vision-Language Models: A Comprehensive Survey},
  author={Liu, Chenyang and Zhang, Jiafan and Chen, Keyan and Wang, Man and Zou, Zhengxia and Shi, Zhenwei},
  journal={arXiv preprint arXiv:2412.02573},
  year={2024}
}
```
