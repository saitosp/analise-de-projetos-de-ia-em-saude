# Painel de regressão + conjunto de reserva — linha de base pré-correções (18/12/2026)

**Etapa A da rodada de correções de 18/12/2026** (após reavaliação do Claude Duet, `docs/reavaliacao-claude-duet-2026-12-18.md`, commit 52ab089c).
Código avaliado: `app/public/index.html` exportado em `workspace/github-export-public/` (commit d3074257, `APP_VERSION` pública v2026.12.18). **Nenhum código foi editado, nenhum artifact foi alterado/publicado e nada foi enviado ao GitHub nesta etapa.**

> **Publicável:** este arquivo inteiro é a versão publicável do painel+reserva (sem dados comerciais, sem dados de paciente) para versionar no repositório na etapa final, se Edson aprovar — sugestão de caminho no repo: `docs/painel-regressao-e-reserva-2026-12-18.md`. Só títulos públicos de artigos/ensaios e resultados de busca.

## Método e limites

- Extraí as funções do `<script>` exportado sem alterar o código (removido só o invólucro IIFE; stubs mínimos de DOM em Node 24) e reproduzi o fluxo de análise: `resolveQuery` → `searchAllPapers(q,25)` + `searchTrialsRetry(q)` → `filterRelevant`/`filterRelevantTrials` → escores exatamente como no código (evidência/maturidade, média, faixas ≥68 Promissor, ≥48 Potencial moderado, senão Incubação; selo clínico = evidência ≥65 e ≥2 ensaios filtrados). Contexto Pesquisa, nenhum dado marcado — como o Duet.
- 35 buscas sequenciais em PT (painel 20 do apêndice do Duet + 3 críticos novos dele + reserva 12), pausa de 0,7 s entre temas, em 18/12/2026 de manhã (America/Sao_Paulo). Quando há aviso de termo central perdido, segui em frente (como quem clica "buscar mesmo assim"), registrando o aviso.
- **429:** OpenAlex e Semantic Scholar responderam HTTP 429 em todas as 5 rodadas em que o fallback foi acionado (Hodgkin, gota, burnout e leitos no painel; extração de diagnósticos na reserva — 5 temas; nos demais o Europe PMC trouxe ≥3 pertinentes e o fallback nem foi acionado). Não insisti nessas fontes além do retry que o próprio motor faz nas fontes primárias. Isso explica a única divergência relevante vs. Duet: ocupação de leitos 8 mantidos aqui vs. 16 lá (Incubação 21 vs. 28) — os demais 19 temas do painel reproduziram exatamente nº mantidos, ensaios, faixa e nota do Duet, o que valida o harness.
- **Pertinência classificada pelos títulos mantidos**, não pelos resumos inteiros (mesmo limite do Duet): um artigo pode citar o termo só no resumo e parecer fora do tema no título — por isso registro "X/N títulos com o termo-chave" como sinal, não como prova isolada. A classificação limpo/parcial/fora combina esse sinal com a leitura dos títulos.
- EN do painel não foi rerodado (economia de APIs; Duet já registrou PT/EN). Reserva tem equivalente EN registrado para uso futuro, ainda não rodado.
- Sem ficha ≠ erro: zero pertinente com aviso honesto é resultado correto para tema sem evidência. Nesta rodada nenhum tema deu zero — inclusive o R10, desenhado para isso (ver falha).

## Casos críticos da reavaliação (resumo)

Retinopatia da prematuridade → retinopatia diabética; hipoglicemia no DM1 → diabetes em geral; glosas → mistura sem relação; pneumotórax → radiografia de tórax em geral; gota → artigos de 1899/1986 sem IA via Crossref; mamografia (Incubação 37) abaixo de fraude (Potencial moderado 55) e de pneumotórax genérico (52). **Todos reproduzidos nesta linha de base** (detalhe nas tabelas). Mecanismo comum visível no código: o termo que define o problema traduz, mas cai em `extraStrong` e só é exigido se houver `techConcept` sem `techniqueConcept` (`isRelevantText`); sem tecnologia/modalidade curada, o termo central não é exigido de nenhum artigo.

## Conjunto de reserva (12 temas novos)

Diferentes dos 20 do painel e dos 12 novos do Duet. Não usados para ajustar filtro nenhum até aqui — é esse o valor deles na próxima rodada.


| # | Categoria | Tema PT | Equivalente EN | Consulta EN esperada (conceitos) | Termos obrigatórios nos mantidos | Falha |
|---|---|---|---|---|---|---|
| R1 | recorte de doença-mãe (subtipo) | Detecção de câncer de próstata clinicamente significativo na ressonância magnética | Detection of clinically significant prostate cancer on MRI | prostate cancer + clinically significant + magnetic resonance | prostate + (cancer/carcinoma) + significant/clinically significant; MRI/magnetic resonance | ficha de câncer de próstata em geral ou de RM de outra doença sem "clinically significant" |
| R2 | recorte de população | Diagnóstico de pneumonia em crianças na radiografia de tórax | Diagnosis of pneumonia in children on chest radiographs | pneumonia + children/pediatric + chest radiograph | pneumonia + child/children/pediatric/paediatric/infant | pneumonia de adultos em geral (sem recorte pediátrico) |
| R3 | recorte de doença-mãe (forma aguda) | Predição de mortalidade em pacientes com insuficiência cardíaca aguda | Mortality prediction in acute heart failure patients | mortality + acute heart failure | heart failure + acute; mortalidade/mortality/death | insuficiência cardíaca crônica/geral sem "acute" |
| R4 | operacional | Previsão de cancelamento de cirurgias eletivas | Prediction of elective surgery cancellations | cancellation + elective surgery/surgeries | cancellation/cancelled + surgery/surgical/operating | cancelamento de consultas ou cirurgia sem cancelamento |
| R5 | operacional (texto/NLP) | Extração de diagnósticos de evoluções clínicas em texto livre | Extraction of diagnoses from free-text clinical notes | diagnosis extraction + clinical notes/progress notes + free text/NLP | diagnosis/diagnoses + clinical note/record/text + extraction/NLP | NLP clínico genérico sem extração de diagnósticos |
| R6 | clínico maduro | Detecção de fibrilação atrial em eletrocardiograma | Atrial fibrillation detection on electrocardiogram | atrial fibrillation + electrocardiogram/ECG | atrial fibrillation/AF + ECG/electrocardiogram | ECG em geral (outras arritmias) sem fibrilação atrial |
| R7 | clínico maduro | Segmentação de tumores cerebrais na ressonância magnética | Brain tumor segmentation on MRI | brain tumor/tumour + segmentation + magnetic resonance | brain + tumor/tumour/glioma + segmentation | segmentação de outro órgão ou tumor cerebral sem segmentação |
| R8 | nicho, pouca literatura (selo escassa) | Detecção de hanseníase em imagens de lesões de pele | Leprosy detection in skin lesion images | leprosy + skin lesion/image | leprosy/Hansen + skin/lesion/image | lesões de pele/melanoma em geral sem hanseníase; ou zero se houver literatura específica |
| R9 | nicho (selo escassa) | Classificação de úlceras de pé diabético em fotos | Diabetic foot ulcer classification in photographs | diabetic foot + ulcer + photo/image | diabetic foot + ulcer/wound | pé diabético sem úlcera, ou feridas em geral |
| R10 | sem evidência específica esperada | Classificação de dor lombar crônica por voz | Chronic low back pain classification by voice | chronic low back pain + voice/speech | low back pain/lumbago + voice/speech/audio | ficha de dor crônica/voz em geral apresentada como evidência do tema; esperado: zero/escassa com aviso honesto |
| R11 | recorte de população (início precoce) | Rastreamento de câncer colorretal em adultos jovens | Colorectal cancer screening in young adults | colorectal cancer + screening + young adults/early-onset | colorectal/colon + cancer + young/early-onset/adults under 50 | rastreamento colorretal em geral (população >50) sem recorte jovem |
| R12 | clínico (risco) | Predição de acidente vascular cerebral em pacientes com fibrilação atrial | Stroke prediction in patients with atrial fibrillation | stroke + atrial fibrillation | stroke/cerebrovascular + atrial fibrillation | AVC em geral ou FA sem AVC |

## Linha de base — resumo

| Grupo | Limpos | Parciais | Fora do tema/recorte |
|---|---|---|---|
| Painel 20 (PT) | 13 (incl. mamografia limpa mas com escore baixo) | 6 (Hodgkin, hemorragia, ECG/UBS, gota, burnout, leitos) | 1 (pneumotórax) |
| Críticos novos do Duet (3) | 0 | 0 | 3 (prematuridade, hipoglicemia, glosas) |
| Reserva 12 | 1 (pé diabético, com ruído) | 6 (próstata, pneumonia infantil, IC aguda, segmentação cerebral, colorretal jovem, AVC+FA) | 5 (cancelamento de cirurgias, extração de diagnósticos, FA no ECG, hanseníase, dor lombar por voz) |

Leitura: no painel conhecido o motor acerta a maioria; **fora dele, o recorte que define o problema se perde na maioria dos casos** (reserva: só pé diabético sai essencialmente limpo). Falhas novas que o Duet não tinha visto: cancelamento de cirurgia traz hotel/voo; hanseníase vira melanoma com Potencial moderado 49; fibrilação atrial no ECG vira ECG genérico com 64 (acima de mamografia e retinopatia diabética); dor lombar por voz gera ficha genérica em vez de evidência escassa. Escores seguem sem discriminar: FA genérica 64 e hanseníase errada 49 > mamografia 37 e segmentação cerebral 30.

## Resultados por tema

Legenda: mantidos = artigos após filtro (ensaios filtrados entre parênteses); bruto = retornados antes do filtro.


### Painel de 20 temas (PT)

| Tema | Consulta EN gerada | Mantidos (ensaios) / bruto | Veredito | Avisos (termo central perdido) | Fontes que falharam | Leitura |
|---|---|---|---|---|---|---|
| Detecção de câncer de pele pela câmera do celular | `detection skin cancer smartphone camera` | 5 (1) / 25 art., 8 ens. | Incubação 35 (ev 40, mat 30) | — | — | **limpo** — 5/5 do tema; filtro estreito (Duet: idêntico) |
| Medição de carga tumoral no PET/CT de linfoma de Hodgkin | `measurement tumor burden pet ct hodgkin lymphoma` | 9 (0) / 47 art., 1 ens. | Incubação 25 (ev 18, mat 32) | — | OpenAlex (HTTP 429); Semantic Scholar (HTTP 429) | **parcial** — Hodgkin presente; entram 2 não-Hodgkin/DLBCL e comentários sem IA via Crossref (3/9 sem termo de IA no título) |
| Classificação de nódulos pulmonares na tomografia | `classification pulmonary nodules computed tomography` | 13 (2) / 25 art., 10 ens. | Incubação 35 (ev 18, mat 52) | — | — | **limpo** — nódulos pulmonares/TC; 1 raio-X comparativo |
| Rastreamento de retinopatia diabética com fotos de fundo de olho | `screening diabetic retinopathy fundus photography` | 14 (6) / 25 art., 10 ens. | Potencial moderado 52 (ev 39, mat 65) | — | — | **limpo** — retinopatia diabética |
| Detecção de câncer de mama na mamografia | `detection breast cancer mammography` | 9 (2) / 25 art., 10 ens. | Incubação 37 (ev 32, mat 42) | — | — | **limpo, escore baixo p/ campo maduro** — 9/9 mamografia/mama, mas Incubação 37 < fraude 55 |
| Detecção de pneumotórax na radiografia de tórax | `detection pneumothorax chest radiograph` | 25 (7) / 25 art., 10 ens. | Potencial moderado 52 (ev 18, mat 85) | — | — | **FORA DO TEMA** — 0/25 títulos com pneumothorax: COVID, TB, Chagas, câncer de pulmão (conceito exigido é só radiograph; pneumothorax/chest são extraStrong ignorados sem techConcept) |
| Detecção de hemorragia intracraniana na tomografia de crânio | `detection hemorrhage computed tomography skull` | 7 (0) / 25 art., 2 ens. | Incubação 33 (ev 35, mat 30) | intracraniana | — | **parcial** — aviso intracraniana (perda real); títulos pertinentes segundo Duet |
| Detecção de pólipos na colonoscopia | `detection polyps colonoscopy` | 4 (3) / 25 art., 10 ens. | Potencial moderado 52 (ev 71, mat 32) | — | — | **limpo** — selo legítimo não disparou aqui (ev<65); 3 ensaios de pólipos |
| Leitura automática de eletrocardiograma em unidades básicas de saúde | `automated electrocardiogram unit health` | 17 (6) / 25 art., 10 ens. | Promissor 68 (ev 64, mat 72) | Leitura, básicas | — | **parcial** — ECG com IA em geral, 0/17 atenção primária no título; avisos falsos Leitura/básicas; Promissor 68 inflado p/ o recorte |
| Predição de sepse neonatal na UTI neonatal | `prediction neonatal sepsis intensive care unit` | 13 (1) / 25 art., 4 ens. | Incubação 33 (ev 18, mat 48) | — | — | **limpo** — sepse neonatal |
| Gota em pacientes com alta taxa de ácido úrico | `gout patients discharge uric acid` | 21 (0) / 67 art., 0 ens. | Incubação 30 (ev 18, mat 41) | taxa | OpenAlex (HTTP 429); Semantic Scholar (HTTP 429) | **parcial/grave** — 21 mantidos, 18 Crossref, anos 1899/1917/1963/1979/1986, quase nenhum de IA; 'alta'→discharge sem aviso; aviso falso 'taxa' |
| Saúde mental de profissionais de saúde com burnout | `mental health professionals burnout` | 10 (0) / 74 art., 10 ens. | Incubação 24 (ev 18, mat 29) | — | OpenAlex (HTTP 429); Semantic Scholar (HTTP 429) | **parcial** — 10/10 burnout, mas 7 Crossref incl. 2010 sem IA; sem selo (correto) |
| Chatbot para orientar gestantes no pré-natal | `chatbot pregnant women prenatal` | 6 (1) / 25 art., 2 ens. | Incubação 35 (ev 37, mat 32) | — | — | **limpo** — chatbot/pré-natal |
| Previsão de surtos de dengue com dados climáticos | `prediction outbreaks dengue data climatic` | 5 (0) / 25 art., 0 ens. | Incubação 21 (ev 18, mat 24) | — | — | **limpo** — dengue/clima |
| Detecção de quedas em idosos com sensores domiciliares | `detection falls elderly sensors home` | 13 (4) / 25 art., 10 ens. | Incubação 45 (ev 29, mat 60) | — | — | **limpo** — quedas/idosos |
| Detecção de fraude em contas hospitalares | `detection fraud hospital billing accounts` | 5 (0) / 25 art., 0 ens. | Potencial moderado 55 (ev 84, mat 26) | — | — | **limpo, escore alto** — 5/5 fraude; Potencial moderado 55 > mamografia 37 |
| Previsão de faltas a consultas agendadas no ambulatório | `prediction no-show scheduled appointments outpatient` | 4 (0) / 15 art., 6 ens. | Incubação 19 (ev 18, mat 20) | — | — | **limpo** — no-show; só 4 mantidos |
| Transcrição automática de consultas médicas | `transcription automated medical consultations` | 12 (2) / 25 art., 4 ens. | Incubação 45 (ev 41, mat 49) | — | — | **limpo** — transcrição de consultas |
| Otimização de escalas de enfermagem | `nurse staffing schedules` | 6 (0) / 25 art., 2 ens. | Incubação 33 (ev 37, mat 28) | Otimização | — | **limpo** — aviso falso Otimização (otimizar traduz, otimização não) |
| Previsão de ocupação de leitos hospitalares | `prediction occupancy beds hospital` | 8 (0) / 74 art., 1 ens. | Incubação 21 (ev 18, mat 24) | — | OpenAlex (HTTP 429); Semantic Scholar (HTTP 429) | **parcial** — 8 mantidos (Duet 16) — diferença por 429 OpenAlex/Semantic nesta rodada; parte Crossref |

Títulos mantidos:


**Detecção de câncer de pele pela câmera do celular** — conceitos exigidos: skin cancer, smartphone/wearable; extraStrong não exigidos: —

- [2025 · Europe PMC] AI-driven skin cancer detection from smartphone images: A hybrid model using ViT, adaptive thresholding, black-hat transformation, and XGBoost.
- [2026 · Europe PMC] Artificial intelligence-based smartphone application for skin cancer detection: a prospective diagnostic accuracy study.
- [2025 · Europe PMC] Assessment of a Smartphone-Based Neural Network Application for the Risk Assessment of Skin Lesions under Real-World Conditions.
- [2024 · Europe PMC] [Artificial intelligence integrated in a smartphone app is accurate in diagnosing melanoma in individuals with lighter skin color.]
- [2025 · Europe PMC] Equity and Generalizability of Artificial Intelligence for Skin-Lesion Diagnosis Using Clinical, Dermoscopic, and Smartphone Images: A Systematic Review and Meta-Analysis.
- [ensaio · ClinicalTrials.gov] ARTIficial Intelligence-based Smartphone Application for Skin Cancer Detection

**Medição de carga tumoral no PET/CT de linfoma de Hodgkin** — conceitos exigidos: Hodgkin, tumor burden/TMTV, PET; extraStrong não exigidos: measurement

- [2025 · Europe PMC] AI Improves Agreement and Reduces Time for Quantifying Metabolic Tumour Burden in Hodgkin Lymphoma.
- [2024 · Europe PMC] Metabolic tumour volume in Hodgkin lymphoma-A comparison between manual and AI-based analysis.
- [2026 · PubMed] MedNeXt-Based Automated Tumor Segmentation and TMTV Prognostication in Hodgkin Lymphoma PET Images: A Retrospective Study.
- [2026 · PubMed] A convolutional neural network for fully automated total metabolic tumor volume delineation in patients with aggressive Non-Hodgkin lymphoma.
- [2026 · PubMed] Fully automated determination of metabolic tumor volume in Hodgkin lymphoma.
- [2024 · Crossref] Comment on “Prognostic Value of Baseline Tumor Burden and Tumor Dissemination Extracted From 18F-FDG PET/CT in a Cohort of Adult Patients With Early or Advanced Hodgkin Lymphoma”
- [2023 · Crossref] Assessment of Response to Immunotherapy in Patients with Hodgkin Lymphoma: Towards Quantifying Changes in Tumor Burden Using FDG-PET/CT
- [2026 · Crossref] Risk Stratification in Pediatric Non-Hodgkin Lymphoma Using Maximum Tumor Dissemination and Metabolic Tumor Burden on Baseline 18F-FDG PET/CT
- [s/ano · Crossref] Artificial Intelligence for 18F-FDG PET/CT prognosis in diffuse large B-cell lymphoma

**Classificação de nódulos pulmonares na tomografia** — conceitos exigidos: pulmonary nodule, computed tomography; extraStrong não exigidos: —

- [2026 · Europe PMC] Artificial intelligence for automated lung nodule detection in chest computed tomography scans.
- [2026 · Europe PMC] Application of Artificial Intelligence in Chest X-ray for Assessing Lung Nodule Malignancy Risk in Comparison to Computed Tomography
- [2026 · Europe PMC] Artificial Intelligence Model-based Iterative Reconstruction for Lung Ultra-lowdose CT: Image Quality, Ground-glass Nodules Detectability, and Lung-RADS Evaluation.
- [2026 · Europe PMC] A narrative review on CT-based evaluation and prediction of lung nodule growth: current status and future directions.
- [2027 · Europe PMC] Improvement of Lung Nodule Volumetric Accuracy with Photon-counting Computed Tomography Over Energy-integrating Computed Tomography in Low-dose Screening: A Phantom Study.
- [2026 · Europe PMC] Impact of CT slice thickness reduction algorithm on AI-based lung nodule detection in chest CTs of colorectal cancer patients.
- [2026 · Europe PMC] Pediatric-specific computer-aided detection of lung nodules in computed tomography scans.
- [2025 · Europe PMC] Establishing an AI-based diagnostic framework for pulmonary nodules in computed tomography.
- [2026 · Europe PMC] Radiomic Feature Stability in Low-Dose CT and 3D Segmentation for Pulmonary Nodules: Phantom and Multicenter Evaluation.
- [2026 · Europe PMC] Diagnostic performance of machine learning models based on dual-phase 99mTc-MIBI SPECT/CT semiquantitative parameters for differentiating benign and malignant pulmonary nodules.
- [2026 · Europe PMC] Machine/Deep Learning-Based Position Prediction of Pulmonary Nodules in Free- Breathing CT-Guided Lung Puncture: A Single-Center Prospective Cohort Study
- [2026 · Europe PMC] Benchmarking of AI and Radiologists for Indeterminate Lung Nodule Malignancy Risk Estimation at Screening CT: The LUNA25 Challenge.
- [2026 · Europe PMC] Comparative Performance of 3 Artificial Intelligence Systems for Lung Nodule Characterization in Low-Dose Computed Tomography Screening.
- [ensaio · ClinicalTrials.gov] Deep Learning Time-Series Prediction of Long-Term Growth Patterns of Pulmonary Ground-Glass Nodules Using Serial CT
- [ensaio · ClinicalTrials.gov] AI Determine Malignancy of GGO on Chest CT

**Rastreamento de retinopatia diabética com fotos de fundo de olho** — conceitos exigidos: retinopathy; extraStrong não exigidos: diabetic, fundus, photography

- [2027 · Europe PMC] Artificial intelligence in diabetic retinopathy: From deep learning to foundation models, clinical translation, and real-world deployment.
- [2026 · Europe PMC] Deep Learning-Enabled Diabetic Retinopathy Screening: A Techno-Clinical Revolution or Just More Artificial Intelligence Hype?
- [2026 · Europe PMC] Artificial intelligence driven prognostic models for predicting diabetic retinopathy risk in type 2 diabetes mellitus: A systematic review.
- [2025 · Europe PMC] Diagnosis of Diabetic Retinopathy Using Artificial Intelligence
- [2026 · Europe PMC] Artificial intelligence-driven diabetic retinopathy research: mapping the evolution, coupling, and global collaboration landscape (1996-2026).
- [2026 · Europe PMC] Artificial intelligence applications in OCT and OCTA for diabetic retinopathy: A systematic review.
- [2026 · Europe PMC] AI Frameworks for the Early Detection and Management of Diabetic Retinopathy: A Real-World Application.
- [2026 · Europe PMC] Artificial intelligence for early detection of diabetic retinopathy: A vision transformer-based approach.
- [2026 · Europe PMC] AI-Driven Retinal Screening: A Stacked Machine Learning Framework for Automated Diabetic Retinopathy Detection in Routine Medical Checkups Using a Public Fundus Database
- [2025 · Europe PMC] Artificial Intelligence for Diabetic Retinopathy Screening: Performance of Deep Learning Models
- [2025 · Europe PMC] Artificial intelligence-based apps for screening and diagnosing diabetic retinopathy and common ocular disorders.
- [2026 · Europe PMC] Development and application of an artificial intelligence-based quantitative system for white without pressure in myopic retinopathy.
- [2026 · Europe PMC] Artificial Intelligence Applications in Sickle Cell Retinopathy Imaging: Current Progress, Challenges, and Future Directions.
- [s/ano · Europe PMC] Diabetic Retinopathy Screening in Primary Care: A Narrative Review of Current Evidence, Teleophthalmology, and Artificial Intelligence
- [ensaio · ClinicalTrials.gov] Assessing of Artificial Intelligence-based Software Platform for Diabetic Retinopathy Screening
- [ensaio · ClinicalTrials.gov] Comparison of Aurora Fundus Camera With Traditional Camera in Diabetic Retinopathy With Visual Artificial Intelligence
- [ensaio · ClinicalTrials.gov] Automated Screening of Diabetic Retinopathy Using a Smartphone-based Camera
- [ensaio · ClinicalTrials.gov] The Diabetic Retinopathy Screening, Prevention and Control Program
- [ensaio · ClinicalTrials.gov] Artificial Intelligence-Aided Screening for Patients With Diabetic Retinopathy and Age-related Macular Degeneration in Family Medicine and Geriatric Medicine Outpatient Clinics
- [ensaio · ClinicalTrials.gov] Evaluation of NeoRetina Artificial Intelligence Algorithm for the Screening of Diabetic Retinopathy at the CHUM

**Detecção de câncer de mama na mamografia** — conceitos exigidos: breast cancer, mammography; extraStrong não exigidos: —

- [2026 · Europe PMC] Comparative 10-year performance of mammography artificial intelligence, polygenic, and clinical breast cancer risk models in the Kaiser Permanente Research Bank.
- [2025 · Europe PMC] Enhancing breast cancer detection on screening mammogram using self-supervised learning and a hybrid deep model of Swin Transformer and convolutional neural networks.
- [2026 · Europe PMC] Evaluating the Performance of Mammogram-Based AI Risk Model in Predicting Subsequent Breast Cancer in Women with a Prior History of Breast Cancer.
- [2025 · Europe PMC] MammosighTR: Nationwide Breast Cancer Screening Mammogram Dataset with BI-RADS Annotations for Artificial Intelligence Applications.
- [2026 · Europe PMC] Generalizability of an AI-based mammogram risk score (MRS) for breast cancer among diverse populations of women.
- [2025 · Europe PMC] Mammogram mastery: Breast cancer image classification using an ensemble of deep learning with explainable artificial intelligence.
- [2026 · Europe PMC] Current state of mammography-based artificial intelligence for future breast cancer risk prediction: a systematic review.
- [2023 · Europe PMC] Recent advancements in machine learning and deep learning-based breast cancer detection using mammograms.
- [2025 · Europe PMC] Artificial intelligence improves mammography-based breast cancer risk prediction.
- [ensaio · ClinicalTrials.gov] A Trial Comparing Screening Mammography With and Without Assistance From Artificial Intelligence for Breast Cancer Detection and Recall Rates in Adult Patients
- [ensaio · ClinicalTrials.gov] Artificial Intelligence in Mammography-Based Breast Cancer Screening

**Detecção de pneumotórax na radiografia de tórax** — conceitos exigidos: radiograph; extraStrong não exigidos: pneumothorax, chest

- [2026 · Europe PMC] Enhancing Diagnostic Accuracy in Lung Cancer: Evaluating the Performance of a Cutting-edge Artificial Intelligence Algorithm for Pulmonary Nodule Detection in Chest Radiographs.
- [2026 · Europe PMC] Zero-code deep learning platform for diagnosing tuberculosis and COVID-19 via chest X-ray findings.
- [2026 · Europe PMC] MultiCaRe-Thorax: A Curated Benchmark Dataset and Reproducible Labeling Framework for Multi-Label Thoracic Disease Classification in Chest X-Ray Imaging.
- [2026 · Europe PMC] Explainable Deep Learning for COVID-19 and Pneumonia Classification in Chest X-ray Images Using Layer-Wise Relevance Propagation.
- [2026 · Europe PMC] Exploring the potential of DL for Chagas disease screening using chest x-rays.
- [2026 · Europe PMC] Adaptive glass-box multimodal diagnosis via transformer-GNN fusion for context-aware chest X-ray interpretation.
- [2026 · Europe PMC] [Diagnosis of congenital heart disease using Deep Learning in pediatric chest X-rays: A proof of concept].
- [2026 · Europe PMC] Comments on "Artificial Intelligence-Driven Drafting of Chest X-Ray Reports: 2025 Position Statement From the Korean Society of Thoracic Radiology Based on an Expert Survey".
- [2026 · Europe PMC] Response to Comments on "Artificial Intelligence-Driven Drafting of Chest X-Ray Reports: 2025 Position Statement From the Korean Society of Thoracic Radiology Based on an Expert Survey".
- [2026 · Europe PMC] Artificial intelligence improves chest X-ray interpretation employing magnetic resonance imaging as ground truth in patients with cystic fibrosis.
- [2026 · Europe PMC] Automated aortic calcification detection in chest x-rays using a convolutional neural network: A FHIR-enabled workflow
- [2026 · Europe PMC] A 19-layer convolutional neural network for accurate COVID-19 detection in chest X-ray images: comparative analysis with pretrained networks.
- [2025 · Europe PMC] Correction to "Evaluating Artificial Intelligence and Traditional Learning Tools for Chest X-Ray Interpretation: A Descriptive Study".
- [2026 · Europe PMC] Fog/Edge-Aware State Space Models for Multi-Task Chest X-Ray Report Generation and Lesion Detection.
- [2026 · Europe PMC] AI-Assisted Chest X-Ray Interpretation in Resource-Limited Settings: LuAna Stepped-Wedge Trial Protocol.
- [2026 · Europe PMC] Comments on "Artificial Intelligence-Driven Drafting of Chest X-Ray Reports: 2025 Position Statement From the Korean Society of Thoracic Radiology Based on an Expert Survey".
- [2026 · Europe PMC] Response to Comments on "Artificial Intelligence-Driven Drafting of Chest X-Ray Reports: 2025 Position Statement From the Korean Society of Thoracic Radiology Based on an Expert Survey".
- [2026 · Europe PMC] Adversarial Vulnerabilities in Chest X-Ray Classification: Implications for Trustworthy Tuberculosis Screening and Detection
- [2026 · Europe PMC] PRISM: a novel deep learning framework with resilient fuzzy whale optimization for automated COVID-19 detection from chest X-rays.
- [2026 · Europe PMC] The Impact of AI on Eye Gaze Patterns in Chest X-Ray Interpretation: An Eye Tracking Study of Novice and Expert Radiologists.
- [2026 · Europe PMC] Comparison of chest X-ray radiography AI model to comorbidities for predicting intensive care unit admission for COVID-19.
- [2026 · Europe PMC] Beam-hardening correction in clinical x-ray dark-field chest radiography using deep-learning-based bone segmentation.
- [2025 · Europe PMC] A deep learning AI model for determining the relationship between X-Ray detectors and patient positioning in chest radiography.
- [2026 · Europe PMC] Artificial intelligence for chest radiography: an overview of techniques, challenges, and future directions.
- [2026 · Europe PMC] Performance Comparison Between Two Versions of a Commercial Artificial Intelligence System for Chest Radiograph Interpretation: A Multicenter Study.
- [ensaio · ClinicalTrials.gov] xrAI - Improving Quality and Efficiency in Chest Radiograph Interpretation
- [ensaio · ClinicalTrials.gov] Retrospective Study of Carebot AI CXR Performance in Preclinical Practice
- [ensaio · ClinicalTrials.gov] Multicenter Validation Study of an Artificial Intelligence Tool for Automatic Classification of Chest X-rays
- [ensaio · ClinicalTrials.gov] xrAI - Improving Quality and Efficiency in Chest Radiograph Interpretation by Radiologists
- [ensaio · ClinicalTrials.gov] AI-Assisted Chest X-Ray for Misplaced Endotracheal and Nasogastric Tubes and Pneumothorax in Emergency and Critical Care Settings
- [ensaio · ClinicalTrials.gov] AI Assistance for Detecting Chest X-ray Abnormalities in Emergency Department Patients
- [ensaio · ClinicalTrials.gov] AI Assisted Detection of Chest X-Rays

**Detecção de hemorragia intracraniana na tomografia de crânio** — conceitos exigidos: computed tomography; extraStrong não exigidos: hemorrhage, skull

- [2026 · Europe PMC] Deep learning for intracranial hemorrhage detection and classification in brain CT scans: a systematic review and hybrid model approach.
- [2026 · Europe PMC] CT-based prediction of hematoma expansion and adverse outcomes after intracerebral hemorrhage: evidence appraisal, artificial intelligence translation, and GeroScience perspectives.
- [2026 · Europe PMC] Explainable Artificial Intelligence in Non-Contrast Brain Computed Tomography Scan for Intracerebral Hemorrhage: A Scoping Review.
- [2025 · Europe PMC] Evaluation of a Deep Learning Tool for Detecting Large Vessel Occlusion and Intracranial Hemorrhage on Noncontrast Computed Tomography Scans.
- [2026 · Europe PMC] Postdeployment Monitoring of Artificial Intelligence Software for Detection of Intracranial Hemorrhage on Head CT: Performance Variation Across Practice Sites.
- [2026 · Europe PMC] Diagnostic Accuracy and Time Efficiency of Artificial Intelligence for Intracranial Hemorrhage Detection on Emergency Brain CT.
- [2025 · Europe PMC] Evaluating the value of machine learning models for predicting hematoma expansion in acute spontaneous intracerebral hemorrhage based on CT imaging features of hematomas and surrounding oedema.

**Detecção de pólipos na colonoscopia** — conceitos exigidos: polyps, colonoscopy; extraStrong não exigidos: —

- [2026 · Europe PMC] Computer-Assisted Detection (CADe) of colonic polyps during colonoscopy reduces cancer-related healthcare costs - a single Singaporean institution cost effectiveness analysis.
- [2023 · Europe PMC] The application of artificial intelligence in improving colonoscopic adenoma detection rate: Where are we and where are we going.
- [2021 · Europe PMC] Artificial intelligence-assisted colonoscopy: A prospective, multicenter, randomized controlled trial of polyp detection.
- [2019 · Europe PMC] Real-time automatic detection system increases colonoscopic polyp and adenoma detection rates: a prospective randomised controlled study.
- [ensaio · ClinicalTrials.gov] Artificial Intelligence Identifying Polyps in Real-world Colonoscopy
- [ensaio · ClinicalTrials.gov] Computer Aided Detection of Polyps in Colonoscopy
- [ensaio · ClinicalTrials.gov] Explore the Relationship Between the Percentage of Colonoscopy Withdrawal Overspeed and the ADR

**Leitura automática de eletrocardiograma em unidades básicas de saúde** — conceitos exigidos: electrocardiogram; extraStrong não exigidos: —

- [2026 · Europe PMC] Time series electrocardiography (ECG) data for early prediction of cardiac arrest.
- [2026 · Europe PMC] The electrocardiogram and artificial intelligence: turning signals into insights in pediatric and congenital heart disease.
- [2026 · Europe PMC] Artificial intelligence-enhanced electrocardiography for predicting mortality and major adverse cardiovascular events: A systematic review and narrative synthesis.
- [2026 · Europe PMC] Compact neural network algorithm for electrocardiogram classification.
- [2026 · Europe PMC] AI-Enhanced ECG Intelligence: Optimized Deep Learning Pipelines for Early and Reliable Detection of Cardiac Disorders
- [2026 · Europe PMC] Artificial Intelligence Enabled Noninvasive Mapping of Cardiac Arrhythmia Origins Using the 12-Lead Electrocardiogram.
- [2026 · Europe PMC] Artificial Intelligence for Electrocardiogram Analysis: A Comprehensive Review.
- [2026 · Europe PMC] Physiologically Anchored Deep Learning Using Paired Sinus Rhythm and Premature Ventricular Contraction Electrocardiograms for Ventricular Ectopic Origin Localization.
- [2026 · Europe PMC] Domain Knowledge Is Power: Leveraging Physiological Priors for Self-Supervised Representation Learning in Electrocardiography.
- [2026 · Europe PMC] Clinical Usefulness of Artificial Intelligence–Enabled Electrocardiography for Pulmonary Hypertension Detection: A Meta-analysis Based on Pre- and Post-Test Probability
- [2026 · Europe PMC] Memristor-based echo state network for ECG classification: optimizing accuracy and efficiency with different architectures.
- [2025 · Europe PMC] Systematic Review of Artificial Intelligence and Electrocardiography for Cardiovascular Disease Diagnosis.
- [2026 · Europe PMC] Artificial intelligence in electrocardiogram interpretation for cardiovascular diagnosis and risk prediction: a systematic review of evidence through May 2026.
- [2026 · Europe PMC] Diagnostic Accuracy of Artificial Intelligence for Detecting ST-Elevation Myocardial Infarction on 12-Lead Electrocardiograms: A Systematic Review and Meta-Analysis.
- [2026 · Europe PMC] Does Electrocardiogram-Based Artificial Intelligence Detect Aortic Stenosis Solely Through Conventional Left Ventricular Hypertrophy Voltage Criteria?: An Analysis of the Clinical Deep Data Accumulation System (CLIDAS) Database.
- [2026 · Europe PMC] Artificial intelligence and the evolution of the electrocardiogram: from cardiovascular diagnostic tool to digital biomarker.
- [2026 · Europe PMC] Integration of Machine Learning Techniques in ECG-Based Multiclass Arrhythmia Classification with Explainability Analysis.
- [ensaio · ClinicalTrials.gov] Post-market Study to Evaluate Willem AI Platform Arrhythmia Detection From Implantable Cardiac Monitor ECGs in a Multicenter, Real-world Setting
- [ensaio · ClinicalTrials.gov] Deployment and Evaluation of Artificial Intelligence Software for Electrocardiogram Analysis and Management in Primary Care
- [ensaio · ClinicalTrials.gov] Deep Learning ECG Evaluation and Clinical Assessment for Competitive Sport Eligibility
- [ensaio · ClinicalTrials.gov] AI-ECG for One-Year Mortality Risk Prediction
- [ensaio · ClinicalTrials.gov] Registry Study for the Evaluation of High-risk Cardiac Patients by WILLEM AI-based ECG Platform
- [ensaio · ClinicalTrials.gov] Deep Learning Detection of Pulmonary Hypertension and Low Ejection Fraction Via Digital Stethoscope and 3-Lead ECG

**Predição de sepse neonatal na UTI neonatal** — conceitos exigidos: neonatal, sepsis; extraStrong não exigidos: —

- [2026 · Europe PMC] Artificial Intelligence for Early Prediction and Diagnosis of Neonatal Sepsis: Current Evidence, Challenges, and Future Directions
- [2026 · Europe PMC] AI for Good: Utilizing Machine Learning Tools to Navigate Late Onset Neonatal Sepsis.
- [2026 · Europe PMC] On the usage of artificial intelligence for identifying main attributes and predicting neonatal sepsis.
- [2026 · Europe PMC] [Current status and optimization strategies for diagnosis and treatment of neonatal culture-negative sepsis].
- [2026 · Europe PMC] On the usage of artificial intelligence for identifyingmain attributes and predicting neonatal sepsis
- [2026 · Europe PMC] Artificial intelligence in neonatal sepsis: Scope, challenges, and potential solutions!
- [2026 · Europe PMC] Artificial Intelligence for Neonatal Sepsis Prediction: A Review of Advances, Clinical Integration, and Future Prospects.
- [2025 · Europe PMC] Advances in Artificial Intelligence and Machine Learning for Precision Medicine in Necrotizing Enterocolitis and Neonatal Sepsis: A State-of-the-Art Review.
- [2026 · Europe PMC] Neonatal Sepsis: Pathogens, Clinical Challenges, and Emerging Solutions.
- [2026 · Europe PMC] Temporal Changes in Inflammatory Markers and Laboratory Parameters in Relation to Risk of Neonatal Sepsis.
- [2026 · Europe PMC] Aligning neonatal sepsis triage diagnostics with WHO target product profiles in low- and middle-income countries.
- [2024 · Europe PMC] Exploration of programmed cell death-associated characteristics and immune infiltration in neonatal sepsis: new insights from bioinformatics analysis and machine learning.
- [2025 · Europe PMC] Neonatal and pediatric sepsis: Microbiological insights, diagnostic innovations, and antimicrobial challenges.
- [ensaio · ClinicalTrials.gov] Neonatal AI-Based Early Warning System for Late-Onset Sepsis and Necrotizing Enterocolitis in the NICU: Assessment of Response and Effectiveness

**Gota em pacientes com alta taxa de ácido úrico** — conceitos exigidos: uric acid, gout; extraStrong não exigidos: discharge

- [2026 · Europe PMC] Gut microbiota, microbial metabolites, and microbiome-directed nutritional interventions in hyperuricemia and gout: mechanisms and translational opportunities.
- [2021 · PubMed] Serum Metabolomics Identifies Dysregulated Pathways and Potential Metabolic Biomarkers for Hyperuricemia and Gout.
- [2025 · PubMed] Assessment of drug induced hyperuricemia and gout risk using the FDA adverse event reporting system.
- [1986 · Crossref] Diflunisal Increases Uric Acid Excretion in Some Patients with Gout
- [s/ano · Crossref] Uric acid, blood pressure, and gout management
- [s/ano · Crossref] Gout, uric acid, and cardiovascular disease : know your enemy
- [2016 · Crossref] Uric Acid Nephropathy/Gout
- [1899 · Crossref] Uric Acid and Gout: Some Points in the Physiology of Uric Acid
- [2005 · Crossref] Benzbromarone lowers uric acid levels and reduces acute attacks in patients with gout,
- [2010 · Crossref] Is Metabolic Syndrome Related to Uric Acid Metabolism in Gout Patients?
- [2023 · Crossref] Effectiveness of Short-term Uric Acid-lowering Medications in Controlling Serum Uric Acid and Gout Attacks after Bariatric Surgery in Patients with Hyperuricemia: A Retrospective Analysis
- [2022 · Crossref] The Effectiveness of Health Education about Gout Arthritis Diet Compliance and Uric Acid Levels in Gout Arthritis Patients
- [2018 · Crossref] Alternatives to specific uric acid lowering treatment in gout in patients with cardiovascular disease
- [2024 · Crossref] AB0109 COMORBIDITIES AND UNCONTROLLED SERUM URIC ACID PREDICTS ALL-CAUSE HOSPITALISATION IN PATIENTS WITH GOUT: RESULTS FROM MONOCENTRIC AUDIT IN GOUT PATIENTS
- [2024 · Crossref] The Effect of Health Education Using Uric Acid Diary Book (URICAB) on Dietary Compliance and Uric Acid Levels in Gout Arthritis Patients
- [2021 · Crossref] POS1144 SERUM URIC ACID TO CREATININE RATIO IS ASSOCIATED WITH URINARY URIC ACID EXCRETION IN PATIENTS WITH GOUT
- [1963 · Crossref] Renal Function in Gout: II. Effect of Uric Acid Loading on Renal Excretion of Uric Acid
- [1979 · Crossref] Uric acid excretion in patients with gout
- [1917 · Crossref] URIC ACID AND GOUT
- [2018 · Crossref] O33 Cana clinical pharmacist-led gout clinic help patients achieve target serum uric acid levels?
- [2011 · Crossref] Uric acid and gout

**Saúde mental de profissionais de saúde com burnout** — conceitos exigidos: burnout, mental health; extraStrong não exigidos: —

- [2026 · Europe PMC] Suicide probability among physicians: an explainable machine learning analysis of depression, burnout, anxiety, and coping styles.
- [2024 · PubMed] Psychological problems and burnout among healthcare workers: Impact of non-pharmacological lifestyle interventions.
- [2023 · PubMed] Vickybot, a Chatbot for Anxiety-Depressive Symptoms and Work-Related Burnout in Primary Care and Health Care Professionals: Development, Feasibility, and Potential Effectiveness Studies.
- [s/ano · Crossref] Mindfulness, stress and burnout among mental health professionals in Singapore
- [2025 · Crossref] Burnout in Mental Health Professionals: A Personal Construct Approach
- [2010 · Crossref] Burnout Syndrome of Korean Mental Health Professionals
- [2010 · Crossref] Burnout Syndrome of American Mental Health Professionals
- [2013 · Crossref] Burnout among correctional mental health professionals
- [2010 · Crossref] Burnout Syndrome of Japanese Mental Health Professionals
- [2010 · Crossref] Burnout Syndrome in Mental Health Professionals: Cross-Cultural Perspectives

**Chatbot para orientar gestantes no pré-natal** — conceitos exigidos: prenatal, chatbot; extraStrong não exigidos: pregnant, women

- [2026 · Europe PMC] Effects of Artificial Intelligence Chatbot Interventions on Women during Pregnancy and Postpartum: A Systematic Review and Meta-analysis.
- [2026 · Europe PMC] Information Needs for Artificial Intelligence Chatbot on Prenatal Care Among Women of Advanced Maternal Age: A Thematic Analysis.
- [2026 · Europe PMC] Designing Rosie the Chatbot with and for Pregnant and New Mothers of Color: a Community-Engaged Study Leveraging Artificial Intelligence and Prevention Science to Improve Maternal and Child Health Outcomes.
- [2026 · Europe PMC] Use of Chatbots and Virtual Assistant Tools as Support in the Pregnancy-Puerperal Cycle: Narrative Review Literature
- [2026 · Europe PMC] A Bilingual AI-Based Chatbot for Nutrition Education in a Food Is Medicine Intervention for High-Risk Pregnant Women: Design and Development Study.
- [2026 · Europe PMC] Consultation Categories, Satisfaction, and Post-use Health Problems of Medical Chatbot Service Providing Medicine Use Recommendations for Women during Pregnancy and Lactation in Japan.
- [ensaio · ClinicalTrials.gov] Comparing AI and Standard Pregnancy Chatbots

**Previsão de surtos de dengue com dados climáticos** — conceitos exigidos: outbreak, climate, dengue; extraStrong não exigidos: —

- [2026 · Europe PMC] Artificial intelligence models for dengue outbreak prediction in Ho Chi Minh City, Vietnam under climate change.
- [2025 · Europe PMC] Commentary on "Explainable artificial intelligence for predicting dengue outbreaks in Bangladesh using eco-climatic triggers".
- [2025 · Europe PMC] Explainable artificial intelligence for predicting dengue outbreaks in Bangladesh using eco-climatic triggers.
- [2023 · Europe PMC] Applications of artificial intelligence in predicting dengue outbreaks in the face of climate change: a case study along coastal India
- [2020 · Europe PMC] Dengue Outbreak Prediction Based on Artificial Neural Networking Model Using Climatic Parameters

**Detecção de quedas em idosos com sensores domiciliares** — conceitos exigidos: falls; extraStrong não exigidos: elderly, sensors

- [2026 · Europe PMC] Artificial intelligence for detecting fall events, assessing fall risks, and preventing fall occurrences in the elderly: A narrative review.
- [2025 · Europe PMC] Artificial Intelligence-based fine-tuning model for fall activity recognition in disabled persons within an IoT environment.
- [2026 · Europe PMC] Machine Learning Prediction of Slip- and Trip-Induced Falls in Older Adults Using Dynamometer-Derived Torque Features.
- [2026 · Europe PMC] Development of an Artificial Intelligence-Based System for Predicting Fall Risk in Neurological Patients.
- [2026 · Europe PMC] The Rise of Natural Language Processing and the Fall of the Illness Narrative in Clinical Documentation.
- [2026 · Europe PMC] Fall detection among elderly persons using FallCNN and transfer learning models.
- [2024 · Europe PMC] Artificial intelligence based on falling in older people: A bibliometric analysis.
- [2026 · Europe PMC] Artificial intelligence for fall detection in older adults: A comprehensive survey of machine learning, deep learning approaches, and future directions.
- [2026 · Europe PMC] A Lightweight Temporal Convolutional Network for Contactless SPPB-Aligned Functional Fall-Risk Stratification in Older Adults Using Monocular RGB Video.
- [2026 · Europe PMC] Digital Predictive Technologies for Fall Risk Assessment, Prediction, and Prevention in Long-Term Care: A Scoping Review.
- [2025 · Europe PMC] A Novel Cooperative AI-Based Fall Risk Prediction Model for Older Adults.
- [2026 · Europe PMC] Evaluation of Artificial Intelligence-Assisted Video Monitoring for Inpatient Fall Prevention: A Retrospective Matched Cohort Study.
- [2026 · Europe PMC] A systematic review of environmental factors in AI-based fall risk prediction models for community-dwelling older adults.
- [ensaio · ClinicalTrials.gov] Identify the Most Effective Rehabilitation Method Between a Treatment with a Sensorized Treadmill (Walker View) and a Treatment with Conventional Group Therapy in Balance Disorders and the Use of Artificial Intelligence to Identify Predictive Indices to Prevent Falls and Diagnose Promptly the Risk
- [ensaio · ClinicalTrials.gov] Early Fall Risk Detection and Fall Prevention Among Inpatients With Delirium
- [ensaio · ClinicalTrials.gov] Development and Applications of Daily-use Fall Risk Assessment Device to Prevent Elderly People From Falling
- [ensaio · ClinicalTrials.gov] Fall Risk Assessment and Speech Intelligibility Enhancement Using In-ear Device

**Detecção de fraude em contas hospitalares** — conceitos exigidos: fraud; extraStrong não exigidos: —

- [2026 · Europe PMC] Predictive Detection of Healthcare Billing Fraud Through Explainable AI and Secure Data Governance
- [2026 · Europe PMC] Artificial intelligence in health insurance fraud detection: a global and regional systematic review.
- [2024 · Europe PMC] A Deep Learning Approach for Healthcare Insurance Fraud Detection
- [2026 · Europe PMC] A Generative AI-Enhanced Sociotechnical Framework (FRAIG) for Healthcare Fraud Detection: A Systematic Review and Evidence-Based Design
- [2026 · Europe PMC] Economic impact of health insurance fraud, waste, and abuse: a literature review of direct and indirect costs and system sustainability.

**Previsão de faltas a consultas agendadas no ambulatório** — conceitos exigidos: no-show; extraStrong não exigidos: —

- [2024 · Europe PMC] An artificial intelligence-based model to reduce the no-show rate in outpatient clinics of an academic hospital
- [2022 · Europe PMC] No-Show in Medical Appointments with Machine Learning Techniques – A Systematic Literature Review
- [2019 · Europe PMC] Prediction of hospital no-show appointments through artificial intelligence algorithms.
- [2018 · Europe PMC] Data Analytics and Modeling for Appointment No-show in Community Health Centers.

**Transcrição automática de consultas médicas** — conceitos exigidos: transcription; extraStrong não exigidos: —

- [2026 · Europe PMC] Patient Attitudes Towards Ambient Artificial Intelligence in Clinical Consultations.
- [2026 · Europe PMC] Benchmarking Speech Recognition Models for Medical Consultations in Latin American Spanish: A Comparative Evaluation with Fine-Tuning
- [2026 · Europe PMC] Artificial Intelligence-Enhanced Dictation Improves Efficiency in a Regional General Surgery Clinic: A Quasi-Experimental Pilot Study.
- [2026 · Europe PMC] Association of ambient artificial intelligence scribe availability with patient instruction documentation and readability in ambulatory care.
- [2026 · Europe PMC] Speak before the reveal: a practical method to protect clinical reasoning from artificial intelligence scribe deskilling, never-skilling, and mis-skilling.
- [2026 · Europe PMC] The MediVoice implementation journey: ambient artificial intelligence for clinical documentation.
- [2026 · Europe PMC] Impact of an Ambient AI Scribe Among Clinicians and Patients: Real-World Prospective Observational Time-Motion Study.
- [2026 · Europe PMC] Evaluating the Impact of Artificial Intelligence Scribes on Clinical Workflow and Documentation Quality: A Randomized Controlled Trial.
- [2026 · Europe PMC] Ambient artificial intelligence scribes in urology: a pilot evaluation of user experience and clinical efficiency gains.
- [2025 · Europe PMC] Clinical Implementation of Artificial Intelligence Scribes in Health Care: A Systematic Review.
- [2026 · Europe PMC] Accelerating ambient AI scribe enterprise-scale deployment: Cleveland Clinic's novel approach to health system-industry partnership.
- [2026 · Europe PMC] Ambient AI for clinical documentation in dentistry: opportunities, challenges, and future directions.
- [ensaio · ClinicalTrials.gov] AI Ambient Scribe in Psychiatry
- [ensaio · ClinicalTrials.gov] Effectiveness of an AI Scribe Compared to Routine Templates for Clinical Documentation in Orthopedic Consultations

**Otimização de escalas de enfermagem** — conceitos exigidos: nurse staffing; extraStrong não exigidos: —

- [2026 · Europe PMC] Artificial intelligence-based nurse scheduling in healthcare: A scoping review of functional features and empirical outcomes.
- [2026 · Europe PMC] Quantitative Insights From Nursing Workload Measurement: An Artificial Intelligence-Driven Approach.
- [2026 · Europe PMC] Artificial intelligence-enabled workflows in nursing and their impact on workload, emotional well-being, and workforce sustainability: A systematic review.
- [2026 · Europe PMC] Harnessing Clinical Data Streams for Nursing Workload Prediction Using Artificial Intelligence.
- [2026 · Europe PMC] Artificial Intelligence Literacy and Subjective Workload Among Clinical Nurses: A Cross-Sectional Study
- [2026 · Europe PMC] Artificial Intelligence Literacy and Subjective Workload Among Clinical Nurses: A Cross-Sectional Study.

**Previsão de ocupação de leitos hospitalares** — conceitos exigidos: beds/occupancy; extraStrong não exigidos: —

- [2026 · Europe PMC] Real-time prediction of emergency department admissions using an AI model and its integration into hospital bed-planning.
- [2019 · PubMed] Recursive neural networks in hospital bed occupancy forecasting.
- [s/ano · Crossref] 2.12. Occupancy rate of acute care hospital beds, 1995 and 2007
- [s/ano · Crossref] 4.3 Hospital beds (supply and occupancy rates)
- [s/ano · Crossref] 56.2 Occupancy rate of acute care hospital beds, percentage (2000 and 2008)
- [s/ano · Crossref] 4.5. Hospital beds
- [s/ano · Crossref] 4.5. Hospital beds
- [2016 · Crossref] On the estimation of hospital beds occupancy after hip surgery

### Casos críticos novos do Duet

| Tema | Consulta EN gerada | Mantidos (ensaios) / bruto | Veredito | Avisos (termo central perdido) | Fontes que falharam | Leitura |
|---|---|---|---|---|---|---|
| Detecção de retinopatia da prematuridade | `detection retinopathy prematurity` | 14 (2) / 25 art., 4 ens. | Incubação 46 (ev 39, mat 53) | — | — | **FORA DO TEMA** — 0/14 prematuridade no título: retinopatia diabética (prematurity é extraStrong ignorado) |
| Previsão de hipoglicemia em pacientes com diabetes tipo 1 | `prediction hypoglycemia patients diabetes` | 14 (5) / 25 art., 10 ens. | Incubação 47 (ev 28, mat 66) | tipo | — | **FORA DO TEMA** — 0/14 hypoglycemia no título: diabetes em geral/pé/retinopatia; aviso 'tipo' |
| Previsão de glosas de operadoras de saúde | `prediction claim denials health` | 4 (0) / 25 art., 0 ens. | Incubação 21 (ev 18, mat 24) | operadoras | — | **FORA DO TEMA** — 4 mantidos: fraude em contas, professores universitários, datasets de câncer de pulmão, biomarcadores; aviso operadoras |

Títulos mantidos:


**Detecção de retinopatia da prematuridade** — conceitos exigidos: retinopathy; extraStrong não exigidos: prematurity

- [2027 · Europe PMC] Artificial intelligence in diabetic retinopathy: From deep learning to foundation models, clinical translation, and real-world deployment.
- [2026 · Europe PMC] Deep Learning-Enabled Diabetic Retinopathy Screening: A Techno-Clinical Revolution or Just More Artificial Intelligence Hype?
- [2026 · Europe PMC] Artificial intelligence driven prognostic models for predicting diabetic retinopathy risk in type 2 diabetes mellitus: A systematic review.
- [2025 · Europe PMC] Diagnosis of Diabetic Retinopathy Using Artificial Intelligence
- [2026 · Europe PMC] Artificial intelligence-driven diabetic retinopathy research: mapping the evolution, coupling, and global collaboration landscape (1996-2026).
- [2026 · Europe PMC] Artificial intelligence applications in OCT and OCTA for diabetic retinopathy: A systematic review.
- [2026 · Europe PMC] AI Frameworks for the Early Detection and Management of Diabetic Retinopathy: A Real-World Application.
- [2026 · Europe PMC] Artificial intelligence for early detection of diabetic retinopathy: A vision transformer-based approach.
- [2026 · Europe PMC] AI-Driven Retinal Screening: A Stacked Machine Learning Framework for Automated Diabetic Retinopathy Detection in Routine Medical Checkups Using a Public Fundus Database
- [2025 · Europe PMC] Artificial Intelligence for Diabetic Retinopathy Screening: Performance of Deep Learning Models
- [2025 · Europe PMC] Artificial intelligence-based apps for screening and diagnosing diabetic retinopathy and common ocular disorders.
- [2026 · Europe PMC] Development and application of an artificial intelligence-based quantitative system for white without pressure in myopic retinopathy.
- [2026 · Europe PMC] Artificial Intelligence Applications in Sickle Cell Retinopathy Imaging: Current Progress, Challenges, and Future Directions.
- [s/ano · Europe PMC] Diabetic Retinopathy Screening in Primary Care: A Narrative Review of Current Evidence, Teleophthalmology, and Artificial Intelligence
- [ensaio · ClinicalTrials.gov] Clinical and Genetic Analysis of ROP
- [ensaio · ClinicalTrials.gov] Analyzing Retinal Microanatomy in Retinopathy of Prematurity to Improve Care

**Previsão de hipoglicemia em pacientes com diabetes tipo 1** — conceitos exigidos: diabetes; extraStrong não exigidos: hypoglycemia

- [2026 · Europe PMC] Artificial Intelligence in Diabetes Mellitus Management: A Narrative Review of Advances, Architectures, and Translational Challenges.
- [2026 · Europe PMC] Research Progress on Artificial Intelligence in the Management of Diabetic Foot Ulcers.
- [2026 · Europe PMC] Artificial intelligence in mobile health applications: A comprehensive review of its role in diabetes care.
- [2026 · Europe PMC] Explainable Machine Learning-Based Diabetes Prediction Using Clinical Features: A Comparative Evaluation of Ensemble and Boosting Algorithms A Comparative Study with Explainable Artificial Intelligence Analysis
- [2026 · Europe PMC] Artificial intelligence driven prognostic models for predicting diabetic retinopathy risk in type 2 diabetes mellitus: A systematic review.
- [2026 · Europe PMC] Artificial intelligence in diabetes mellitus: a tertiary review of the current landscape and future research directions.
- [2027 · Europe PMC] Artificial intelligence in diabetic retinopathy: From deep learning to foundation models, clinical translation, and real-world deployment.
- [2026 · Europe PMC] Scoping Review on Deep Learning Model for Classification and Prediction of Diabetes
- [2026 · Europe PMC] AI Frameworks for the Early Detection and Management of Diabetic Retinopathy: A Real-World Application.
- [2026 · Europe PMC] Limitation of existing GFR estimating equations and application of artificial intelligence in improving GFR estimation and chronic kidney disease progression in people with diabetes.
- [2026 · Europe PMC] Risk prediction models for macrovascular complications in type 2 diabetes mellitus: from traditional risk scores to multimodal intelligent prediction.
- [2026 · Europe PMC] A graph attention network-driven multi-omics framework for predicting infection severity and therapeutic outcomes in diabetes.
- [2026 · Europe PMC] Harnessing Artificial Intelligence-driven Approaches in the Diagnosis and Management of Diabetes and Diabetes-Associated Complications.
- [2026 · Europe PMC] Deep Learning-Enabled Diabetic Retinopathy Screening: A Techno-Clinical Revolution or Just More Artificial Intelligence Hype?
- [ensaio · ClinicalTrials.gov] Avoidance of Insulin-induced Lipohypertophy in People With Diabetes Using Ultrasound Scanning Within Diabetes Clinics
- [ensaio · ClinicalTrials.gov] The Pediatric Artificial Pancreas Automated Initialization Trial
- [ensaio · ClinicalTrials.gov] DiaBuddy: AI-Enabled Digital Self-Management for Youth With Type 1 Diabetes
- [ensaio · ClinicalTrials.gov] The RADAR Study - Wearable-Based Dysglycemia Detection and Warning in Diabetes
- [ensaio · ClinicalTrials.gov] AI-Assisted Antidiabetic Drug Consultation System for Glycemic Control in Type 2 Diabetes Patients Managed by Non-Specialist Physicians

**Previsão de glosas de operadoras de saúde** — conceitos exigidos: billing/accounts; extraStrong não exigidos: denials

- [2026 · Europe PMC] Predictive Detection of Healthcare Billing Fraud Through Explainable AI and Secure Data Governance
- [2026 · Europe PMC] Between Human and Machine: University Teachers' Accounts of Judgment, Metacognitive Defense, and Cognitive Offloading in Generative AI Use.
- [2026 · Europe PMC] Public Lung Cancer CT Datasets for Artificial Intelligence: Mapping Dataset Reuse and Fit-for-Claim Structural Appraisal.
- [2026 · Europe PMC] Beyond XAI: a claim-specific translation matrix for cancer biomarkers and therapeutic targets.

### Conjunto de reserva (12)

| Tema | Consulta EN gerada | Mantidos (ensaios) / bruto | Veredito | Avisos (termo central perdido) | Fontes que falharam | Leitura |
|---|---|---|---|---|---|---|
| Detecção de câncer de próstata clinicamente significativo na ressonância magnética | `detection prostate cancer magnetic resonance imaging` | 5 (4) / 25 art., 10 ens. | Incubação 41 (ev 40, mat 42) | significativo | — | **parcial (recorte perdido)** — 'significativo' sem tradução (aviso), 0/5 clinically significant no título: próstata/RM em geral |
| Diagnóstico de pneumonia em crianças na radiografia de tórax | `diagnosis pneumonia children chest radiograph` | 7 (0) / 25 art., 0 ens. | Incubação 24 (ev 18, mat 30) | — | — | **parcial** — 4/7 pediátrico no título; resto pneumonia/raio-X geral (children extraStrong ignorado) |
| Predição de mortalidade em pacientes com insuficiência cardíaca aguda | `prediction mortality patients heart failure acute` | 13 (0) / 25 art., 10 ens. | Incubação 31 (ev 18, mat 44) | — | — | **parcial** — sem conceito curado (fallback 2 termos fortes); 8/13 acute no título |
| Previsão de cancelamento de cirurgias eletivas | `prediction cancellation surgeries` | 5 (0) / 25 art., 2 ens. | Incubação 22 (ev 18, mat 26) | eletivas | — | **FORA DO TEMA** — 'eletivas' perdido (aviso); mantidos: cancelamento de consultas, hotel e voo, oclusão coronária, cancelamento de ruído — conceito é só cancellation, surgeries extraStrong ignorado |
| Extração de diagnósticos de evoluções clínicas em texto livre | `diagnoses clinical text` | 24 (0) / 75 art., 10 ens. | Incubação 37 (ev 18, mat 55) | Extração, evoluções, livre | OpenAlex (HTTP 429); Semantic Scholar (HTTP 429) | **FORA DO TEMA** — Extração/evoluções/livre perdidos (aviso); consulta vira 'diagnoses clinical text', 24 mantidos genéricos de diagnósticos, 14 Crossref incl. 1992, sem extração de texto |
| Detecção de fibrilação atrial em eletrocardiograma | `detection atrial fibrillation electrocardiogram` | 17 (3) / 25 art., 10 ens. | Potencial moderado 64 (ev 64, mat 64) | — | — | **FORA DO TEMA (recorte)** — 0/17 atrial fibrillation no título: ECG com IA em geral (mesma lista do ECG em UBS); Potencial moderado 64 p/ tema errado; atrial/fibrillation extraStrong ignorados |
| Segmentação de tumores cerebrais na ressonância magnética | `segmentation tumors cerebral magnetic resonance imaging` | 8 (2) / 25 art., 10 ens. | Incubação 30 (ev 18, mat 41) | — | — | **parcial** — 8/8 cérebro/RM, mas segmentação de tumor só em parte; entra demência/Alzheimer |
| Detecção de hanseníase em imagens de lesões de pele | `detection leprosy imaging skin lesions` | 23 (0) / 25 art., 1 ens. | Potencial moderado 49 (ev 34, mat 63) | — | — | **FORA DO TEMA** — 0/23 leprosy no título: melanoma/câncer de pele (leprosy extraStrong ignorado); Potencial moderado 49 p/ tema errado — selo de escassa não apareceria |
| Classificação de úlceras de pé diabético em fotos | `classification ulcers diabetic foot photos` | 12 (0) / 25 art., 2 ens. | Incubação 36 (ev 30, mat 41) | — | — | **limpo/parcial** — 9/12 pé diabético no título; 2 úlcera venosa, 1 material educativo |
| Classificação de dor lombar crônica por voz | `classification pain chronic voice` | 4 (1) / 13 art., 7 ens. | Incubação 22 (ev 18, mat 25) | — | — | **FORA DO TEMA (esperado zero/escassa)** — 'lombar' some sem aviso (consulta pain chronic voice); 4 mantidos de dor crônica/voz genérica + 1 ensaio — ficha gerada onde o honesto seria evidência escassa/insuficiente do recorte |
| Rastreamento de câncer colorretal em adultos jovens | `screening colorectal cancer adults young` | 14 (0) / 25 art., 2 ens. | Incubação 32 (ev 18, mat 46) | — | — | **parcial (recorte perdido)** — 0/14 young/early-onset no título: colorretal em geral (adults/young extraStrong ignorados) |
| Predição de acidente vascular cerebral em pacientes com fibrilação atrial | `prediction stroke patients atrial fibrillation` | 14 (3) / 25 art., 10 ens. | Incubação 38 (ev 18, mat 58) | — | — | **parcial/fora do recorte** — 1/14 atrial fibrillation no título: AVC em geral (atrial/fibrillation extraStrong ignorados) |

Títulos mantidos:


**Detecção de câncer de próstata clinicamente significativo na ressonância magnética** — conceitos exigidos: prostate cancer, magnetic resonance; extraStrong não exigidos: —

- [2026 · Europe PMC] Artificial Intelligence for Predicting Lymph Node Metastasis in Prostate Cancer: An evidence-based analysis of Machine Learning and Deep Learning Using CT and MRI
- [2026 · Europe PMC] Multimodal artificial intelligence in prostate cancer: integrating multiparametric MRI with clinicopathological, molecular, and functional imaging data.
- [2026 · Europe PMC] Analysing DCE-MRI scans using hybrid techniques for early detection of prostate cancer based on fusion features of handcrafted and deep learning features.
- [2026 · Europe PMC] Magnetic Resonance Imaging-Based Artificial Intelligence in Predicting Prostate Cancer Biochemical Recurrence: Systematic Review and Meta-Analysis.
- [2025 · Europe PMC] AI-based detection of MRI-invisible prostate cancer with nnU-Net.
- [ensaio · ClinicalTrials.gov] AI Algorithm-Informed Biopsy for Prostate Cancer Detection With Indeterminate and Low-Risk Prostate MRI Lesions
- [ensaio · ClinicalTrials.gov] Integrating Quantitative MRI and Artificial Intelligence to Improve Prostate Cancer Classification
- [ensaio · ClinicalTrials.gov] Automatic Detection in MRI of Prostate Cancer: DAICAP
- [ensaio · ClinicalTrials.gov] European Multicenter Validation of PCaVision: A Head-to-Head Diagnostic Accuracy Study Comparing Multiparametric Transrectal Ultrasound to MRI for Clinically Significant Prostate Cancer Detection

**Diagnóstico de pneumonia em crianças na radiografia de tórax** — conceitos exigidos: radiograph, pneumonia; extraStrong não exigidos: children, chest

- [2026 · Europe PMC] Explainable Deep Learning for COVID-19 and Pneumonia Classification in Chest X-ray Images Using Layer-Wise Relevance Propagation.
- [2026 · Europe PMC] Interpretable machine learning via symbolic classification of radiomic texture and morphological features for pediatric pneumonia detection from chest X-rays.
- [2025 · Europe PMC] Capsule Neural Networks with Bayesian Optimization for Pediatric Pneumonia Detection from Chest X-Ray Images.
- [2026 · Europe PMC] Prediction of severe pediatric community-acquired pneumonia using multimodal fusion of chest radiographs and clinical data.
- [2026 · Europe PMC] Explainable AI for chest radiographs: sex-stratified fairness auditing in CNN-based pneumonia detection.
- [2026 · Europe PMC] Early Changes in AI-Derived Chest Radiograph Scores and Clinical Course in Pediatric Mycoplasma pneumoniae Pneumonia.
- [2025 · Europe PMC] Ensemble of Deep Learning Architectures with Machine Learning for Pneumonia Classification Using Chest X-rays.

**Predição de mortalidade em pacientes com insuficiência cardíaca aguda** — conceitos exigidos: (nenhum curado — fallback 2 termos fortes); extraStrong não exigidos: mortality, heart, failure, acute

- [2026 · Europe PMC] Multicenter machine learning model for assessing the impact of malignancy on in-hospital mortality in heart failure patients: a clinical decision support system with interpretable artificial intelligence.
- [2026 · Europe PMC] The role of biomarkers across the care continuum in acute heart failure.
- [2026 · Europe PMC] Clinical outcome implications of novel auscultation device of artificial intelligence (NAVI-HF) in predischarge acute heart failure patients.
- [2026 · Europe PMC] MicroRNAs in Heart Failure Pathogenesis and Progression: Mechanistic Control, Biomarker Potential, and Translational Perspectives.
- [2026 · Europe PMC] Artificial Intelligence-Enabled Detection and Management of Physiological Instability in Heart Failure: Results of the Randomized LINK-HF2 Trial.
- [2025 · Europe PMC] Interpretable artificial intelligence model for predicting heart failure severity after acute myocardial infarction.
- [2026 · Europe PMC] Digital biomarkers in cardiovascular medicine: a scientific statement of the ESC Working Group on e-Cardiology, the ESC Working Group on Cardiovascular Pharmacotherapy, the European Heart Rhythm Association (EHRA) of the ESC, the Association for Acute Cardiovascular Care (ACVC) of the ESC, the Heart Failure Association (HFA) of the ESC, the European Association of Preventive Cardiology (EAPC) of the ESC, the European Association of Cardiovascular Imaging (EACVI) of the ESC, in collaboration with the Digital Cardiology and Artificial Intelligence Committee of the ESC, and the ESC Regulatory Affairs Committee.
- [2025 · Europe PMC] Multicenter Machine Learning Model for Assessing the Impact of Malignancy on In-Hospital Mortality in Heart Failure Patients: A Clinical Decision Support System with Interpretable Artificial Intelligence
- [2025 · Europe PMC] Prognostic Models in Heart Failure: Hope or Hype?
- [2025 · Europe PMC] Prognostic Markers of Adverse Outcomes in Acute Heart Failure: Use of Machine Learning and Network Analysis with Real Clinical Data.
- [2024 · Europe PMC] Artificial Intelligence-Based Electrocardiographic Biomarker for Outcome Prediction in Patients With Acute Heart Failure: Prospective Cohort Study.
- [2025 · Europe PMC] Prediction of 90 day mortality in elderly patients with acute HF from e-health records using artificial intelligence.
- [2026 · Europe PMC] Echocardiography-Based, Artificial Intelligence-Enabled Electrocardiography (AI-ECG) for Diastolic Hemodynamics Phenotyping in Acute Heart Failure (AHF)

**Previsão de cancelamento de cirurgias eletivas** — conceitos exigidos: cancellation; extraStrong não exigidos: surgeries

- [2026 · Europe PMC] Nationwide Prediction of Missed and Cancelled Appointments Using Real-World EHR Data
- [2026 · Europe PMC] Can an artificial intelligence electrocardiogram algorithm improve diagnostic accuracy for acute coronary occlusion in the difficult subset of canceled catheterization lab activations?
- [2024 · Europe PMC] Predicting hotel booking cancellations using tree-based neural network.
- [2026 · Europe PMC] Experimental Realization of Outdoor-Unit-Free Reversible Phonon Cancellation and Stateless O(1) ACRL vQPU Architecture for Zero-Emission Climate Cooling
- [2025 · Europe PMC] Scalable flight cancellation prediction with ensemble distributed KNN and feature selection.

**Extração de diagnósticos de evoluções clínicas em texto livre** — conceitos exigidos: (nenhum curado — fallback 2 termos fortes); extraStrong não exigidos: diagnoses

- [2026 · Europe PMC] Artificial Intelligence Guided Navigation of High-Risk Incidental Findings on Imaging Studies Leads to Cancer Diagnoses.
- [2024 · PubMed] Editorial: The diagnoses of glaucoma in the era of artificial intelligence.
- [2021 · PubMed] Periodic Manual Algorithm Updates and Generalizability: A Developer's Response. Comment on "Evaluation of Four Artificial Intelligence-Assisted Self-Diagnosis Apps on Three Diagnoses: Two-Year Follow-Up Study".
- [2021 · PubMed] Author's Reply to: Periodic Manual Algorithm Updates and Generalizability: A Developer's Response. Comment on "Evaluation of Four Artificial Intelligence-Assisted Self-Diagnosis Apps on Three Diagnoses: Two-Year Follow-Up Study".
- [2025 · PubMed] Dermatology diagnostic accuracy is improved by artificial intelligence-generated differential diagnoses.
- [2024 · PubMed] Analysis of ChatGPT generated differential diagnoses in response to physical exam findings for benign and malignant cutaneous neoplasms.
- [2024 · PubMed] Letter: Chat-GPT on brain tumors: An examination of Artificial Intelligence/Machine Learning's ability to provide diagnoses and treatment plans for example neuro-oncology cases.
- [2018 · PubMed] Identifying Medical Diagnoses and Treatable Diseases by Image-Based Deep Learning.
- [2024 · PubMed] Deep learning method to automatically diagnose periodontal bone loss and periodontitis stage in dental panoramic radiograph.
- [2019 · PubMed] Evaluation and accurate diagnoses of pediatric diseases using artificial intelligence.
- [2023 · Crossref] Natural Language Explanatory Arguments for Correct and Incorrect Diagnoses of Clinical Cases
- [1992 · Crossref] Characterizing diagnoses and systems
- [2017 · Crossref] How many diagnoses do we need?
- [2025 · Crossref] Applying Text Classification Techniques for NANDA-Oriented Nursing Diagnoses Based on Assessment Findings
- [2020 · Crossref] Intrinsic approaches to prioritizing diagnoses in multi-context systems
- [2015 · Crossref] Improved cosine similarity measures of simplified neutrosophic sets for medical diagnoses
- [2025 · Crossref] Who Diagnoses the Diagnosis?
- [2019 · Crossref] Predicting Patient’s Diagnoses and Diagnostic Categories from Clinical-Events in EHR Data
- [2026 · Crossref] How different ways of assigning responsibility affect doctors when using artificial intelligence to make diagnoses
- [2021 · Crossref] An artificial intelligence platform accurately diagnoses dystonia
- [2025 · Crossref] Developing an artificial intelligence-based clinical decision support system for nursing diagnoses
- [2025 · Crossref] Response to “Artificial Intelligence-Prompted Explanations of Common Primary Care Diagnoses”
- [2025 · Crossref] Beyond Diagnoses
- [2024 · Crossref] Designing an artificial intelligence system for dental occlusion classification using intraoral photographs: A comparative analysis between artificial intelligence-based and clinical diagnoses

**Detecção de fibrilação atrial em eletrocardiograma** — conceitos exigidos: electrocardiogram; extraStrong não exigidos: atrial, fibrillation

- [2026 · Europe PMC] Time series electrocardiography (ECG) data for early prediction of cardiac arrest.
- [2026 · Europe PMC] The electrocardiogram and artificial intelligence: turning signals into insights in pediatric and congenital heart disease.
- [2026 · Europe PMC] Artificial intelligence-enhanced electrocardiography for predicting mortality and major adverse cardiovascular events: A systematic review and narrative synthesis.
- [2026 · Europe PMC] Compact neural network algorithm for electrocardiogram classification.
- [2026 · Europe PMC] AI-Enhanced ECG Intelligence: Optimized Deep Learning Pipelines for Early and Reliable Detection of Cardiac Disorders
- [2026 · Europe PMC] Artificial Intelligence Enabled Noninvasive Mapping of Cardiac Arrhythmia Origins Using the 12-Lead Electrocardiogram.
- [2026 · Europe PMC] Artificial Intelligence for Electrocardiogram Analysis: A Comprehensive Review.
- [2026 · Europe PMC] Physiologically Anchored Deep Learning Using Paired Sinus Rhythm and Premature Ventricular Contraction Electrocardiograms for Ventricular Ectopic Origin Localization.
- [2026 · Europe PMC] Domain Knowledge Is Power: Leveraging Physiological Priors for Self-Supervised Representation Learning in Electrocardiography.
- [2026 · Europe PMC] Clinical Usefulness of Artificial Intelligence–Enabled Electrocardiography for Pulmonary Hypertension Detection: A Meta-analysis Based on Pre- and Post-Test Probability
- [2026 · Europe PMC] Memristor-based echo state network for ECG classification: optimizing accuracy and efficiency with different architectures.
- [2025 · Europe PMC] Systematic Review of Artificial Intelligence and Electrocardiography for Cardiovascular Disease Diagnosis.
- [2026 · Europe PMC] Artificial intelligence in electrocardiogram interpretation for cardiovascular diagnosis and risk prediction: a systematic review of evidence through May 2026.
- [2026 · Europe PMC] Diagnostic Accuracy of Artificial Intelligence for Detecting ST-Elevation Myocardial Infarction on 12-Lead Electrocardiograms: A Systematic Review and Meta-Analysis.
- [2026 · Europe PMC] Does Electrocardiogram-Based Artificial Intelligence Detect Aortic Stenosis Solely Through Conventional Left Ventricular Hypertrophy Voltage Criteria?: An Analysis of the Clinical Deep Data Accumulation System (CLIDAS) Database.
- [2026 · Europe PMC] Artificial intelligence and the evolution of the electrocardiogram: from cardiovascular diagnostic tool to digital biomarker.
- [2026 · Europe PMC] Integration of Machine Learning Techniques in ECG-Based Multiclass Arrhythmia Classification with Explainability Analysis.
- [ensaio · ClinicalTrials.gov] Atrial Fibrillation Risk Estimation With Single-lead Handheld Electrocardiograms
- [ensaio · ClinicalTrials.gov] NOrthwestern Tempus AI-enaBLed Electrocardiography (NOTABLE) Trial
- [ensaio · ClinicalTrials.gov] Artificial Intelligence-enabled Large-scale Electrocardiogram Feature Extraction and Exploring Association Between the Extracted Features and Mortality, Stroke or Various Health Outcome of Interest

**Segmentação de tumores cerebrais na ressonância magnética** — conceitos exigidos: magnetic resonance; extraStrong não exigidos: tumors, cerebral

- [2026 · Europe PMC] Neural Gas Network-Based Distinction Between Brain Cysts and Tumors from Magnetic Resonance Images Using a Hybrid Deep Learning Algorithm.
- [2025 · Europe PMC] Artificial Intelligence-Based Approaches for Brain Tumor Segmentation in MRI: A Review.
- [2026 · Europe PMC] Developing artificial intelligence-based techniques for brain MRI image segmentation.
- [2026 · Europe PMC] Multi-modal deep learning and explainable AI for predicting multiple dementia-related neuropathologies from brain MRI, clinical, and genetic data.
- [2026 · Europe PMC] A paradigm shift toward explainable and federated intelligence for brain tumor MRI analysis.
- [2026 · Europe PMC] AI-Based Diagnosis of Alzheimer’s Disease Using Brain MRI: Can Artificial Intelligence Improve Early Detection and Diagnostic Accuracy?
- [2026 · Europe PMC] Super-Resolution and Artificial Transformer with Attention for accurate detection of brain tumor in MRI-based medical imaging
- [2026 · Europe PMC] Artificial Intelligence for Brain MRI Diagnosis: A Scoping Review and Evidence-Gap Map Across Neurological Diseases.
- [ensaio · ClinicalTrials.gov] AI-assisted Diagnosis of Malignant Brain Tumors
- [ensaio · ClinicalTrials.gov] Developing a New MRI Technique to Understand Changes in Brain Tumors After Treatment

**Detecção de hanseníase em imagens de lesões de pele** — conceitos exigidos: skin lesion; extraStrong não exigidos: leprosy

- [2026 · Europe PMC] Melanoma Prediction Using a Deep Convolutional Neural Network (CNN) Model
- [2026 · Europe PMC] Artificial intelligence applied to surgical pathology in the management of cutaneous melanoma.
- [2026 · Europe PMC] Deep Learning Classification of Uveal Melanoma and Metastatic Carcinoma on Cytology Specimens: A Single-Center Experience.
- [2026 · Europe PMC] Factors to consider in a primary care setting when using convolutional neural network tools for melanoma diagnostics: a retrospective analysis of images and patient characteristics.
- [2026 · Europe PMC] Explainable AI Enables Precision Risk Stratification for Advanced Melanoma in an Underrepresented Middle Eastern Cohort
- [2026 · Europe PMC] Evaluating the Performance of Artificial Intelligence in Accurately Detecting Skin Cancer: An Umbrella Review of Systematic Reviews and Meta-analyses.
- [2026 · Europe PMC] MultiExCam: A multi approach and explainable artificial intelligence architecture for skin lesion classification.
- [2026 · Europe PMC] Multiclass convolutional neural network vs. 96 dermatologists in skin lesion diagnosis, an international study.
- [2026 · Europe PMC] A comprehensive review of deep learning applications in the segmentation and classification of skin cancer.
- [2026 · Europe PMC] Artificial Intelligence in Skin Cancer Detection for Primary Care: A Review.
- [2026 · Europe PMC] WaveInvNet: A Wavelet-Separated Dynamic Involution Network for Multimodal Skin Lesion Classification
- [2026 · Europe PMC] Multimodal artificial intelligence for enhanced skin cancer diagnosis and prognosis.
- [2026 · Europe PMC] Clinical Performance of Mobile Applications for Detecting Skin Cancer : A Cross-Sectional Study.
- [2026 · Europe PMC] Chemically Informed Artificial Intelligence Decoding of Full-Spectrum SERS Fingerprints for pH-Guided Intraoperative Assessment of Freshly Excised Melanoma Specimens.
- [2026 · Europe PMC] Therapeutic Hybrid Intelligence with Neural and Knowledge-based Expert Reasoning for SRS (THINKERS): an AI model for melanoma brain metastases.
- [2026 · Europe PMC] A Dual-Stream Feature Learning Framework with Adaptive Bio-Inspired Protozoa-Starfish Optimization for Melanoma Classification.
- [2025 · Europe PMC] Diagnosis of Melanoma with Artificial Intelligence Techniques: An Evaluation of Hybrid Models Using Deep Learning and Classical Machine Learning Techniques
- [2026 · Europe PMC] A Comparative Study of Skin Cancer Image Classification Techniques
- [2026 · Europe PMC] Dermoscopy Explainable Intelligence Performance in Evaluating Melanoma and Non-Melanoma Skin Cancer.
- [2025 · Europe PMC] Impact of fine-tuning parameters of convolutional neural network for skin cancer detection.
- [2025 · Europe PMC] Artificial Intelligence and New Technologies in Melanoma Diagnosis: A Narrative Review.
- [2025 · Europe PMC] EnsembleSkinNet: a transfer learning-based framework for efficient skin cancer detection with explainable AI integration.
- [2026 · Europe PMC] MaSA-UNet: Manhattan Self-Attention U-Net for Skin Lesion Segmentation

**Classificação de úlceras de pé diabético em fotos** — conceitos exigidos: ulcers; extraStrong não exigidos: diabetic, foot, photos

- [2026 · Europe PMC] Artificial intelligence and machine learning in chronic venous disease and venous leg ulcers.
- [2026 · Europe PMC] Research Progress on Artificial Intelligence in the Management of Diabetic Foot Ulcers.
- [2026 · Europe PMC] Precision nutrition in diabetic foot ulcers: multimodal artificial intelligence for personalized metabolic management.
- [2026 · Europe PMC] Performance of artificial intelligence in diabetes-related foot ulcer detection and assessment: a scoping review of clinical validation studies.
- [2026 · Europe PMC] An explainable artificial intelligence system for prognostic assessment and decision support in diabetic foot ulcer care: a multicentre derivation and validation study with prospective randomised evaluation
- [2027 · Europe PMC] Artificial Intelligence and Machine Learning in Diabetic Foot Ulcer Care: Advances in Diagnosis, Treatment, Prognosis, and Novel Therapeutic Strategies.
- [2025 · Europe PMC] A feature explainability-based deep learning technique for diabetic foot ulcer identification.
- [2026 · Europe PMC] An explainable artificial intelligence system for prognostic assessment and decision support in diabetic foot ulcer care: a multicentre derivation and validation study with prospective randomised evaluation.
- [2026 · Europe PMC] Accuracy of deep learning for risk prediction and screening of diabetic foot Ulcers: A systematic review and meta-analysis.
- [2026 · Europe PMC] Machine Learning Applications for Venous Ulcer Assessment and Wound Care: A Review.
- [2026 · Europe PMC] Information Quality Requirements for AI-Generated Patient Education Materials in Diabetic Foot Ulcer Care: A Directed Qualitative Content Analysis of Patient and Nurse Perspectives.
- [2025 · Europe PMC] Diabetic Foot Ulcers: Artificial Intelligence-Driven Network Analysis for Amputation Risk Prediction

**Classificação de dor lombar crônica por voz** — conceitos exigidos: (nenhum curado — fallback 2 termos fortes); extraStrong não exigidos: pain, chronic, voice

- [2025 · Europe PMC] Leveraging voice biomarkers to quantify chronic pain: a rapid review.
- [2025 · Europe PMC] Artificial Intelligence-Assisted Scribing for Chronic Pain Care: A Narrative Review.
- [2023 · Europe PMC] A Review of Voice-Based Pain Detection in Adults Using Artificial Intelligence.
- [2023 · Europe PMC] The Impact of COVID-19 on Chronic Pain: Multidimensional Clustering Reveals Deep Insights into Spinal Cord Stimulation Patients
- [ensaio · ClinicalTrials.gov] Virtual Outreach and Individualized Coaching Extension

**Rastreamento de câncer colorretal em adultos jovens** — conceitos exigidos: colorectal cancer; extraStrong não exigidos: adults, young

- [2026 · Europe PMC] Colorectal Lesion diagnosis using transformer and deep learning with multiscale feature interface.
- [2026 · Europe PMC] Artificial-intelligence- and multi-omics-guided predictive and drug repurposing framework construction for colorectal cancer: evidence from succinylation-neutrophil signatures.
- [2026 · Europe PMC] Lessons learned from the validation of a machine learning-based colorectal carcinoma screening pipeline in sub-Saharan Africa.
- [2026 · Europe PMC] Artificial Intelligence-Assisted Endoscopic Imaging for Predicting Lymph Node Metastasis in Submucosal Colorectal Cancer.
- [2026 · Europe PMC] Artificial Intelligence in Therapeutic Decision-Making for Colorectal Cancer: An Integrative Review
- [2026 · Europe PMC] Machine Learning-Based Risk Scoring Using Clinical and Surgical Variables for Severe Complications after Rectal Cancer Surgery.
- [2026 · Europe PMC] Liquid Biopsy in Colorectal Cancer: Future Perspectives Through the Lens of Artificial Intelligence-A Comprehensive Review of Novel Literature.
- [2026 · Europe PMC] Next-Generation Biomarkers and Artificial Intelligence in Colorectal Cancer: From Multi-Omic Data Integration to Clinical Application.
- [2025 · Europe PMC] Deep Learning and Image Generator Health Tabular Data (IGHT) for Predicting Overall Survival in Patients With Colorectal Cancer: Retrospective Study.
- [2026 · Europe PMC] [Artificial intelligence in colorectal cancer screening and diagnosis].
- [2026 · Europe PMC] Cohort-scale Spatial Host-Microbiome Predicts Post-Resection Recurrence in Colorectal Cancer
- [2026 · Europe PMC] HistoNav: AI-Based H&E Histopathology Predicts Disease-Specific Survival and Guides Adjuvant Chemotherapy Decisions in Stage II/IIIA Colorectal Cancer.
- [2024 · Europe PMC] Ulcerative Colitis, LAIR1 and TOX2 Expression, and Colorectal Cancer Deep Learning Image Classification Using Convolutional Neural Networks.
- [2025 · Europe PMC] Applications of Artificial Intelligence and Machine Learning in Microbiome and Colorectal Cancer Research: Diagnostic Advances, Prognostic Tools, and Forensic Implications.

**Predição de acidente vascular cerebral em pacientes com fibrilação atrial** — conceitos exigidos: stroke; extraStrong não exigidos: atrial, fibrillation

- [2026 · Europe PMC] Brain Stroke Risk Prediction Using Machine Learning, Deep Learning and Explainable AI
- [2026 · Europe PMC] Artificial Intelligence Methods in Stroke Prediction: A Narrative Review.
- [2026 · Europe PMC] Accuracy of Automated Deep Learning versus Expert Clinicians for Diagnosis of Acute Lacunar Stroke on CTP.
- [2025 · Europe PMC] Beyond visual inspection: the deep learning revolution in quantitative cerebrovascular imaging.
- [2026 · Europe PMC] Towards trustworthy brain stroke diagnosis using a lightweight explainable deep learning framework for CT imaging.
- [2026 · Europe PMC] Multi-dimensional MRI representation and privileged learning approaches to functional outcome prediction for ischemic stroke patients.
- [2026 · Europe PMC] Towards Trustworthy Brain Stroke Diagnosis Using a Lightweight Explainable Deep Learning Framework for CT Imaging
- [2026 · Europe PMC] Artificial Intelligence Applications in Stroke Registry Research: Current Progress, Challenges, and Future Directions.
- [2026 · Europe PMC] Artificial Intelligence in Stroke Rehabilitation: A 20-Year Bibliometric Analysis of Digital Health Trends and Technologies.
- [2026 · Europe PMC] Artificial Intelligence-Derived Electrocardiographic Age Enhances Stroke Risk Stratification in Patients With Atrial Fibrillation With a CHA2DS2-VA Score of 1.
- [2026 · Europe PMC] Artificial intelligence for cerebrovascular digital subtraction angiography: methods, evidence, and challenges.
- [2026 · Europe PMC] Predicting stroke risk using retinal imaging with artificial intelligence: a scoping review of current evidence.
- [2026 · Europe PMC] The Role of Artificial Intelligence in Diagnosing Acute Ischemic Stroke Using Diffusion MRI: A Multicenter External Validation Study.
- [2026 · Europe PMC] Predictive analysis in acute ischemic stroke imaging.
- [ensaio · ClinicalTrials.gov] Integrating Wearable Monitoring and Clinical Data for Stroke Early Warning
- [ensaio · ClinicalTrials.gov] Artificial Intelligence-enabled Large-scale Electrocardiogram Feature Extraction and Exploring Association Between the Extracted Features and Mortality, Stroke or Various Health Outcome of Interest
- [ensaio · ClinicalTrials.gov] DELTA (Detecting and Predicting Atrial Fibrillation in Post-Stroke Patients)

## Para a próxima etapa (não feito aqui)

1. Exigir o termo do problema (extraStrong) ou equivalente, não só modalidade/conceito curado — é a correção que ataca pneumotórax, prematuridade, hipoglicemia, hanseníase, FA, colorretal jovem, AVC+FA de uma vez.
2. Filtro de IA + ano mínimo em todas as fontes (gota/burnout/extração via Crossref).
3. Glossário: significativo, eletiva(s), extração, evolução(ões) clínica(s), livre, lombar, otimização; 'alta' ambígua; avisos falsos (Leitura, básicas, taxa, tipo).
4. Selo de evidência escassa quando poucos pertinentes — e, pelo R10, também quando os mantidos não contêm o recorte (escassa do tema, não só contagem).
5. Recalibrar escores/faixas com âncoras de maturidade conhecida (mamografia, retinopatia diabética, FA no ECG) vs. temas iniciais/operacionais.
6. Rodar esta mesma linha de base (35 temas PT + EN do painel/reserva) após as correções e comparar tema a tema; manter a reserva intocada até lá.


---

## Medição pós-correção (rodada 2, 18/12/2026)

Motor avaliado: build pública nova exportada (`pública v2026.12.18.2`, `núcleo compartilhado v2026.12.18.2`), ainda **não publicada** no link. Mesmo método da linha de base: funções extraídas do `<script>` exportado sem alterar o código (stubs mínimos de DOM em Node 24), fluxo `resolveQuery` → `searchAllPapers(q,25)` + `searchTrialsRetry(q)` → `filterRelevant`/`filterRelevantTrials` → escores do código (evidência/maturidade, média, faixas ≥68 Promissor, ≥48 Potencial moderado, senão Incubação; selo clínico = evidência ≥65 e ≥2 ensaios filtrados; selo de evidência escassa = menos de 3 artigos pertinentes, zero sem ficha). Contexto Pesquisa, nenhum dado marcado. 35 buscas sequenciais em PT (painel 20 + críticos 3 + reserva 12), pausa de 0,7 s entre temas, 18/12/2026 de manhã (America/Sao_Paulo). Aviso de termo central perdido registrado e busca seguida (como "buscar mesmo assim").

**429:** OpenAlex e Semantic Scholar responderam HTTP 429 nos 4 temas em que o fallback foi acionado e eles foram consultados (Hodgkin e glosas; dor lombar por voz e colorretal jovem na reserva). O motor registrou as fontes como limitadas e não repetiu a tentativa nelas; PubMed/Crossref responderam nesses temas. Nos demais 31 temas o Europe PMC trouxe ≥3 pertinentes e o fallback nem foi acionado. Nenhuma fonte foi martelada além do retry que o próprio motor faz nas fontes primárias.

**Leitura da comparação (importante):** a classificação limpo/parcial/fora segue o mesmo critério da linha de base — títulos mantidos. Dois efeitos novos aparecem ao mesmo tempo: (1) o recorte que define o problema deixou de se perder (nenhum tema do painel/críticos fora do tema; reserva fora só cancelamento e extração); (2) a busca por conceitos (AND título/resumo) + filtro título/resumo mantém até 25 artigos pertinentes no resumo, e vários temas antes "limpos" com poucos mantidos (filtro estreito) agora saem "parciais" por diluição no título (pele, retinopatia diabética, chatbot, quedas, fraude). Ou seja: menos ficha de outro tema, mais diluição dentro do tema — a centralidade atual (todos os conceitos no título/resumo, ao menos um conceito central) ainda deixa passar revisão ampla que menciona o recorte no resumo. Escores subiram em temas maduros (mamografia Incubação 37 → Promissor 74; pólipos 52 → 76) e a faixa vem com motivo e aviso de não comparabilidade; mesmo assim, nota de tema diluído pode ficar alta (pneumotórax parcial 52, leitos parcial 61, fraude parcial 63) — a nota resume a busca, não a pureza do recorte.

### Resumo antes/depois

| Grupo | Antes (limpos/parciais/fora) | Depois (limpos/parciais/fora) |
|---|---|---|
| Painel 20 (PT) | 13 / 6 / 1 (pneumotórax) | 6 / 14 / 0 |
| Críticos novos do Duet (3) | 0 / 0 / 3 | 2 / 1 / 0 |
| Reserva 12 | 1 / 6 / 5 | 2 / 8 / 2 (cancelamento, extração) |

Selos de evidência escassa disparados: Hodgkin (2 artigos) e dor lombar por voz (2). Hanseníase ficou com 3 artigos pertinentes — sem selo, porque o limiar é menos de 3. Nenhum tema deu zero/sem ficha nesta rodada; zero continua sem ficha por regra (verificado em sandbox na completa e na validação da build).


### Painel de 20 temas (PT) — antes/depois

| Tema | Antes: mantidos (ensaios), faixa, classe | Depois: consulta EN, mantidos (ensaios)/bruto, faixa, classe | Avisos/falhas depois | Leitura |
|---|---|---|---|---|
| Detecção de câncer de pele pela câmera do celular | 5 (1); Incubação 35; limpo | `detection skin cancer smartphone camera`; 25 (3) / 25 art., 8 ens.; Potencial moderado 59 (ev 41, mat 77); **parcial** | — | 20/25 pele/melanoma no título, mas só 7/25 smartphone/mobile — diluição (antes 5/5 limpo, filtro estreito) |
| Medição de carga tumoral no PET/CT de linfoma de Hodgkin | 9 (0); Incubação 25; parcial | `measurement tumor burden pet ct hodgkin lymphoma`; 2 (0) / 27 art., 1 ens.; Incubação 18 (ev 18, mat 18); **parcial** | OpenAlex (HTTP 429); Semantic Scholar (HTTP 429 — fonte limitada nesta tentativa (sem novas tentativas por alguns minutos)); SELO evidência escassa | só 2 pertinentes (1 Hodgkin PET/CT, 1 TMTV em linfoma) → selo de evidência escassa; 429 OpenAlex/Semantic no fallback |
| Classificação de nódulos pulmonares na tomografia | 13 (2); Incubação 35; limpo | `classification pulmonary nodules computed tomography`; 24 (8) / 25 art., 10 ens.; Potencial moderado 51 (ev 18, mat 84); **limpo** | — | 20/24 nódulo no título; resto câncer de pulmão/Lung-RADS |
| Rastreamento de retinopatia diabética com fotos de fundo de olho | 14 (6); Potencial moderado 52; limpo | `screening diabetic retinopathy fundus photography`; 24 (2) / 25 art., 10 ens.; Potencial moderado 49 (ev 26, mat 72); **parcial** | — | 15/24 retinopatia diabética no título; resto retina/fundo de olho em diabetes |
| Detecção de câncer de mama na mamografia | 9 (2); Incubação 37; limpo | `detection breast cancer mammography`; 24 (7) / 24 art., 10 ens.; Promissor 74 (ev 64, mat 84); **limpo** | — | 22/24 mamografia/mama; Promissor 74 (antes Incubação 37, abaixo de fraude) |
| Detecção de pneumotórax na radiografia de tórax | 25 (7); Potencial moderado 52; FORA | `detection pneumothorax chest radiograph`; 25 (5) / 25 art., 10 ens.; Potencial moderado 52 (ev 18, mat 85); **parcial** | — | 11/25 pneumothorax no título (antes 0/25); resto radiografia de tórax com IA mencionando o conceito no resumo |
| Detecção de hemorragia intracraniana na tomografia de crânio | 7 (0); Incubação 33; parcial | `detection hemorrhage computed tomography skull`; 6 (1) / 8 art., 2 ens.; Incubação 35 (ev 37, mat 32); **parcial** | termo central perdido: intracraniana | 4/6 hemorragia no título + 2 leitura de TC de crânio; aviso 'intracraniana' persiste |
| Detecção de pólipos na colonoscopia | 4 (3); Potencial moderado 52; limpo | `detection polyps colonoscopy`; 25 (6) / 25 art., 10 ens.; Promissor 76 (ev 67, mat 85); **limpo** | — | 22/25 pólipo/adenoma/colonoscopia; Promissor 76 |
| Leitura automática de eletrocardiograma em unidades básicas de saúde | 17 (6); Promissor 68; parcial | `reading automated electrocardiogram unit health`; 22 (8) / 24 art., 10 ens.; Promissor 70 (ev 58, mat 82); **parcial** | termo central perdido: básicas | ECG com IA em geral, 0/22 atenção primária no título; aviso 'básicas' persiste (antes avisos falsos Leitura/básicas; 'Leitura' corrigido) |
| Predição de sepse neonatal na UTI neonatal | 13 (1); Incubação 33; limpo | `prediction neonatal sepsis intensive care unit`; 23 (1) / 25 art., 3 ens.; Potencial moderado 49 (ev 34, mat 64); **parcial** | — | 14/23 neonatal e 12/23 sepse no título; diluição pediátrica/UTI |
| Gota em pacientes com alta taxa de ácido úrico | 21 (0); Incubação 30; parcial/grave | `gout patients rate uric acid`; 13 (0) / 24 art., 1 ens.; Incubação 30 (ev 18, mat 42); **parcial** | — | 10/13 gota/ácido úrico no título, anos 2022–2026, todos com IA (antes 21 com Crossref 1899–1986 sem IA); consulta corrigida ('rate', sem 'discharge') |
| Saúde mental de profissionais de saúde com burnout | 10 (0); Incubação 24; parcial | `mental health professionals burnout`; 25 (4) / 25 art., 8 ens.; Potencial moderado 57 (ev 33, mat 81); **parcial** | — | 7/25 burnout no título; resto saúde mental de profissionais (antes 10/10 burnout, com Crossref antigo) |
| Chatbot para orientar gestantes no pré-natal | 6 (1); Incubação 35; limpo | `chatbot pregnant women prenatal`; 21 (1) / 21 art., 2 ens.; Potencial moderado 58 (ev 51, mat 64); **parcial** | termo central perdido: orientar | 11/21 chatbot e 16/21 gestação/pré-natal no título; diluição (antes 6/6 limpo); aviso 'orientar' |
| Previsão de surtos de dengue com dados climáticos | 5 (0); Incubação 21; limpo | `prediction outbreaks dengue data climatic`; 19 (0) / 24 art., 0 ens.; Incubação 36 (ev 18, mat 53); **limpo** | — | 18/19 dengue no título |
| Detecção de quedas em idosos com sensores domiciliares | 13 (4); Incubação 45; limpo | `detection falls elderly sensors home`; 6 (0) / 6 art., 3 ens.; Incubação 21 (ev 18, mat 23); **parcial** | — | idosos/sensores domiciliares, queda só implícita nos títulos (antes 13 limpos) |
| Detecção de fraude em contas hospitalares | 5 (0); Potencial moderado 55; limpo | `detection fraud hospital billing accounts`; 25 (0) / 25 art., 0 ens.; Potencial moderado 63 (ev 60, mat 65); **parcial** | — | 6/25 fraud e 6/25 billing/claims/audit no título; resto faturamento/contas com IA (antes 5/5 fraude) |
| Previsão de faltas a consultas agendadas no ambulatório | 4 (0); Incubação 19; limpo | `prediction no-show scheduled appointments outpatient`; 6 (0) / 7 art., 0 ens.; Incubação 22 (ev 18, mat 25); **parcial** | — | 3/6 no-show no título; entra 1 retinopatia diabética e lembretes genéricos |
| Transcrição automática de consultas médicas | 12 (2); Incubação 45; limpo | `transcription automated medical consultations`; 25 (4) / 25 art., 4 ens.; Potencial moderado 57 (ev 33, mat 81); **limpo** | — | 22/25 scribe/transcrição/documentação |
| Otimização de escalas de enfermagem | 6 (0); Incubação 33; limpo | `optimization nurse staffing schedules`; 24 (1) / 24 art., 2 ens.; Incubação 47 (ev 26, mat 68); **limpo** | — | 22/24 enfermagem/escalas; aviso falso 'Otimização' corrigido (consulta com 'optimization') |
| Previsão de ocupação de leitos hospitalares | 8 (0); Incubação 21; parcial | `prediction occupancy beds hospital`; 25 (0) / 25 art., 1 ens.; Potencial moderado 61 (ev 56, mat 65); **parcial** | — | só 1/25 'bed' e 8/25 ocupação/admissão/alta no título; resto operação hospitalar/urgência (antes 8 mantidos com Crossref antigo) |

Títulos mantidos depois:


**Detecção de câncer de pele pela câmera do celular** — conceitos exigidos: skin cancer, smartphone/wearable

- [2026 · Europe PMC] Skin Cancer: Screening and Prevention.
- [2026 · Europe PMC] Performance of Artificial Intelligence in Skin Cancer Detection: An Umbrella Review of Systematic Reviews and Meta-Analyses.
- [2026 · Europe PMC] New Primary and Secondary Prevention Measures for Cutaneous Melanoma: A Systematic Review.
- [2026 · Europe PMC] Artificial intelligence-based smartphone application for skin cancer detection: a prospective diagnostic accuracy study.
- [2025 · Europe PMC] AI-driven skin cancer detection from smartphone images: A hybrid model using ViT, adaptive thresholding, black-hat transformation, and XGBoost.
- [2025 · Europe PMC] Assessment of a Smartphone-Based Neural Network Application for the Risk Assessment of Skin Lesions under Real-World Conditions.
- [2026 · Europe PMC] Artificial intelligence (AI)-assisted diagnosis of skin diseases: From image classification to dermatology-specific multimodal clinical reasoning.
- [2026 · Europe PMC] Artificial Intelligence Meets Nail Diagnostics: Emerging Image-Based Sensing Platforms for Non-Invasive Disease Detection.
- [2026 · Europe PMC] Active detection of melanoma via a dual-extraction-driven flexible microneedles sensor.
- [2025 · Europe PMC] Symptom Monitoring in Oncological Patients Using Wrist-Worn Wearables: A Machine Learning Approach.
- [2026 · Europe PMC] An online cutaneous melanoma risk screen tool.
- [2026 · Europe PMC] Evolving strategies may facilitate oral pathology and cancer surveillance, monitoring, and detection for patients at risk.
- [2025 · Europe PMC] Skin Cancer Detection in Diverse Skin Tones by Machine Learning Combining Audio and Visual Convolutional Neural Networks.
- [2026 · Europe PMC] Wearable Technologies for Cancer Therapy and Monitoring: A Comprehensive Review.
- [2026 · Europe PMC] Automated Skin Lesion and Cancer Detection Using Computer Vision: A Comprehensive Review.
- [2026 · Europe PMC] Smartphone Applications in Dermatology With Special Focus on AI: A European-Continent-Based Review.
- [2026 · Europe PMC] Non-Invasive Skin Cancer Diagnosis by Electrical Impedance Spectroscopy: Biophysics, Devices, Clinical Evidence, and Future Directions.
- [2025 · Europe PMC] Assessment of image quality on the diagnostic performance of clinicians and deep learning models: Cross-sectional comparative reader study.
- [2024 · Europe PMC] Patient-led skin cancer teledermatology without dermoscopy during the COVID-19 pandemic: important lessons for the development of future patient-facing teledermatology and artificial intelligence-assisted -self-diagnosis.
- [2025 · Europe PMC] Equity and Generalizability of Artificial Intelligence for Skin-Lesion Diagnosis Using Clinical, Dermoscopic, and Smartphone Images: A Systematic Review and Meta-Analysis.
- [2024 · Europe PMC] Evaluation of an artificial intelligence-based decision support for the detection of cutaneous melanoma in primary care: a prospective real-life clinical trial.
- [2024 · Europe PMC] [Artificial intelligence integrated in a smartphone app is accurate in diagnosing melanoma in individuals with lighter skin color.]
- [2026 · Europe PMC] Diagnostic Accuracy of Artificial Intelligence Applications on a Diverse Skin Image Set.
- [2024 · Europe PMC] Accuracy of an artificial intelligence as a medical device as part of a UK-based skin cancer teledermatology service.
- [2026 · Europe PMC] Artificial intelligence powered mobile health apps for skin cancer detection: current challenges and a systems thinking approach for improved public health outcomes in low- and middle-income countries.
- [ensaio · ClinicalTrials.gov] ARTIficial Intelligence-based Smartphone Application for Skin Cancer Detection
- [ensaio · ClinicalTrials.gov] How Consistent is the Output of DERM, When Used to Assess Images of Potentially Cancerous Skin Lesions.
- [ensaio · ClinicalTrials.gov] AI-based Medical Device Validation for Early Melanoma Detection

**Medição de carga tumoral no PET/CT de linfoma de Hodgkin** — conceitos exigidos: Hodgkin, tumor burden/TMTV, PET, measurement

- [2026 · Europe PMC] Automated RECOMIA AI-based total metabolic tumor volume in lymphoma - a retrospective study.
- [2020 · PubMed] Automated quantification of baseline imaging PET metrics on FDG PET/CT images of pediatric Hodgkin lymphoma patients.

**Classificação de nódulos pulmonares na tomografia** — conceitos exigidos: pulmonary nodule, computed tomography

- [2026 · Europe PMC] Artificial intelligence for automated lung nodule detection in chest computed tomography scans.
- [2026 · Europe PMC] ACR lung-RADS: updates and future directions.
- [2026 · Europe PMC] First steps in clinical implementation of a lung nodule classification method by artificial intelligence.
- [2026 · Europe PMC] Application of Artificial Intelligence in Chest X-ray for Assessing Lung Nodule Malignancy Risk in Comparison to Computed Tomography
- [2026 · Europe PMC] COVID-19 Vaccination and Pulmonary Nodules: A Narrative Review of Causality, Detection Bias and Thoracic Imaging Pitfalls.
- [2026 · Europe PMC] LungAI: An AI Biomarker that Refines Lung-RADS v2022 Triage of Screen-Detected Pulmonary Nodules
- [2026 · Europe PMC] Artificial Intelligence Model-based Iterative Reconstruction for Lung Ultra-lowdose CT: Image Quality, Ground-glass Nodules Detectability, and Lung-RADS Evaluation.
- [2026 · Europe PMC] A narrative review on CT-based evaluation and prediction of lung nodule growth: current status and future directions.
- [2026 · Europe PMC] Pulmonary nodules: classification, biomarkers, signaling pathways, diseases, early diagnosis and management.
- [2026 · Europe PMC] Impact of CT slice thickness reduction algorithm on AI-based lung nodule detection in chest CTs of colorectal cancer patients.
- [2026 · Europe PMC] Improving follow-up of incidental pulmonary nodules in the emergency department using an artificial intelligence-supported workflow.
- [2026 · Europe PMC] Artificial Intelligence in Lung Cancer: From Algorithmic Performance to Clinical Implementation and Precision Oncology
- [2026 · Europe PMC] Pediatric-specific computer-aided detection of lung nodules in computed tomography scans.
- [2026 · Europe PMC] Contactless Intelligent Anti-Interference Lung Nodule Detection Method for Early Disease Detection.
- [2025 · Europe PMC] Establishing an AI-based diagnostic framework for pulmonary nodules in computed tomography.
- [2026 · Europe PMC] Deep learning-based detection and classification of airway nodules on CT for early medical intervention.
- [2026 · Europe PMC] Radiomic Feature Stability in Low-Dose CT and 3D Segmentation for Pulmonary Nodules: Phantom and Multicenter Evaluation.
- [2026 · Europe PMC] Diagnostic performance of machine learning models based on dual-phase 99mTc-MIBI SPECT/CT semiquantitative parameters for differentiating benign and malignant pulmonary nodules.
- [2026 · Europe PMC] Machine/Deep Learning-Based Position Prediction of Pulmonary Nodules in Free- Breathing CT-Guided Lung Puncture: A Single-Center Prospective Cohort Study
- [2026 · Europe PMC] Benchmarking of AI and Radiologists for Indeterminate Lung Nodule Malignancy Risk Estimation at Screening CT: The LUNA25 Challenge.
- [2026 · Europe PMC] Comparative Performance of 3 Artificial Intelligence Systems for Lung Nodule Characterization in Low-Dose Computed Tomography Screening.
- [2026 · Europe PMC] Towards interpretable AI in personalized medicine through a radiological-biological radiomics dictionary linking semantic Lung-RADS and imaging radiomics features.
- [2026 · Europe PMC] Comparison of Two Deep Learning Models and Their Combination for 1-year Lung Cancer Detection in Two Screening Cohorts.
- [2026 · Europe PMC] Performance validation of a closed loop fully automated AI model for lung nodule stratification in screening cases.
- [ensaio · ClinicalTrials.gov] A Study to Assess the Impact of an Artificial Intelligence (AI) System on Chest X-ray Reporting
- [ensaio · ClinicalTrials.gov] ctDNA Mutations and Methylation Status for Early Detection of Lung Cancer in Patients With Suspicious Lung Nodules
- [ensaio · ClinicalTrials.gov] Intelligent Support for Radiological Reporting of Lung Neoplasms
- [ensaio · ClinicalTrials.gov] Integrating Artificial Intelligence Into Lung Cancer Screening.
- [ensaio · ClinicalTrials.gov] Deep Learning Time-Series Prediction of Long-Term Growth Patterns of Pulmonary Ground-Glass Nodules Using Serial CT
- [ensaio · ClinicalTrials.gov] Clinical Application of Artificial Intelligence Methods in Diagnostic Imaging of Pulmonary Nodules
- [ensaio · ClinicalTrials.gov] Feasibility and Uptake of Low-Dose CT Lung Cancer Screening in Kuwait
- [ensaio · ClinicalTrials.gov] AI Determine Malignancy of GGO on Chest CT

**Rastreamento de retinopatia diabética com fotos de fundo de olho** — conceitos exigidos: retinopathy, diabetic, fundus, photography

- [2027 · Europe PMC] Artificial intelligence in diabetic retinopathy: From deep learning to foundation models, clinical translation, and real-world deployment.
- [2026 · Europe PMC] AI Frameworks for the Early Detection and Management of Diabetic Retinopathy: A Real-World Application.
- [2026 · Europe PMC] Artificial intelligence in fundus photography for type 2 diabetes: a scoping review of systemic biomarkers and multi-organ risk prediction.
- [2026 · Europe PMC] Ultra-widefield color fundus photography in diabetic retinopathy: from panretinal assessment to multimodal integration.
- [2026 · Europe PMC] Artificial intelligence in ophthalmology: from innovation to clinical integration.
- [2026 · Europe PMC] Artificial intelligence-integrated multimodal retinal imaging for early detection and risk stratification of systemic vascular and neurodegenerative diseases.
- [2026 · Europe PMC] One-Year Prediction of Vision-Threatening Diabetic Retinopathy Complications Using Multimodal Artificial Intelligence: A Multicenter Real-World Study
- [2026 · Europe PMC] Advances in Multimodal Imaging and Artificial Intelligence for the Diagnosis and Management of Diabetic Retinopathy: From Biomarkers to Personalized Care.
- [2026 · Europe PMC] Retinal imaging and artificial intelligence analysis.
- [2026 · Europe PMC] AI-driven multimodal retinal imaging for early detection and risk stratification of vascular and neurodegenerative diseases.
- [2026 · Europe PMC] Artificial intelligence in diabetic retinopathy: from automated screening to risk-stratified care.
- [2025 · Europe PMC] The Role of Artificial Intelligence in the Diagnosis, Segmentation, and Prediction of Retinal Vein Occlusion: A Systematic Review.
- [2026 · Europe PMC] Prevalence of Potentially Sight-Threatening Pathology Detected by Non-Mydriatic Fundus Photography in a National Diabetic Screening Platform.
- [2026 · Europe PMC] A decade of artificial intelligence research in ophthalmology: Global trends and transferable insights for medical AI.
- [2026 · Europe PMC] Comparative assessment of diagnostic agreement between artificial intelligence and general practitioners in diabetic retinopathy screening using non-mydriatic fundus photography.
- [2025 · Europe PMC] AI-based methods for diagnosing and grading diabetic retinopathy: A comprehensive review.
- [2025 · Europe PMC] Narrative Review of Artificial Intelligence in Ophthalmic Disease Detection : Artificial Intelligence in Ophthalmic Diseases Detection.
- [2026 · Europe PMC] Peripheral retinal haemorrhage density on ultra-widefield imaging as a novel biomarker for predicting diabetic retinopathy progression: a 2-year longitudinal study in Asians.
- [2026 · Europe PMC] From validation to public health impact: implementing equitable AI-enabled diabetic retinopathy screening.
- [2026 · Europe PMC] Real-world performance of an AI system for diabetic retinopathy screening.
- [2026 · Europe PMC] Diagnostic Accuracy and Real-Life Advantages of the MONA.health Artificial Intelligence Software in Screening for Diabetic Retinopathy and Maculopathy.
- [2026 · Europe PMC] AI-Assisted Triage for Diabetic Retinopathy Integrated into Routine Diabetes Care: A Real-World Diagnostic Accuracy Study of the DAIRET® Algorithm.
- [2024 · Europe PMC] The application of artificial intelligence in diabetic retinopathy: progress and prospects.
- [2025 · Europe PMC] Leveraging Artificial Intelligence for Diabetic Retinopathy Screening and Management: History and Current Advances.
- [ensaio · ClinicalTrials.gov] Clinical Efficacy of Implementing an AI-SaMD for Funduscopy Analysis in Patients With Diabetes Mellitus
- [ensaio · ClinicalTrials.gov] Comparison of Aurora Fundus Camera With Traditional Camera in Diabetic Retinopathy With Visual Artificial Intelligence

**Detecção de câncer de mama na mamografia** — conceitos exigidos: breast cancer, mammography

- [2026 · Europe PMC] Artificial Intelligence in Breast Cancer Diagnosis, Treatment, and Perioperative Management: A Systematic Review of Current Applications and Future Perspectives.
- [2026 · Europe PMC] Application of Machine Learning for Mean Glandular Dose Prediction Utilizing DICOM Mammography Images.
- [2026 · Europe PMC] Mammography datasets and artificial intelligence for breast cancer detection: challenges, bias, and future directions.
- [2026 · Europe PMC] Independent evaluation of machine learning and deep learning models for breast cancer detection.
- [2026 · Europe PMC] A Two-Stage Ensemble Machine Learning Pipeline for Breast Cancer Diagnosis from Digital Mammograms.
- [2026 · Europe PMC] Artificial Intelligence and Machine Learning in Drug-Resistant Breast Cancer Management: A Systematic Review.
- [2026 · Europe PMC] Development of an Ensemble Deep Learning Model for Breast Cancer Diagnosis
- [2026 · Europe PMC] Artificial Intelligence in Early Breast Cancer Detection: A Systematic Review of Innovations in Preventive Women's Healthcare.
- [2026 · Europe PMC] Comparative 10-year performance of mammography artificial intelligence, polygenic, and clinical breast cancer risk models in the Kaiser Permanente Research Bank.
- [2026 · Europe PMC] Artificial intelligence in breast cancer research: a systematic review and bibliometric analysis of emerging trends and future directions.
- [2026 · Europe PMC] Artificial Intelligence as a Catalyst for Equitable Breast Cancer Screening in South Asia: Opportunities, Barriers and a Framework for Responsible Deployment.
- [2026 · Europe PMC] AI-integrated versus Standard Mammography Screening Pathways: A Systematic Review and Network Meta-Analysis of Diagnostic Accuracy.
- [2026 · Europe PMC] Numerical Interpretation of Variation Indices of Tumor Outline Tracking Using Artificial Intelligence Mapping.
- [2026 · Europe PMC] Integrating DNA methylation biomarkers for breast cancer risk prediction using artificial intelligence.
- [2026 · Europe PMC] Different BI-RADS breast cancer diagnosis using MobileNetV1 and vision transformer based on explainable artificial intelligence (XAI).
- [2026 · Europe PMC] Investigating Artificial Intelligence Performance on Mammographic Cases in High- and Low-Resourced Countries.
- [2026 · Europe PMC] DensiThAI: A Multi-View Deep Learning Framework for Breast Density Estimation Using Infrared Images.
- [2026 · Europe PMC] Ultrasound Beyond the Clinic: Wearable Sensing Systems for Breast Cancer Detection and Longitudinal Monitoring.
- [2026 · Europe PMC] Enhancing breast cancer diagnostics: Shape-aware angular feature learning for precision in breast cancer classification.
- [2026 · Europe PMC] Responsible artificial intelligence in medical imaging: a systematic review.
- [2026 · Europe PMC] AI-Driven Breast Cancer Diagnosis: A Systematic Review of Imaging Modalities, Deep Learning, and Explainability.
- [2026 · Europe PMC] Thermo-regulatory response of static and dynamic breast thermography as a biomarker of malignancy
- [2025 · Europe PMC] Review of Artificial Intelligence Techniques for Breast Cancer Detection with Different Modalities: Mammography, Ultrasound, and Thermography Images.
- [2026 · Europe PMC] Comparative evaluation of ResNet-Based AI models for breast cancer detection in digital mammography and digital breast tomosynthesis.
- [ensaio · ClinicalTrials.gov] A Trial Comparing Screening Mammography With and Without Assistance From Artificial Intelligence for Breast Cancer Detection and Recall Rates in Adult Patients
- [ensaio · ClinicalTrials.gov] Study on Female Patients' Mammographic Texture Features
- [ensaio · ClinicalTrials.gov] Evaluation of the Potential Impact of an Artificial Intelligence Solution in Second Reading of Organized Screening.
- [ensaio · ClinicalTrials.gov] Artificial Intelligence in Mammography-Based Breast Cancer Screening
- [ensaio · ClinicalTrials.gov] Use of Artificial Intelligence in the Symptomatic BReAst Clinic SEtting
- [ensaio · ClinicalTrials.gov] Artificial Intelligence in Breast Cancer Screening in Region Östergötland Linkoping
- [ensaio · ClinicalTrials.gov] AI Support in Screening Mammography, Prospective Research Experiment

**Detecção de pneumotórax na radiografia de tórax** — conceitos exigidos: radiograph, pneumothorax, chest

- [2026 · Europe PMC] AI-Assisted Chest X-Ray Interpretation in Resource-Limited Settings: LuAna Stepped-Wedge Trial Protocol.
- [2026 · Europe PMC] Performance Comparison Between Two Versions of a Commercial Artificial Intelligence System for Chest Radiograph Interpretation: A Multicenter Study.
- [2026 · Europe PMC] Novel Artificial Intelligence Chest X-ray Diagnostics: A Quality Assessment of Their Agreement with Human Doctors in Clinical Routine.
- [2026 · Europe PMC] Development and evaluation of a deep learning model for computer-aided diagnosis of neonatal pneumothorax on chest radiographs.
- [2026 · Europe PMC] Performance of an artificial intelligence-based software in detecting pneumothorax on supine chest radiographs: a retrospective study.
- [2026 · Europe PMC] Artificial intelligence as a second reader for pneumothorax detection: redirecting rather than reducing chest CT use.
- [2026 · Europe PMC] Phantom Fairness: A Reproducible Audit of How Automatically Extracted Labels Can Conceal Demographic Disparities in Chest Radiograph Classifiers
- [2026 · Europe PMC] Artificial intelligence and the phantom pneumothorax: Clinical reasoning still matters.
- [2026 · Europe PMC] CT-Referenced Diagnostic Performance and Complementary Error Patterns of Artificial Intelligence Versus a Single Emergency Physician in Chest Radiograph Interpretation: A Retrospective Paired Diagnostic Accuracy Study.
- [2027 · Europe PMC] State of the art: thoracic ultrasound.
- [2026 · Europe PMC] Diagnostic Performance of Different AI Tools for Chest Radiography: A CT-Anchored Per-Abnormality Analysis in a Tertiary Referral Center.
- [2025 · Europe PMC] Evaluation of the effectiveness of the ChatGPT artificial intelligence application in the diagnosis of spontaneous pneumothorax on chest radiograph interpretation.
- [2025 · Europe PMC] Evaluation of the Effectiveness of the ChatGPT Artificial Intelligence Application in the Diagnosis of Pneumothorax on Chest Radiograph Interpretation
- [2025 · Europe PMC] Evaluating a large language model's accuracy in chest X-ray interpretation for acute thoracic conditions.
- [2026 · Europe PMC] Impact of Artificial Intelligence Assistance on Diagnosing Traumatic Pneumothorax: A Comparison of Specialist and Non-Specialist Emergency Physicians.
- [2025 · Europe PMC] Deep learning for pediatric chest x-ray diagnosis: Repurposing a commercial tool developed for adults.
- [2024 · Europe PMC] Improving Fairness of Automated Chest Radiograph Diagnosis by Contrastive Learning.
- [2024 · Europe PMC] AI-Driven Thoracic X-ray Diagnostics: Transformative Transfer Learning for Clinical Validation in Pulmonary Radiography.
- [2026 · Europe PMC] Artificial Intelligence-Based Automated Detection of Chest X-ray Abnormalities as Support for Young Radiologists.
- [2026 · Europe PMC] A Retrospective Multi-Source Clinical Validation of Lenek Intelligent Radiology Assistant: An Artificial Intelligence-Based Chest Radiograph Screening and Triage System for High-Burden Pulmonary and Cardiac Conditions in India
- [2026 · Europe PMC] Chest X-Ray evaluation using GPT for tube thoracostomy or conservative care in non-tension spontaneous pneumothorax.
- [2025 · Europe PMC] Multidisciplinary Evaluation of an AI-Based Pneumothorax Detection Model: Clinical Comparison with Physicians in Edge and Cloud Environments.
- [2026 · Europe PMC] Artificial Intelligence-Assisted Chest Radiography: A Prospective Crossover Multi-Reader Study on Diagnostic Performance and Workflow Efficiency.
- [2025 · Europe PMC] Evaluating AI Models for Pneumothorax Detection on Chest Radiographs: Diagnostic Accuracy and Clinical Trade-Offs.
- [2026 · Europe PMC] Diagnostic Accuracy of Automated Pneumothorax Detection Via Novice-Acquired Ultrasound After Chest Tube Removal: Comparison With Expert Interpretation and Chest Radiography.
- [ensaio · ClinicalTrials.gov] Retrospective Study of Carebot AI CXR Performance in Preclinical Practice
- [ensaio · ClinicalTrials.gov] Multicenter Validation Study of an Artificial Intelligence Tool for Automatic Classification of Chest X-rays
- [ensaio · ClinicalTrials.gov] AI-Assisted Chest X-Ray for Misplaced Endotracheal and Nasogastric Tubes and Pneumothorax in Emergency and Critical Care Settings
- [ensaio · ClinicalTrials.gov] AI Assistance for Detecting Chest X-ray Abnormalities in Emergency Department Patients
- [ensaio · ClinicalTrials.gov] AI Assisted Detection of Chest X-Rays

**Detecção de hemorragia intracraniana na tomografia de crânio** — conceitos exigidos: computed tomography, hemorrhage, skull

- [2026 · Europe PMC] Deep learning for intracranial hemorrhage detection and classification in brain CT scans: a systematic review and hybrid model approach.
- [2026 · Europe PMC] Prospective local validation and threshold calibration of an AI model for intracranial haemorrhage detection on head CT in Nepal: a diagnostic accuracy study with offline, clinician-blinded inference
- [2026 · Europe PMC] An agentic AI framework for integrated decision support and surgical planning in intracerebral hemorrhage.
- [2025 · Europe PMC] Deep learning-based clinical decision support system for intracerebral hemorrhage: an imaging-based AI-driven framework for automated hematoma segmentation and trajectory planning.
- [2025 · Europe PMC] Artificial Intelligence-assisted reader evaluation in acute CT head interpretation (AI-REACT): a multireader multicase study
- [2024 · Europe PMC] AI assisted reader evaluation in acute CT head interpretation (AI-REACT): protocol for a multireader multicase study.
- [ensaio · ClinicalTrials.gov] Assess the Clinical Effectiveness in AI Prioritising CT Heads

**Detecção de pólipos na colonoscopia** — conceitos exigidos: polyps, colonoscopy

- [2026 · Europe PMC] Artificial Intelligence-Assisted Detection and Characterization of Colorectal Polyps during Colonoscopy: Evidence and Future Perspectives.
- [2026 · Europe PMC] Artificial Intelligence-Assisted Colonoscopy for Colorectal Lesion Detection: Current Evidence, Challenges, and Future Directions.
- [2026 · Europe PMC] The yield of artificial intelligence (GI genius) in Lynch syndrome -A randomized tandem-colonoscopy trial.
- [2026 · Europe PMC] Development and Validation of SERRATE: A Deep Learning-Based Tool for Diagnosis of Sessile Serrated Lesions in Colonoscopy Images
- [2026 · Europe PMC] A Machine-Learning Approach to Predicting Adenoma Detection and Surveillance Impact of Deeper Sections in Colorectal Polypectomy Specimens.
- [2026 · Europe PMC] Two-Step Ensemble Convolutional Neural Networks for Colonoscopic Biopsy Classification Resembling Pathologists' Process.
- [2026 · Europe PMC] Application of artificial intelligence in colonoscopy imaging for polyp analysis-A systematic review.
- [2026 · Europe PMC] Deep learning driven colorectal polyp analysis: a review of detection, classification and segmentation methods.
- [2026 · Europe PMC] Bridging the Precancerous Gap in Colorectal Cancer Through AI-Enhanced Liquid Biopsy, Endoscopy, and Digital Pathology.
- [2026 · Europe PMC] Use of artificial intelligence to improve colonoscopy performance in adenoma detection: an updated systematic review and meta-analysis.
- [2026 · Europe PMC] Artificial intelligence-based computer-aided detection systems for adenomas during colonoscopy: a systematic review and Bayesian network meta-analysis.
- [2026 · Europe PMC] Data augmentation method for computer-aided diagnosis using specular reflection.
- [2025 · Europe PMC] Comparative study of endocuff assisted colonoscopy and artificial intelligence in colonoscopy in adenoma and polyp detection: a randomized, back-to-back study.
- [2026 · Europe PMC] Performance of artificial intelligence software: EndoAngel, EndoAID, CAD-EYE, GI Genius, and EndoScreener in adenoma detection: an extended network meta-analysis.
- [2026 · Europe PMC] Real-Time AI-Assisted Detection of Colonic Lesions Using the iIDEAS Intelligent-C Module: A Prospective Single-Center Validation Study.
- [2026 · Europe PMC] Gastrointestinal Tract Polyp Detection, Tracking, and Surveillance and the Role of Artificial Intelligence.
- [2026 · Europe PMC] Computer-aided polyp detection and characterisation systems to support colonoscopy: a systematic review with results stratified by each individual artificial intelligence system.
- [2025 · Europe PMC] Artificial Intelligence in Colonoscopy: A Systematic Review of Adenoma Versus Polyp Detection Rates.
- [2025 · Europe PMC] Effectiveness of artificial intelligence-assisted colonoscopy in detecting and diagnosing colorectal tumors: a systematic review and network meta-analysis.
- [2026 · Europe PMC] Seeing the Unseen: Artificial Intelligence-Assisted Detection of Subtle Colorectal Adenomas During Colonoscopy.
- [2026 · Europe PMC] The role of artificial intelligence in adenoma detection during colonoscopy: a systematic review and meta-analysis of randomized controlled trials-Artificial intelligence and adenoma detection.
- [2026 · Europe PMC] [Challenges and strategies for the integration of artificial intelligence and endoscopy: focusing on colonoscopy practice].
- [2025 · Europe PMC] ARTIFICIAL INTELLIGENCE IN COLONOSCOPY: EVALUATION OF ADENOMA DETECTION RATE AND PERFORMANCE CHARACTERIZATION.
- [2026 · Europe PMC] Outcomes of Artificial Intelligence-Enhanced Colonoscopy in a Tertiary Clinical Setting.
- [2026 · Europe PMC] Impact of Endocuff addition to real-time computer-aided detection of colorectal neoplasia in a randomised tandem colonoscopy trial.
- [ensaio · ClinicalTrials.gov] Artificial Intelligence Identifying Polyps in Real-world Colonoscopy
- [ensaio · ClinicalTrials.gov] Computer Aided Detection of Polyps in Colonoscopy
- [ensaio · ClinicalTrials.gov] The Effectiveness of Bowel Preparation in Colonoscopy Patients Using Artificial Intelligence-assisted Nursing Education
- [ensaio · ClinicalTrials.gov] Explore the Relationship Between the Percentage of Colonoscopy Withdrawal Overspeed and the ADR
- [ensaio · ClinicalTrials.gov] GastroBot: Artificial Intelligence Applied to Bowel Preparation
- [ensaio · ClinicalTrials.gov] AI-Assisted Optical Diagnosis (CADx) for Diminutive Colorectal Polyps

**Leitura automática de eletrocardiograma em unidades básicas de saúde** — conceitos exigidos: electrocardiogram

- [2026 · Europe PMC] Time series electrocardiography (ECG) data for early prediction of cardiac arrest.
- [2026 · Europe PMC] The electrocardiogram and artificial intelligence: turning signals into insights in pediatric and congenital heart disease.
- [2026 · Europe PMC] Artificial intelligence-enhanced electrocardiography for predicting mortality and major adverse cardiovascular events: A systematic review and narrative synthesis.
- [2026 · Europe PMC] Compact neural network algorithm for electrocardiogram classification.
- [2026 · Europe PMC] AI-Enhanced ECG Intelligence: Optimized Deep Learning Pipelines for Early and Reliable Detection of Cardiac Disorders
- [2026 · Europe PMC] Artificial Intelligence for Electrocardiogram Analysis: A Comprehensive Review.
- [2026 · Europe PMC] Artificial Intelligence Enabled Noninvasive Mapping of Cardiac Arrhythmia Origins Using the 12-Lead Electrocardiogram.
- [2026 · Europe PMC] Physiologically Anchored Deep Learning Using Paired Sinus Rhythm and Premature Ventricular Contraction Electrocardiograms for Ventricular Ectopic Origin Localization.
- [2026 · Europe PMC] Domain Knowledge Is Power: Leveraging Physiological Priors for Self-Supervised Representation Learning in Electrocardiography.
- [2026 · Europe PMC] Cross-domain transfer learning strategy enhances interpretability of deep learning model explanations.
- [2026 · Europe PMC] Clinical Usefulness of Artificial Intelligence–Enabled Electrocardiography for Pulmonary Hypertension Detection: A Meta-analysis Based on Pre- and Post-Test Probability
- [2026 · Europe PMC] Memristor-based echo state network for ECG classification: optimizing accuracy and efficiency with different architectures.
- [2026 · Europe PMC] A Review of the Integration of Artificial Intelligence in Cardiac Electrophysiology.
- [2025 · Europe PMC] Systematic Review of Artificial Intelligence and Electrocardiography for Cardiovascular Disease Diagnosis.
- [2026 · Europe PMC] Application of Artificial Intelligence and Machine Learning in Arrhythmia Detection and Pacemaker Data Analysis.
- [2026 · Europe PMC] Artificial intelligence in electrocardiogram interpretation for cardiovascular diagnosis and risk prediction: a systematic review of evidence through May 2026.
- [2026 · Europe PMC] Diagnostic Accuracy of Artificial Intelligence for Detecting ST-Elevation Myocardial Infarction on 12-Lead Electrocardiograms: A Systematic Review and Meta-Analysis.
- [2026 · Europe PMC] Does Electrocardiogram-Based Artificial Intelligence Detect Aortic Stenosis Solely Through Conventional Left Ventricular Hypertrophy Voltage Criteria?: An Analysis of the Clinical Deep Data Accumulation System (CLIDAS) Database.
- [2025 · Europe PMC] Artificial Intelligence in the Diagnosis and Management of Atrial Fibrillation.
- [2026 · Europe PMC] Artificial intelligence in paediatric cardiac critical care: from predictive analytics to continuous physiologic intelligence.
- [2026 · Europe PMC] CARDIO-ML-ED Dataset: A Multi-modal Clinical ECG Database for Machine Learning Applications and Data Analysis
- [2026 · Europe PMC] Artificial intelligence and the evolution of the electrocardiogram: from cardiovascular diagnostic tool to digital biomarker.
- [ensaio · ClinicalTrials.gov] Decision Support System for Diagnosis and Progression of Heart Failure
- [ensaio · ClinicalTrials.gov] Post-market Study to Evaluate Willem AI Platform Arrhythmia Detection From Implantable Cardiac Monitor ECGs in a Multicenter, Real-world Setting
- [ensaio · ClinicalTrials.gov] AID-OMIE - Artificial Intelligence in Detection of Occlusive Myocardial Infarction in Emergency Medicine
- [ensaio · ClinicalTrials.gov] Deployment and Evaluation of Artificial Intelligence Software for Electrocardiogram Analysis and Management in Primary Care
- [ensaio · ClinicalTrials.gov] Deep Learning ECG Evaluation and Clinical Assessment for Competitive Sport Eligibility
- [ensaio · ClinicalTrials.gov] AI-ECG for One-Year Mortality Risk Prediction
- [ensaio · ClinicalTrials.gov] Registry Study for the Evaluation of High-risk Cardiac Patients by WILLEM AI-based ECG Platform
- [ensaio · ClinicalTrials.gov] Deep Learning Detection of Pulmonary Hypertension and Low Ejection Fraction Via Digital Stethoscope and 3-Lead ECG

**Predição de sepse neonatal na UTI neonatal** — conceitos exigidos: neonatal, sepsis, intensive

- [2026 · Europe PMC] AI for Good: Utilizing Machine Learning Tools to Navigate Late Onset Neonatal Sepsis.
- [2026 · Europe PMC] Artificial intelligence in pediatric intensive care units: current applications in sepsis management.
- [2027 · Europe PMC] Antibiotic Duration and Critical Illness after Culture-Negative Late-Onset Sepsis Evaluation in Infants Born Preterm.
- [2026 · Europe PMC] Late-Onset Neonatal Sepsis: Contemporary Epidemiology, Diagnosis, Prevention, and Precision Therapeutics.
- [2026 · Europe PMC] Recent advances in the biosensing platforms for sepsis diagnosis.
- [2025 · Europe PMC] Review of Precision Medicine and Diagnosis of Neonatal Illness.
- [2024 · Europe PMC] Neonatal Infectious Disease: A Major Contributor to Infant Mortality Requiring Advances in Point-of-Care Diagnosis.
- [2024 · Europe PMC] Precision Medicine and Diagnosis of Neonatal Illness
- [2024 · Europe PMC] Current Applications of Artificial Intelligence in the Neonatal Intensive Care Unit
- [2024 · Europe PMC] Clinical Decision Support for Improved Neonatal Care: The Development of a Machine Learning Model for the Prediction of Late-onset Sepsis and Necrotizing Enterocolitis.
- [2025 · Europe PMC] Neonatal and pediatric sepsis: Microbiological insights, diagnostic innovations, and antimicrobial challenges.
- [2026 · Europe PMC] Cross-LLM AI platform meta-research: Non-inferiority of bovine milk-based fortifiers to human milk-based fortifiers
- [2025 · Europe PMC] AI models in clinical neonatology: a review of modeling approaches and a consensus proposal for standardized reporting of model performance.
- [2023 · Europe PMC] Artificial and human intelligence for early identification of neonatal sepsis.
- [2023 · Europe PMC] Early Prediction of Neonatal Sepsis From Synthetic Clinical Data Using Machine Learning.
- [2025 · Europe PMC] Applications of artificial intelligence in early childhood health management: a systematic review from fetal to pediatric periods.
- [2024 · Europe PMC] Hospital Acquired Sepsis, Disease Prevalence, and Recent Advances in Sepsis Mitigation.
- [2022 · Europe PMC] Predicting clinical outcomes using artificial intelligence and machine learning in neonatal intensive care units: a systematic review.
- [2025 · Europe PMC] Artificial intelligence in critical care nursing: A scoping review.
- [2024 · Europe PMC] Continuous prediction and clinical alarm management of late-onset sepsis in preterm infants using vital signs from a patient monitor.
- [2022 · Europe PMC] The principles of whole-hospital predictive analytics monitoring for clinical medicine originated in the neonatal ICU.
- [2019 · Europe PMC] Using Self Organizing Maps to Compare Sepsis Patients from the Neonatal and Adult Intensive Care Unit.
- [2024 · Europe PMC] Transforming neonatal care with artificial intelligence: challenges, ethical consideration, and opportunities.
- [ensaio · ClinicalTrials.gov] Neonatal AI-Based Early Warning System for Late-Onset Sepsis and Necrotizing Enterocolitis in the NICU: Assessment of Response and Effectiveness

**Gota em pacientes com alta taxa de ácido úrico** — conceitos exigidos: uric acid, gout

- [2026 · Europe PMC] Gout: one year in review 2026.
- [2026 · Europe PMC] Xanthine oxidase inhibitors for gout: Applications and novel drug development.
- [2026 · Europe PMC] Gut microbiota, microbial metabolites, and microbiome-directed nutritional interventions in hyperuricemia and gout: mechanisms and translational opportunities.
- [2026 · Europe PMC] Artificial intelligence-enabled flexible surface-enhanced Raman scattering substrate based on silver nanoparticles/polypyrrole/chitosan film for sensitive uric acid detection in saliva, serum and urine.
- [2024 · Europe PMC] Evaluating the risk of developing hyperuricemia in patients with type 2 diabetes mellitus using least absolute shrinkage and selection operator regression and machine learning algorithm.
- [2025 · Europe PMC] [Comprehensive management of tophaceous wound].
- [2025 · Europe PMC] Advances in Xanthine Oxidase Inhibition: A Review of Potential Bioactive Synthetic Compounds.
- [2024 · Europe PMC] Asymptomatic Hyperuricemia: A Nephro-Rheumatological Perspective.
- [2024 · Europe PMC] Wearable intelligent sweat platform for SERS-AI diagnosis of gout.
- [2024 · Europe PMC] Research hotspots and trends related to pain in gouty arthritis from 2014 to 2024: A bibliometric analysis.
- [2024 · Europe PMC] An artificial neural network model for evaluating the risk of hyperuricaemia in type 2 diabetes mellitus.
- [2024 · Europe PMC] Harnessing Protein Hydrolysates and Peptides for Hyperuricemia Management: Insights into Sources, Mechanisms, Techniques, and Future Directions.
- [2022 · Europe PMC] Computer‐assisted in vitro reconstitution of purine degradation pathway to lower the purine content in food

**Saúde mental de profissionais de saúde com burnout** — conceitos exigidos: burnout, mental health

- [2026 · Europe PMC] Suicide probability among physicians: an explainable machine learning analysis of depression, burnout, anxiety, and coping styles.
- [2026 · Europe PMC] Human-AI collaborative generative AI for comfortable care: a doctor-patient-AI feedback loop for pre-operative distress and workforce shortages.
- [2026 · Europe PMC] Advancing Nursing Cognitive Capacity Through Generative AI and Immersive VR as a Structural Intervention for Burnout and Administrative Burden.
- [2025 · Europe PMC] Different artificial neural networks for predicting burnout risk in Italian anesthesiologists.
- [2026 · Europe PMC] Professional burnout among dietitians and the perceived role of artificial intelligence tools.
- [2026 · Europe PMC] Decoding digital burnout in the maritime workforce: An explainable ai approach to digital ageing and deprivation.
- [2026 · Europe PMC] Professional burnout among dietitians and its prevention using artificial intelligence tools
- [2026 · Europe PMC] Enhancing healthcare worker mental health via artificial intelligence-driven work process improvements: a scoping review.
- [2025 · Europe PMC] AI Chatbots for Psychological Health for Health Professionals: Scoping Review.
- [2026 · Europe PMC] Technostress in the Era of Generative Artificial Intelligence: Mental Health Implications in Medical Education.
- [2026 · Europe PMC] Non-Recognition of Online Doctoral Programs in India in the Era of AI, Education 4.0, and Education 5.0: Challenges for Working Professionals
- [2024 · Europe PMC] Evaluating GenAI systems to combat mental health issues in healthcare workers: An integrative literature review.
- [2026 · Europe PMC] From Burden to Balance: Trends in Documentation Workload with Ambient Artificial Intelligence Scribe Adoption.
- [2026 · Europe PMC] Global trends and thematic clusters in healthcare professional education, medical errors, and patient safety: a bibliometric analysis, 2000-2026.
- [2026 · Europe PMC] Machine learning for predicting burnout among healthcare workers: a systematic review and meta-analysis.
- [2026 · Europe PMC] AI-powered documentation in mental health: Opportunities, challenges, and ethical considerations.
- [2026 · Europe PMC] Impact of artificial intelligence and work digitalization on mental health and occupational well-being: a scoping review.
- [2026 · Europe PMC] Cognitive Debt in AI-Augmented Research: Evidence from Neuroscience and Implications for Knowledge Production
- [2026 · Europe PMC] Optimizing Oncology Care Through Collaborative Teams.
- [2026 · Europe PMC] AI-augmented rheumatologist? Reflections on AI-induced technostress, job insecurity and professional identity.
- [2026 · Europe PMC] Factors associated with work-related musculoskeletal disorders using machine learning approaches: a systematic review.
- [2026 · Europe PMC] Generative AI's Impact on the Mental Health of Medical Students: Scenario Analysis.
- [2025 · Europe PMC] [Use of artificial intelligence to prevent aggressions against health professionals].
- [2026 · Europe PMC] Toward personalized shared decision-making: a pilot study on an individualized patient decision aid.
- [2026 · Europe PMC] Doctor of Philosophy (PhD) in Orthopaedics: Barriers, Challenges, and Opportunities in Education and Research.
- [ensaio · ClinicalTrials.gov] NeuroFinance Human Stress Trial During Financial and Informational Volatility
- [ensaio · ClinicalTrials.gov] Collaborative Open Research Initiative Study (CORIS-1)
- [ensaio · ClinicalTrials.gov] Ambient AI Scribe (Voa Health) in Outpatient Clinics: Draft Notes, Documentation Burden, and Well-Being
- [ensaio · ClinicalTrials.gov] Talk-to-Jo" Intelligent Digital Health Companion, Neurocognitive Disorders and Dyads

**Chatbot para orientar gestantes no pré-natal** — conceitos exigidos: prenatal, chatbot, pregnant, women

- [2026 · Europe PMC] Effects of Artificial Intelligence Chatbot Interventions on Women during Pregnancy and Postpartum: A Systematic Review and Meta-analysis.
- [2026 · Europe PMC] Information Needs for Artificial Intelligence Chatbot on Prenatal Care Among Women of Advanced Maternal Age: A Thematic Analysis.
- [2026 · Europe PMC] Designing Rosie the Chatbot with and for Pregnant and New Mothers of Color: a Community-Engaged Study Leveraging Artificial Intelligence and Prevention Science to Improve Maternal and Child Health Outcomes.
- [2026 · Europe PMC] A Bilingual AI-Based Chatbot for Nutrition Education in a Food Is Medicine Intervention for High-Risk Pregnant Women: Design and Development Study.
- [2026 · Europe PMC] The impact of artificial intelligence-based emotional support tools on anxiety and stress levels in high-risk pregnant women.
- [2026 · Europe PMC] Putting equity first: reorienting artificial intelligence for population-level postpartum depression prevention.
- [2026 · Europe PMC] Use of Artificial Intelligence for Preparing Pregnant Women for Labor and Delivery: Literature Review
- [2026 · Europe PMC] Consultation Categories, Satisfaction, and Post-use Health Problems of Medical Chatbot Service Providing Medicine Use Recommendations for Women during Pregnancy and Lactation in Japan.
- [2026 · Europe PMC] Training an AI Chatbot to Manage Health in Underserved Populations: Methodological Approach.
- [2025 · Europe PMC] Integrating Artificial Intelligence into Perinatal Care Pathways: A Scoping Review of Reviews of Applications, Outcomes, and Equity.
- [2026 · Europe PMC] Developing an artificial intelligence-powered question-and-answer chatbot with English-Spanish capabilities for new mothers.
- [2026 · Europe PMC] Virtual Assistants, Chatbots, and Artificial Intelligence in the Postpartum Period: Integrative Review
- [2025 · Europe PMC] Interactive Conversational Agents for Perinatal Health: A Mixed Methods Systematic Review.
- [2025 · Europe PMC] Can ChatGPT be trusted? Evaluating AI responses to oral health questions among pregnant Arabic-speaking women.
- [2025 · Europe PMC] [Systematic review of teen pregnancy prevention programs using websites and chatbotsProgramas de prevenção de gravidez na adolescência com base em sites e chatbots: revisão sistemática].
- [2025 · Europe PMC] A Rapid Scoping Review on the Use of Artificial Intelligence Applications in Women’s Health (MARIE WP1)
- [2025 · Europe PMC] Navigating vaccination in pregnancy: Qualitative study in 21 ethnically diverse pregnant women.
- [2025 · Europe PMC] Leveraging artificial intelligence in the prediction, diagnosis and treatment of depression and anxiety among perinatal women in low- and middle-income countries: a systematic review.
- [2026 · Europe PMC] Can ethical artificial intelligence aid infant and young child feeding support during conflict? A review of the experience and lessons learned from FHI 360's in Ukraine.
- [2025 · Europe PMC] Readability, quality and accuracy of generative artificial intelligence chatbots for commonly asked questions about labor epidurals: a comparison of ChatGPT and Bard.
- [2023 · Europe PMC] Adapting and Scaling a Digital Health Intervention to Improve Maternal and Child Health Among Ethnic Minority Women in Vietnam Amid the COVID-19 Context: Protocol for the dMOM Project.
- [ensaio · ClinicalTrials.gov] Comparing AI and Standard Pregnancy Chatbots

**Previsão de surtos de dengue com dados climáticos** — conceitos exigidos: outbreak, climate, dengue

- [2026 · Europe PMC] Using artificial intelligence in vector control: A new path for public health.
- [2026 · Europe PMC] District-Level Dengue Early Warning Prediction System in Bangladesh Using Hybrid Explainable AI and Bayesian Deep Learning.
- [2026 · Europe PMC] Climate-driven Spatiotemporal Dynamics of Dengue Transmission in Southern Brazil: Integrating Entomological Surveillance and Random Forest Prediction
- [2025 · Europe PMC] Reflections on explainable artificial intelligence for predicting dengue outbreaks in Bangladesh.
- [2026 · Europe PMC] Artificial intelligence models for dengue outbreak prediction in Ho Chi Minh City, Vietnam under climate change.
- [2025 · Europe PMC] A Hybrid Deep Learning-Mechanistic Modeling Framework for Dengue Transmission Dynamics in Guangdong, China
- [2025 · Europe PMC] Commentary on "Explainable artificial intelligence for predicting dengue outbreaks in Bangladesh using eco-climatic triggers".
- [2026 · Europe PMC] Rethinking Dengue Preparedness in the Era of Climate Change, Urbanisation, and Digital Health: A Structured Narrative Review.
- [2025 · Europe PMC] The role of artificial intelligence for dengue prevention, control, and management: A technical narrative review.
- [2025 · Europe PMC] Explainable artificial intelligence for predicting dengue outbreaks in Bangladesh using eco-climatic triggers.
- [2024 · Europe PMC] Development of data-driven machine learning models and their potential role in predicting dengue outbreak.
- [2026 · Europe PMC] Toward an Integrated Response to Arboviral Threats in the Americas: Perspectives from the Dengue Summit of the Global Health Conference of the Americas 2025.
- [2025 · Europe PMC] The Role Artificial Intelligence for Dengue Prevention, Control, and Management: A Technical Narrative Review
- [2025 · Europe PMC] Leveraging geographic information system for dengue surveillance: a scoping review.
- [2025 · Europe PMC] The utility of artificial intelligence in the management of dengue fever: a perspective on future directions.
- [2023 · Europe PMC] Applications of artificial intelligence in predicting dengue outbreaks in the face of climate change: a case study along coastal India
- [2024 · Europe PMC] Trends and insights in dengue virus research globally: a bibliometric analysis (1995-2023).
- [2020 · Europe PMC] Dengue Outbreak Prediction Based on Artificial Neural Networking Model Using Climatic Parameters
- [2016 · Europe PMC] Analysis of significant factors for dengue fever incidence prediction.

**Detecção de quedas em idosos com sensores domiciliares** — conceitos exigidos: falls, elderly, sensors, home

- [2025 · Europe PMC] [How older people are learning through artificial intelligence-assisted health technologies : Cute seals and nervous fall sensors].
- [2024 · Europe PMC] Developing Independent Living Support for Older Adults Using Internet of Things and AI-Based Systems: Co-Design Study.
- [2022 · Europe PMC] In-Home Older Adults' Activity Pattern Monitoring Using Depth Sensors: A Review.
- [2022 · Europe PMC] [Research on Comprehensive Safety Monitoring System for Elderly Care Based on Artificial Intelligence and Information Fusion].
- [2020 · Europe PMC] Timed Up and Go and Six-Minute Walking Tests with Wearable Inertial Sensor: One Step Further for the Prediction of the Risk of Fall in Elderly Nursing Home People.
- [2022 · Europe PMC] Personalized Exercise Programs Based upon Remote Assessment of Motor Fitness: A Pilot Study among Healthy People Aged 65 Years and Older.

**Detecção de fraude em contas hospitalares** — conceitos exigidos: fraud, hospital

- [2026 · Europe PMC] Predictive Detection of Healthcare Billing Fraud Through Explainable AI and Secure Data Governance
- [2026 · Europe PMC] Artificial intelligence in health insurance fraud detection: a global and regional systematic review.
- [2024 · Europe PMC] A Deep Learning Approach for Healthcare Insurance Fraud Detection
- [2026 · Europe PMC] A Generative AI-Enhanced Sociotechnical Framework (FRAIG) for Healthcare Fraud Detection: A Systematic Review and Evidence-Based Design
- [2025 · Europe PMC] The Evolution of Automated Medical Billing With Artificial Intelligence: A Review With a Global and Saudi Perspective.
- [2026 · Europe PMC] An Explainable AI Engineering Framework for Claims-Only First-Stage Provider Audit Triage Using SHAP-Guided Hybrid Retrieval-Augmented Generation
- [2026 · Europe PMC] Salmona: A Multi-Domain Architecture for Traceable Medical Billing Review in Colombian Healthcare
- [2026 · Europe PMC] Artificial Intelligence Techniques in Blockchain-Integrated Healthcare and Financial Systems: A Systematic Review and Future Research Agenda
- [2026 · Europe PMC] Economic impact of health insurance fraud, waste, and abuse: a literature review of direct and indirect costs and system sustainability.
- [2026 · Europe PMC] The ICMJE Recommendations on AI: A critical appraisal from a healthcare communication perspective
- [2025 · Europe PMC] Intelligent Algorithms for the Detection of Suspicious Transactions in Payment Data Management Systems Based on LSTM Neural Networks.
- [2026 · Europe PMC] Advanced Polymeric Physical Unclonable Functions: From Mechanistic Design and Computer Vision to Enhanced Effect of Stimuli.
- [2024 · Europe PMC] Artificial Intelligence (AI) and Men's Health Clinic Efficiency and Clinic Billing.
- [2024 · Europe PMC] Collaborative artificial intelligence system for investigation of healthcare claims compliance.
- [2026 · Europe PMC] A Hybrid FMEA-AHP Framework for Risk Prioritization in Nontransparent Artificial Intelligence Systems.
- [2023 · Europe PMC] Artificial Intelligence Techniques for Fraud Detection
- [2026 · Europe PMC] Cybersecurity in Healthcare: A Systematic Review and Narrative Analysis.
- [2026 · Europe PMC] From Prediction to Action: A Structured Scoping Review and Framework Synthesis of Integrative AI Decision Systems
- [2026 · Europe PMC] Entering the era of photorealistic AI-generated medical images.
- [2025 · Europe PMC] Artificial Intelligence and Corruption: Opportunities and Challenges in the Health Sector.
- [2025 · Europe PMC] I have been scammed in my qualitative research.
- [2025 · Europe PMC] Industrial applications of large language models.
- [2026 · Europe PMC] Human-Agent Collaboration in Decision-Making: A Systematic Review of Agentic AI in Augmenting Human Expertise in Healthcare, Finance, and Governance
- [2025 · Europe PMC] Introducing DART: A Novel Deep Adaptive Upsampling Technique for Handling Class Imbalance
- [2025 · Europe PMC] Blockchain–Artificial Intelligence Synergy in Healthcare and Financial Systems: A Systematic Review and Future Research Agenda

**Previsão de faltas a consultas agendadas no ambulatório** — conceitos exigidos: no-show, outpatient

- [2025 · Europe PMC] Artificial intelligence machine learning-driven outpatient appointment management: A qualitative study on acceptability.
- [2024 · Europe PMC] An artificial intelligence-based model to reduce the no-show rate in outpatient clinics of an academic hospital
- [2026 · Europe PMC] Artificial intelligence-supported diabetic retinopathy screening in Tanzania: a randomised controlled trial.
- [2019 · Europe PMC] Prediction of hospital no-show appointments through artificial intelligence algorithms.
- [2023 · Europe PMC] Acceptance of a Text Messaging Vaccination Reminder and Recall System in Malaysia’s Healthcare Sector: Extending the Technology Acceptance Model
- [2018 · Europe PMC] Data Analytics and Modeling for Appointment No-show in Community Health Centers.

**Transcrição automática de consultas médicas** — conceitos exigidos: transcription

- [2026 · Europe PMC] Regulating the drafting fiction: A qualitative content analysis of official guidance and regulator documents on AI scribe adoption and use in healthcare.
- [2026 · Europe PMC] Rapid comparative evaluation of 2 ambient artificial intelligence applications in a learning health system.
- [2026 · Europe PMC] Patient Attitudes Towards Ambient Artificial Intelligence in Clinical Consultations.
- [2026 · Europe PMC] Benchmarking Speech Recognition Models for Medical Consultations in Latin American Spanish: A Comparative Evaluation with Fine-Tuning
- [2026 · Europe PMC] Artificial Intelligence-Enhanced Dictation Improves Efficiency in a Regional General Surgery Clinic: A Quasi-Experimental Pilot Study.
- [2026 · Europe PMC] Integration of AI-generated clinic letters in complex paediatric neurosurgery outpatient settings.
- [2026 · Europe PMC] Deployment of an ambient AI scribe in emergency care: A 12-month evaluation in a large Spanish hospital network.
- [2026 · Europe PMC] OpenConsult, an Open-Source Fully Local AI Scribe With Live Decision Support: Development and Formative Evaluation
- [2026 · Europe PMC] Implementation of Ambient AI Scribes in Hospitals: Lessons for Healthcare Leadership, Governance, and Change Management.
- [2026 · Europe PMC] Association of ambient artificial intelligence scribe availability with patient instruction documentation and readability in ambulatory care.
- [2026 · Europe PMC] [Requirements for artificial intelligence scribe systems for medical documentation in ophthalmology].
- [2026 · Europe PMC] Speak before the reveal: a practical method to protect clinical reasoning from artificial intelligence scribe deskilling, never-skilling, and mis-skilling.
- [2026 · Europe PMC] The MediVoice implementation journey: ambient artificial intelligence for clinical documentation.
- [2026 · Europe PMC] Impact of an Ambient AI Scribe Among Clinicians and Patients: Real-World Prospective Observational Time-Motion Study.
- [2026 · Europe PMC] Longitudinal effects of ambient artificial intelligence scribe use on documentation burden and financial productivity in primary care: a quasi-experimental study.
- [2026 · Europe PMC] Evaluation of an AI Scribe Tool in the Emergency Department: A Single-Arm Observational Study.
- [2026 · Europe PMC] Ambient artificial intelligence scribes in urology: a pilot evaluation of user experience and clinical efficiency gains.
- [2026 · Europe PMC] The Current State of Digital Scribes in Primary Care: A Scoping Review.
- [2026 · Europe PMC] Evaluating the Impact of Artificial Intelligence Scribes on Clinical Workflow and Documentation Quality: A Randomized Controlled Trial.
- [2026 · Europe PMC] Drugging the Undruggable in Oncology: Structural Computation, Machine Learning, and Generative AI for Historically Intractable Targets.
- [2026 · Europe PMC] Implementation and early outcomes of AI-powered ambient documentation in pediatric otolaryngology practice.
- [2025 · Europe PMC] Clinical Implementation of Artificial Intelligence Scribes in Health Care: A Systematic Review.
- [2026 · Europe PMC] Accelerating ambient AI scribe enterprise-scale deployment: Cleveland Clinic's novel approach to health system-industry partnership.
- [2026 · Europe PMC] Digital Scribes in Dentistry: Opportunities, Risks and Practical Considerations.
- [2026 · Europe PMC] Ambient AI for clinical documentation in dentistry: opportunities, challenges, and future directions.
- [ensaio · ClinicalTrials.gov] AI Ambient Scribe in Psychiatry
- [ensaio · ClinicalTrials.gov] Effectiveness of an AI Scribe Compared to Routine Templates for Clinical Documentation in Orthopedic Consultations
- [ensaio · ClinicalTrials.gov] Ambient Scribe in General Practice: a Multi-perspective Before-after Longitudinal Mixed-methods Study
- [ensaio · ClinicalTrials.gov] Voice Assistant for Outpatient Neurology Visits

**Otimização de escalas de enfermagem** — conceitos exigidos: nurse staffing

- [2026 · Europe PMC] How to implement AI-based rostering to ease the administrative burden on nurse managers.
- [2026 · Europe PMC] Effect of artificial intelligence on nursing documentation and patient safety.
- [2026 · Europe PMC] The Role of Machine Learning and Artificial Intelligence in Enhancing Critical Care Nursing Practice: A Scoping Review.
- [2026 · Europe PMC] Artificial intelligence-based nurse scheduling in healthcare: A scoping review of functional features and empirical outcomes.
- [2026 · Europe PMC] Machine Learning Model for Predicting Operative Duration in Transsphenoidal Neuroendoscopic Pituitary Adenomectomy
- [2026 · Europe PMC] Nurse academics' experiences and perceptions of artificial intelligence in education, research, clinical practice and nursing management: a qualitative descriptive study
- [2027 · Europe PMC] Distributed Agency, Located Answerability: Nurses as Moral Crumple Zones in Artificial Intelligence-Mediated Fundamental Care.
- [2026 · Europe PMC] Intelligent technologies in operating room nursing: A bibliometric analysis of research.
- [2026 · Europe PMC] Quantitative Insights From Nursing Workload Measurement: An Artificial Intelligence-Driven Approach.
- [2026 · Europe PMC] The re-Humanization Gap: Ambient Artificial Intelligence Scribes, Nursing Documentation, and the Future of Relational Care.
- [2026 · Europe PMC] Advancing Nursing Cognitive Capacity Through Generative AI and Immersive VR as a Structural Intervention for Burnout and Administrative Burden.
- [2026 · Europe PMC] Artificial intelligence-enabled workflows in nursing and their impact on workload, emotional well-being, and workforce sustainability: A systematic review.
- [2026 · Europe PMC] Cognitive Health and Dementia Care as Nursing Well-Being Policy: Data Linkage, Artificial Intelligence and Illustrative Insights from Japan.
- [2026 · Europe PMC] Harnessing Clinical Data Streams for Nursing Workload Prediction Using Artificial Intelligence.
- [2026 · Europe PMC] Use of Artificial Intelligence in Electronic Health Records With Nursing Data Across Multiple Care Settings: A Scoping Review.
- [2026 · Europe PMC] Application of artificial intelligence to electronic health record data in long-term care facilities: a scoping review.
- [2026 · Europe PMC] Artificial Intelligence Literacy and Subjective Workload Among Clinical Nurses: A Cross-Sectional Study
- [2026 · Europe PMC] Innovative Ways to Use Artificial Intelligence in Nursing Education.
- [2026 · Europe PMC] Caring Without the Body: Semantic Displacement From Embodied Nursing to Artificial Intelligence.
- [2026 · Europe PMC] The Role of Artificial Intelligence in Enhancing Quality of Care in Nursing Homes: A Rapid Review.
- [2027 · Europe PMC] Cognitive Offload Visibility: A design principle for instructional design and assessment in AI-mediated nursing education.
- [2026 · Europe PMC] Views of Pediatric Nurses on the Use of Artificial Intelligence-Supported Social Robots in Pediatric Clinics: A Qualitative Study.
- [2026 · Europe PMC] Significance of Automation in Nursing Workflows.
- [2026 · Europe PMC] Nurses' Experiences With the Use of Artificial Intelligence-Supported Decision-Making Systems and Their Ethical Dimensions: A Qualitative Study.
- [ensaio · ClinicalTrials.gov] The Effectiveness of Bowel Preparation in Colonoscopy Patients Using Artificial Intelligence-assisted Nursing Education

**Previsão de ocupação de leitos hospitalares** — conceitos exigidos: beds/occupancy

- [2026 · Europe PMC] Data-driven decision support in hospital resource planning: an artificial intelligence-based model proposal for emergency department demand.
- [2026 · Europe PMC] Cyber-Physical Orchestration of Emergency Department Services Through a Bidirectional Digital Twin and a Deep Reinforcement Learning Agent: Architectural Design, In SilicoValidation, and Critical Analysis of Performance Under Demand Stress
- [2026 · Europe PMC] Explainable Machine Learning for Predicting Hospital Admission at Emergency Department Triage: Retrospective Cohort Study.
- [2026 · Europe PMC] Artificial Intelligence and Machine Learning for Emergency Department Overcrowding: A Systematic Review with Large Language Model-Assisted Screening.
- [2026 · Europe PMC] Explainable artificial intelligence to assess hospital financial performance during the COVID-19 pandemic through operating margin metric.
- [2026 · Europe PMC] [Digital Empowerment in Hospital-at-Home Care: A Systematic Review and Conceptual Framework Development].
- [2026 · Europe PMC] Artificial Intelligence Length-of-Stay Forecasting and Pediatric Surgical Capacity.
- [2026 · Europe PMC] Machine Learning Versus Traditional Statistical Models for Emergency Department Volume Forecasting.
- [2025 · Europe PMC] Impact of artificial intelligence on hospital admission prediction and flow optimization in health services: a systematic review.
- [2026 · Europe PMC] Trustworthy AI models to predict prolonged hospital length-of-stay in orthopedic surgery.
- [2026 · Europe PMC] A randomized controlled trial of artificial intelligence-based analytics for clinical deterioration.
- [2025 · Europe PMC] An Artificial Intelligence-Based Framework for Predicting Emergency Department Overcrowding: Development and Evaluation Study.
- [2026 · Europe PMC] Artificial Intelligence in Demand and Capacity Modelling of Healthcare Systems.
- [2026 · Europe PMC] Real-time prediction of emergency department admissions using an AI model and its integration into hospital bed-planning.
- [2026 · Europe PMC] Artificial Intelligence-Driven Cost Savings from Emergency Department Chest Pain Patient Evaluation: A Monte Carlo Simulation.
- [2026 · Europe PMC] Artificial Intelligence for Predicting Length of Stay for General Surgery Patients: A Systematic Review.
- [2026 · Europe PMC] Ardent Health: An AI-Enabled Virtual Care Model, from Pilot to Production.
- [2026 · Europe PMC] Machine learning prediction of postoperative pulmonary embolism: a multicenter external validation study highlighting inflammatory response and intraoperative hemodynamics.
- [2026 · Europe PMC] Optimized explainable AI and digital twin for patient flow improvement in ICU during respiratory epidemics.
- [2026 · Europe PMC] Digital divide in clinical and operational artificial intelligence adoption and implementation stages: US hospital diffusion patterns and AI deserts.
- [2026 · Europe PMC] Smartphone-based Non-Invasive Classification of Anemia Severity using Deep Learning: A Cross-Sectional Study in Rural India
- [2026 · Europe PMC] From Raw Hospital Records to an AI-Ready Surveillance Dataset: A FAIR-Compliant Data Pipeline for Healthcare-Associated Infection Research in a Chinese District Hospital.
- [2026 · Europe PMC] Individualized Prediction of Radiation Pneumonitis Using RP-GAN: Leveraging Global Lung Features and Explainable Artificial Intelligence.
- [2022 · Europe PMC] Imbalanced prediction of emergency department admission using natural language processing and deep neural network.
- [2026 · Europe PMC] Investigating the Implementation and Impact of AI-Assisted Fall Prevention in Hospitals: Protocol for a Multicenter, Multimethod Observational Study in Sweden (SAFE).

### Casos críticos novos do Duet — antes/depois

| Tema | Antes: mantidos (ensaios), faixa, classe | Depois: consulta EN, mantidos (ensaios)/bruto, faixa, classe | Avisos/falhas depois | Leitura |
|---|---|---|---|---|
| Detecção de retinopatia da prematuridade | 14 (2); Incubação 46; FORA | `detection retinopathy of prematurity`; 23 (2) / 24 art., 4 ens.; Potencial moderado 53 (ev 34, mat 71); **limpo** | — | maioria retinopatia da prematuridade, 0 diabética (antes 14 diabética, 0 prematuridade) |
| Previsão de hipoglicemia em pacientes com diabetes tipo 1 | 14 (5); Incubação 47; FORA | `prediction hypoglycemia patients type 1 diabetes`; 14 (2) / 24 art., 10 ens.; Incubação 41 (ev 28, mat 54); **parcial** | — | 2/14 hypoglycemia no título, 8/14 diabetes tipo 1, 6/14 glucose/pâncreas artificial (antes 0/14 hipoglicemia, diabetes em geral); consulta com 'type 1' |
| Previsão de glosas de operadoras de saúde | 4 (0); Incubação 21; FORA | `prediction health insurance claim denials`; 4 (0) / 28 art., 0 ens.; Incubação 21 (ev 18, mat 23); **limpo** | OpenAlex (HTTP 429); Semantic Scholar (HTTP 429 — fonte limitada nesta sessão (sem novas tentativas por alguns minutos)) | 4/4 claims/denials/prior authorization, 2 de predição de glosas (antes mistura sem relação); 429 no fallback |

Títulos mantidos depois:


**Detecção de retinopatia da prematuridade** — conceitos exigidos: prematurity, retinopathy

- [2026 · Europe PMC] [Applications and advances in artificial intelligence-assisted clinical management of retinopathy of prematurity].
- [2026 · Europe PMC] Deep Learning Algorithms for the Diagnosis and Staging of Retinopathy of Prematurity: A Systematic Review and Meta-Analysis.
- [2026 · Europe PMC] Healthcare analytics perspectives on artificial intelligence-based retinopathy of prematurity screening: a bibliometric mapping study.
- [2026 · Europe PMC] Artificial intelligence in ischemic retinopathy: from diagnostic and predictive performance to clinical translation.
- [2026 · Europe PMC] Multimodal artificial intelligence in retinopathy of prematurity: A comprehensive narrative review.
- [2026 · Europe PMC] Research on the construction of an AI diagnostic model for plus disease of retinopathy of prematurity based on cross-center fusion datasets.
- [2026 · Europe PMC] Telemedicine in Retinopathy of Prematurity: A Review of Current Evidence and Clinical Outcomes.
- [2026 · Europe PMC] External validation of an artificial intelligence-based model for retinopathy of prematurity screening using Phoenix ICON retinal images.
- [2025 · Europe PMC] Deep learning-based prediction of cardiopulmonary disease in retinal images of premature infants
- [2026 · Europe PMC] Optimizing Field-of-View for Type-1 Retinopathy of Prematurity via Multiple Instance Learning.
- [2026 · Europe PMC] Cost-effectiveness of community-based artificial intelligence screening for retinopathy of prematurity.
- [2026 · Europe PMC] A Review of Machine Learning Approaches to Eye Disease Detection: Current Trends, Challenges and Future Directions.
- [2026 · Europe PMC] Characterization of vascular tortuosity throughout the murine oxygen-induced retinopathy model of ischemic retinopathy.
- [2025 · Europe PMC] Application of Artificial Intelligence in Retinopathy of Prematurity From 2010 to 2023: A Bibliometric Analysis.
- [2026 · Europe PMC] Inter-observer variability is unlikely to explain regional differences in retinopathy of prematurity in Norway.
- [2026 · Europe PMC] Artificial Intelligence in Neonatal Care: The Breadth of Promise, the Depth of Challenge-An Overview.
- [2026 · Europe PMC] Perspectives on screening in retinopathy of prematurity: new algorithms and AI tools.
- [2026 · Europe PMC] Application of a Quantitative Vascular Severity Score in Retinopathy of Prematurity in the United States and India: New Insights Into Disease Epidemiology and Pathophysiology.
- [2025 · Europe PMC] Review of Retinopathy of Prematurity Management in the Anti-VEGF Era: Evolving Global Paradigms, Persistent Challenges and Our AI-Assisted Future.
- [2026 · Europe PMC] Emerging Applications of Artificial Intelligence in Pediatric Care.
- [2026 · Europe PMC] Teleophthalmology for Retinal Disease Screening and Referral in Low- and Middle-Income Countries: A Case Overview of India.
- [2025 · Europe PMC] Artificial intelligence-based algorithms for the diagnosis of retinopathy of prematurity.
- [2026 · Europe PMC] Retinopathy of prematurity training and education: A systematic review.
- [ensaio · ClinicalTrials.gov] Clinical and Genetic Analysis of ROP
- [ensaio · ClinicalTrials.gov] Analyzing Retinal Microanatomy in Retinopathy of Prematurity to Improve Care

**Previsão de hipoglicemia em pacientes com diabetes tipo 1** — conceitos exigidos: type 1 diabetes, hypoglycemia

- [2026 · Europe PMC] Technology-integrated carbohydrate strategies to prevent exercise-induced hypoglycemia in type 1 diabetes: from continuous glucose monitoring and automated insulin delivery to artificial intelligence-driven decision support: a narrative review.
- [2026 · Europe PMC] Design and Simulation of an AI-Powered Artificial Pancreas System With Personalized Glucose Sensing and Insulin Delivery.
- [2026 · Europe PMC] Recent Advances in Modeling and Prediction of Blood Glucose in Type 1 Diabetes.
- [2026 · Europe PMC] Roadmap to Fully Closing the Loop to Optimize Health in Type 1 Diabetes.
- [2026 · Europe PMC] Patient-specific deep offline artificial pancreas for blood glucose regulation in type 1 diabetes.
- [2026 · Europe PMC] Artificial Intelligence for Glucose Prediction and Glycemic Management in Diabetes: A Systematic Review of Predictive Performance and Clinical Outcomes.
- [2025 · Europe PMC] Event-triggered smart dual hormone artificial pancreas for patient-specific drug delivery.
- [2026 · Europe PMC] DAGs and GRaSP Causal Inference Algorithms Combined and Applied to the Calculation of Insulin Bolus in Patients with Type 1 Diabetes.
- [2025 · Europe PMC] Beyond the Trend Arrow: Potential Value of Artificial Intelligence-Supported Glucose Predictions for People with Type 1 Diabetes Using Continuous Glucose Monitoring Systems.
- [2026 · Europe PMC] Real-World Glycemic Outcomes of Open-Source Automated Insulin Delivery During 12 Months Among People With Type 1 Diabetes Across Age Groups.
- [2026 · Europe PMC] Enhancing Nocturnal Hypoglycemia Prediction Through Ensemble Feature Selection and Synthetic Data Augmentation
- [2026 · Europe PMC] Clinical characteristics, glycemic control & quality of life of patients using Android Artificial Pancreas System (AAPS) in Brazil.
- [2026 · Europe PMC] Diabetes technology: an update.
- [2026 · Europe PMC] Metabolic and vascular outcomes after transition to the MiniMed 780G system in adults ≥65 years with type 1 diabetes: a randomised, single-centre study.
- [ensaio · ClinicalTrials.gov] DiaBuddy: AI-Enabled Digital Self-Management for Youth With Type 1 Diabetes
- [ensaio · ClinicalTrials.gov] DailyDose Smart Snack Study for T1D on MDI

**Previsão de glosas de operadoras de saúde** — conceitos exigidos: health insurance, billing/accounts, denials

- [2026 · Europe PMC] AI cannot fix a broken claims paradigm.
- [2026 · Europe PMC] Medicare advantage becoming a disadvantage with use of artificial intelligence in prior authorization review.
- [2026 · PubMed] A machine learning framework for predicting healthcare insurance claim denials.
- [2023 · Crossref] Explainable Gradient Boosting Model for Predicting Health Insurance Claim Denials Using Documentation Completeness, Procedure Codes, Diagnosis-Code Consistency, Payer Rules, and Prior Authorization History

### Conjunto de reserva (12) — antes/depois

| Tema | Antes: mantidos (ensaios), faixa, classe | Depois: consulta EN, mantidos (ensaios)/bruto, faixa, classe | Avisos/falhas depois | Leitura |
|---|---|---|---|---|
| Detecção de câncer de próstata clinicamente significativo na ressonância magnética | 5 (4); Incubação 41; parcial | `detection prostate cancer significant magnetic resonance imaging`; 25 (8) / 25 art., 10 ens.; Potencial moderado 56 (ev 26, mat 85); **parcial** | — | 24/25 próstata, 11/25 RM, mas só 1/25 'significant' no título — recorte segue diluído no título (antes 'significativo' sem tradução; agora traduz e entra na consulta) |
| Diagnóstico de pneumonia em crianças na radiografia de tórax | 7 (0); Incubação 24; parcial | `diagnosis pneumonia children chest radiograph`; 24 (0) / 24 art., 0 ens.; Potencial moderado 48 (ev 34, mat 61); **parcial** | — | 14/24 pediátrico/criança no título (antes 4/7) |
| Predição de mortalidade em pacientes com insuficiência cardíaca aguda | 13 (0); Incubação 31; parcial | `prediction mortality patients heart failure acute`; 23 (1) / 24 art., 10 ens.; Incubação 47 (ev 26, mat 67); **parcial** | — | 10/23 'acute' no título (antes 8/13); resto IC/mortalidade |
| Previsão de cancelamento de cirurgias eletivas | 5 (0); Incubação 22; FORA | `prediction cancellation elective surgeries`; 3 (0) / 3 art., 2 ens.; Incubação 19 (ev 18, mat 20); **FORA** | — | 3 mantidos sem hotel/voo (antes hotel e voo), mas 0/3 cancelamento no título: centro cirúrgico/alocação de leitos/neurocirurgia — recorte ainda não capturado |
| Extração de diagnósticos de evoluções clínicas em texto livre | 24 (0); Incubação 37; FORA | `diagnoses clinical text`; 3 (0) / 25 art., 10 ens.; Incubação 20 (ev 18, mat 22); **FORA** | termo central perdido: Extração, evoluções, livre | só 3 mantidos (antes 24 genéricos com Crossref 1992), mas 0/3 extração/texto no título; avisos Extração/evoluções/livre persistem — glossário ainda não cobre |
| Detecção de fibrilação atrial em eletrocardiograma | 17 (3); Potencial moderado 64; FORA | `detection atrial fibrillation electrocardiogram`; 24 (9) / 24 art., 10 ens.; Potencial moderado 63 (ev 41, mat 84); **parcial** | — | 10/24 atrial fibrillation e 20/24 ECG no título (antes 0/17 FA, ECG genérico com 64) |
| Segmentação de tumores cerebrais na ressonância magnética | 8 (2); Incubação 30; parcial | `segmentation tumors cerebral magnetic resonance imaging`; 24 (4) / 25 art., 10 ens.; Potencial moderado 61 (ev 41, mat 80); **parcial** | — | 20/24 cérebro e 19/24 tumor no título, mas só 6/24 segmentação (antes demência/Alzheimer na lista) |
| Detecção de hanseníase em imagens de lesões de pele | 23 (0); Potencial moderado 49; FORA | `detection leprosy imaging skin lesions`; 3 (0) / 4 art., 1 ens.; Incubação 19 (ev 18, mat 19); **limpo** | — | 3/3 leprosy no título (antes 0/23, melanoma com 49); sem selo porque são 3 e o limiar é menos de 3 |
| Classificação de úlceras de pé diabético em fotos | 12 (0); Incubação 36; limpo | `classification ulcers diabetic foot photos`; 22 (9) / 23 art., 9 ens.; Potencial moderado 54 (ev 26, mat 82); **limpo** | — | 19/22 pé diabético/úlcera no título |
| Classificação de dor lombar crônica por voz | 4 (1); Incubação 22; FORA | `classification chronic low back pain voice`; 2 (0) / 27 art., 2 ens.; Incubação 18 (ev 18, mat 18); **parcial** | OpenAlex (HTTP 429); Semantic Scholar (HTTP 429 — fonte limitada nesta sessão (sem novas tentativas por alguns minutos)); SELO evidência escassa | 2 pertinentes, 1 direto (voz em dor lombar crônica) → selo de evidência escassa, como o esperado (antes ficha genérica de dor/voz); consulta com 'low back pain' (antes 'lombar' sumia sem aviso); 429 no fallback |
| Rastreamento de câncer colorretal em adultos jovens | 14 (0); Incubação 32; parcial | `screening colorectal cancer adults young`; 8 (2) / 33 art., 2 ens.; Incubação 27 (ev 18, mat 36); **parcial** | OpenAlex (HTTP 429); Semantic Scholar (HTTP 429 — fonte limitada nesta sessão (sem novas tentativas por alguns minutos)) | 3/8 jovem/early-onset no título (antes 0/14); 429 no fallback |
| Predição de acidente vascular cerebral em pacientes com fibrilação atrial | 14 (3); Incubação 38; parcial | `prediction stroke patients atrial fibrillation`; 23 (3) / 25 art., 10 ens.; Potencial moderado 51 (ev 26, mat 75); **parcial** | — | 17/23 atrial fibrillation no título (antes 1/14) |

Títulos mantidos depois:


**Detecção de câncer de próstata clinicamente significativo na ressonância magnética** — conceitos exigidos: prostate cancer, magnetic resonance

- [2026 · Europe PMC] Next-generation imaging in prostate cancer.
- [2026 · Europe PMC] Prostate MRI and Artificial Intelligence in Biopsy-Sparing Diagnostic Pathways: A Critical Narrative Review.
- [2026 · Europe PMC] Artificial Intelligence in the Multidisciplinary Tumor Board for Prostate Cancer: A Narrative Review.
- [2026 · Europe PMC] An Explainable and Uncertainty Aware Hybrid Deep Learning Framework for Prostate MRI Image Classification
- [2026 · Europe PMC] Artificial Intelligence for Predicting Lymph Node Metastasis in Prostate Cancer: An evidence-based analysis of Machine Learning and Deep Learning Using CT and MRI
- [2026 · Europe PMC] Global trends and hotspots of machine learning in the diagnosis of prostate cancer: a bibliometric analysis from 1997 to 2024
- [2026 · Europe PMC] Artificial intelligence in urological malignancy diagnosis and prognosis: current status and future prospects.
- [2026 · Europe PMC] Clinical-imaging fusion model for risk assessment of clinically significant prostate cancer.
- [2026 · Europe PMC] Multimodal artificial intelligence in prostate cancer: integrating multiparametric MRI with clinicopathological, molecular, and functional imaging data.
- [2026 · Europe PMC] Deep learning reconstruction in prostate MRI: technical principles, clinical applications, and future directions.
- [2026 · Europe PMC] Analysing DCE-MRI scans using hybrid techniques for early detection of prostate cancer based on fusion features of handcrafted and deep learning features.
- [2026 · Europe PMC] Artificial intelligence in prostate cancer imaging: A mini-review of current applications and future directions.
- [2026 · Europe PMC] Application and prospect of artificial intelligence in diagnostic imaging of prostate cancer.
- [2026 · Europe PMC] Magnetic Resonance Imaging-Based Artificial Intelligence in Predicting Prostate Cancer Biochemical Recurrence: Systematic Review and Meta-Analysis.
- [2026 · Europe PMC] Artificial intelligence in the early diagnosis of prostate cancer: from multimodal imaging to liquid biopsy.
- [2026 · Europe PMC] Contemporary Preoperative Detection of Extraprostatic Extension in Prostate Cancer.
- [2026 · Europe PMC] Artificial Intelligence in Screening and Early Detection of Prostate Cancer.
- [2026 · Europe PMC] Precision Diagnostics in Prostate Cancer: Integrating Biomarkers, Imaging, Genomics, and Artificial Intelligence in Contemporary United States Practice.
- [2026 · Europe PMC] Multimodal Artificial Intelligence Model Integrating Multiparametric MRI Features and PSA for Differentiating Benign and Malignant Prostate Nodules
- [2025 · Europe PMC] AI-based detection of MRI-invisible prostate cancer with nnU-Net.
- [2026 · Europe PMC] From Detection to Surveillance: The Evolving Role of Micro-Ultrasound in Prostate Cancer.
- [2026 · Europe PMC] Use of Artificial Intelligence in prostate MRI: A rapid scoping review highlighting limited evidence in screening context.
- [2026 · Europe PMC] Current status and future directions of AI in prostate cancer detection on MRI: a special report from the ESUR prostate MRI working group authors.
- [2026 · Europe PMC] Biomarkers for Precision Prognosis in Prostate Cancer: Imaging, Molecular, and Integrated Approaches.
- [2026 · Europe PMC] Machine learning using T2-weighted radiomics for International Society of Urological Pathology (ISUP) classification in prostate cancer.
- [ensaio · ClinicalTrials.gov] The Development and Validation of MRI-AI-based Predictive Models for csPCa
- [ensaio · ClinicalTrials.gov] AI Algorithm-Informed Biopsy for Prostate Cancer Detection With Indeterminate and Low-Risk Prostate MRI Lesions
- [ensaio · ClinicalTrials.gov] Investigation of Impact of AI on Prostate Cancer Workflow
- [ensaio · ClinicalTrials.gov] Development of Artificial Intelligence Models for Segmentation and Characterization of Prostate Cancer: a Single-center Retrospective Observational Study.
- [ensaio · ClinicalTrials.gov] PROVIZ - a Machine Learning Software, to Support Targeting of Prostate Biopsies on MR Images in Biopsy-naive Patients
- [ensaio · ClinicalTrials.gov] Integrating Quantitative MRI and Artificial Intelligence to Improve Prostate Cancer Classification
- [ensaio · ClinicalTrials.gov] Automatic Detection in MRI of Prostate Cancer: DAICAP
- [ensaio · ClinicalTrials.gov] European Multicenter Validation of PCaVision: A Head-to-Head Diagnostic Accuracy Study Comparing Multiparametric Transrectal Ultrasound to MRI for Clinically Significant Prostate Cancer Detection

**Diagnóstico de pneumonia em crianças na radiografia de tórax** — conceitos exigidos: radiograph, pneumonia, children, chest

- [2026 · Europe PMC] Artificial intelligence for pneumonia diagnosis: a systematic review of multimodal learning, fusion strategies, and explainability.
- [2026 · Europe PMC] Offline, explainable chest radiograph decision support for resource-limited clinics: development and benchmark evaluation of ŞYPA
- [2026 · Europe PMC] Artificial intelligence in paediatric chest imaging: applications, challenges, and future directions.
- [2026 · Europe PMC] Interpretable machine learning via symbolic classification of radiomic texture and morphological features for pediatric pneumonia detection from chest X-rays.
- [2026 · Europe PMC] AI-Based Denoising for Simulated Dose Reduction in Pediatric Chest Radiography: A Prospective Multicenter Evaluation of Image Quality and Diagnostic Performance.
- [2025 · Europe PMC] Capsule Neural Networks with Bayesian Optimization for Pediatric Pneumonia Detection from Chest X-Ray Images.
- [2026 · Europe PMC] Prediction of severe pediatric community-acquired pneumonia using multimodal fusion of chest radiographs and clinical data.
- [2026 · Europe PMC] Early Changes in AI-Derived Chest Radiograph Scores and Clinical Course in Pediatric Mycoplasma pneumoniae Pneumonia.
- [2025 · Europe PMC] Lung ultrasound and community-acquired pneumonia: from complementary tool to clinical game-changer.
- [2025 · Europe PMC] A hybrid dense convolutional network and fuzzy inference system for pneumonia diagnosis with dynamic symptom tracking.
- [2025 · Europe PMC] Explainable artificial intelligence for pneumonia classification: Clinical insights into deformable prototypical part network in pediatric chest x-ray images.
- [2025 · Europe PMC] Multimodal-based auxiliary diagnosis for pediatric community acquired pneumonia.
- [2025 · Europe PMC] Detection of pneumonia in children through chest radiographs using artificial intelligence in a low-resource setting: A pilot study.
- [2022 · Europe PMC] Neural architecture search for pneumonia diagnosis from chest X-rays.
- [2026 · Europe PMC] The rise of artificial intelligence in respiratory primary care and pulmonology: a scoping review.
- [2024 · Europe PMC] Efficacy of lightweight Vision Transformers in diagnosis of pneumonia
- [2024 · Europe PMC] Transformative Approach for Prediction of Lung Disease Using Lung X-ray Images
- [2023 · Europe PMC] Testing the performance, adequacy, and applicability of an artificial intelligence model for pediatric pneumonia diagnosis.
- [2023 · Europe PMC] A machine learning approach on chest X-rays for pediatric pneumonia detection.
- [2025 · Europe PMC] Diagnostic performance of chest radiography for pediatric tuberculosis across high- and low-burden settings.
- [2022 · Europe PMC] The Use of Chest Radiographs and Machine Learning Model for the Rapid Detection of Pneumonitis in Pediatric.
- [2020 · Europe PMC] Diagnosis of common pulmonary diseases in children by X-ray images and deep learning.
- [2023 · Europe PMC] Performance and Usability of Code-Free Deep Learning for Chest Radiograph Classification, Object Detection, and Segmentation.
- [2024 · Europe PMC] Clinical applications of artificial intelligence in identification and management of bacterial infection: Systematic review and meta-analysis.

**Predição de mortalidade em pacientes com insuficiência cardíaca aguda** — conceitos exigidos: mortality, heart, failure, acute

- [2026 · Europe PMC] Prediction of New Onset Atrial Fibrillation in Patients with Acute Myocardial Infarction Using Artificial Intelligence and Machine Learning Algorithms
- [2026 · Europe PMC] Multicenter machine learning model for assessing the impact of malignancy on in-hospital mortality in heart failure patients: a clinical decision support system with interpretable artificial intelligence.
- [2026 · Europe PMC] Revolutionizing non-traumatic acute care: a review of the role of artificial intelligence and machine learning in triaging and diagnosis.
- [2026 · Europe PMC] The role of biomarkers across the care continuum in acute heart failure.
- [2026 · Europe PMC] Clinical outcome implications of novel auscultation device of artificial intelligence (NAVI-HF) in predischarge acute heart failure patients.
- [2026 · Europe PMC] MicroRNAs in Heart Failure Pathogenesis and Progression: Mechanistic Control, Biomarker Potential, and Translational Perspectives.
- [2025 · Europe PMC] The Prognostic Performance of Artificial Intelligence and Machine Learning Models for Mortality Prediction in Intensive Care Units: A Systematic Review.
- [2026 · Europe PMC] Artificial Intelligence-Enabled Detection and Management of Physiological Instability in Heart Failure: Results of the Randomized LINK-HF2 Trial.
- [2026 · Europe PMC] Systems of Care in Cardiogenic Shock: Team-Based Management, Shock Networks, and Post Discharge Pathways.
- [2025 · Europe PMC] Interpretable artificial intelligence model for predicting heart failure severity after acute myocardial infarction.
- [2026 · Europe PMC] Digital biomarkers in cardiovascular medicine: a scientific statement of the ESC Working Group on e-Cardiology, the ESC Working Group on Cardiovascular Pharmacotherapy, the European Heart Rhythm Association (EHRA) of the ESC, the Association for Acute Cardiovascular Care (ACVC) of the ESC, the Heart Failure Association (HFA) of the ESC, the European Association of Preventive Cardiology (EAPC) of the ESC, the European Association of Cardiovascular Imaging (EACVI) of the ESC, in collaboration with the Digital Cardiology and Artificial Intelligence Committee of the ESC, and the ESC Regulatory Affairs Committee.
- [2026 · Europe PMC] Choosing Cardiovascular Assessment and Risk-Prediction Tools Across the Care Pathway: A Clinician-Oriented Review.
- [2026 · Europe PMC] Wearable Devices in Cardiovascular Care: A Narrative Review of the Transition Toward Predictive, Preventive, Personalized, and Participatory Medicine.
- [2026 · Europe PMC] Will Dynamic Evaluation of Cardiogenic Shock Using Machine Learning Models Lead to Improved Survival?
- [2025 · Europe PMC] Prognostic Models in Heart Failure: Hope or Hype?
- [2026 · Europe PMC] Cardiogenic Shock: Clinical Management, Outcomes and Future Directions.
- [2026 · Europe PMC] Closing Europe's Cardiovascular Implementation Gap: A Critical Review of the Safe Hearts Plan and the Cyprus Test Case.
- [2025 · Europe PMC] Prognostic Markers of Adverse Outcomes in Acute Heart Failure: Use of Machine Learning and Network Analysis with Real Clinical Data.
- [2025 · Europe PMC] No-Reflow During Coronary Interventions: A Narrative Review.
- [2024 · Europe PMC] Predictive Analytics in Cardiothoracic Care: Enhancing Outcomes with the Healthcare Enabled by Artificial Intelligence in Real Time (HEART) Project.
- [2025 · Europe PMC] Prediction of 90 day mortality in elderly patients with acute HF from e-health records using artificial intelligence.
- [2024 · Europe PMC] Artificial Intelligence-Based Electrocardiographic Biomarker for Outcome Prediction in Patients With Acute Heart Failure: Prospective Cohort Study.
- [2026 · Europe PMC] Echocardiography-Based, Artificial Intelligence-Enabled Electrocardiography (AI-ECG) for Diastolic Hemodynamics Phenotyping in Acute Heart Failure (AHF)
- [ensaio · ClinicalTrials.gov] AI-ECG for One-Year Mortality Risk Prediction

**Previsão de cancelamento de cirurgias eletivas** — conceitos exigidos: cancellation, elective, surgeries

- [2026 · Europe PMC] Early-career training in neurosurgery post-COVID: simulation, mentorship, and minimal case-volume concerns.
- [2026 · Europe PMC] Beyond block time: a head-to-head comparison of reinforcement learning, genetic algorithms, and predict-then-optimize scheduling for operating room workflow using discrete-event simulation.
- [2018 · Europe PMC] A Hospital Bed Allocation Hybrid Model Based on Situation Awareness.

**Extração de diagnósticos de evoluções clínicas em texto livre** — conceitos exigidos: diagnoses

- [2026 · Europe PMC] Potential clinical utility of a KDIGO 2021-based clinical decision support system for glomerular diseases: a retrospective two-center pilot study.
- [2026 · Europe PMC] Clinical pathway data engineering framework (CPDEF): a reproducible methodology for constructing machine learning-ready case-mix datasets from hospital information systems.
- [2026 · Europe PMC] Artificial Intelligence Guided Navigation of High-Risk Incidental Findings on Imaging Studies Leads to Cancer Diagnoses.

**Detecção de fibrilação atrial em eletrocardiograma** — conceitos exigidos: atrial fibrillation, electrocardiogram

- [2026 · Europe PMC] AI-Enhanced ECG Intelligence: Optimized Deep Learning Pipelines for Early and Reliable Detection of Cardiac Disorders
- [2026 · Europe PMC] Compact neural network algorithm for electrocardiogram classification.
- [2026 · Europe PMC] A multicenter randomized controlled study to evaluate the efficacy of an artificial intelligence-based electrocardiography for the detection of atrial fibrillation in patients with suspected symptoms (DEEP-AF).
- [2026 · Europe PMC] Cross-domain transfer learning strategy enhances interpretability of deep learning model explanations.
- [2026 · Europe PMC] A Review of the Integration of Artificial Intelligence in Cardiac Electrophysiology.
- [2025 · Europe PMC] Artificial Intelligence in the Diagnosis and Management of Atrial Fibrillation.
- [2026 · Europe PMC] Artificial intelligence in electrocardiogram interpretation for cardiovascular diagnosis and risk prediction: a systematic review of evidence through May 2026.
- [2026 · Europe PMC] AI-ECG Risk Stratification for Atrial Fibrillation: Real-World Performance and Explainability.
- [2025 · Europe PMC] Systematic Review of Artificial Intelligence and Electrocardiography for Cardiovascular Disease Diagnosis.
- [2026 · Europe PMC] State-of-the-Art Review: Artificial Intelligence for Electrocardiography in Arrhythmia Care, Electrophysiology, and General Cardiology: Current Status and Perspectives.
- [2026 · Europe PMC] Artificial Intelligence-Derived Electrocardiographic Age Enhances Stroke Risk Stratification in Patients With Atrial Fibrillation With a CHA2DS2-VA Score of 1.
- [2026 · Europe PMC] Can atrial fibrillation ablation outcomes be properly predicted with electrocardiography and artificial intelligence?
- [2026 · Europe PMC] The Electrocardiogram as a Preventive Biomarker: From Conventional Risk Markers to Actionable Artificial Intelligence - A Narrative Review.
- [2026 · Europe PMC] A Dataset and Benchmarks for Atrial Fibrillation Detection from Electrocardiograms of Intensive Care Unit Patients.
- [2026 · Europe PMC] Systematic Review on Predictive Utility of Electrocardiographic Correlates for Cardiovascular Disease
- [2026 · Europe PMC] Evaluation of diagnostic performance and quantitative physiologic saliency alignment of time-series foundation models for electrocardiogram.
- [2025 · Europe PMC] Predicting the spontaneous cardioversion of atrial fibrillation using artificial intelligence-enabled electrocardiography.
- [2026 · Europe PMC] AI-STRATA-AF study: an AI-ECG framework for dynamic thromboembolic risk assessment after atrial fibrillation ablation.
- [2026 · Europe PMC] AI-enhanced electrocardiography as a digital biomarker platform in cardiovascular medicine: clinical applications, validation gaps and future implementation pathways.
- [2025 · Europe PMC] ECG-XPLAIM: eXPlainable Locally-adaptive Artificial Intelligence Model for arrhythmia detection from large-scale electrocardiogram data.
- [2025 · Europe PMC] Interethnic validation of artificial intelligence for prediction of atrial fibrillation using sinus rhythm electrocardiogram.
- [2026 · Europe PMC] A scoping review on aging and cardiovascular diseases - Molecular mediators and artificial intelligence-based advanced diagnostic methods.
- [2026 · Europe PMC] A large-scale 12-lead electrocardiogram dataset for acute coronary syndrome prediction containing 19,955 ECGs.
- [2026 · Europe PMC] Prediction of Atrial Fibrillation Risk Through the Integration of Genetic Information and Artificial Intelligence-Based Electrocardiogram Data.
- [ensaio · ClinicalTrials.gov] Atrial Fibrillation Risk Estimation With Single-lead Handheld Electrocardiograms
- [ensaio · ClinicalTrials.gov] NOrthwestern Tempus AI-enaBLed Electrocardiography (NOTABLE) Trial
- [ensaio · ClinicalTrials.gov] Predict Arrhythmia Risk Using Intelligent Software
- [ensaio · ClinicalTrials.gov] STROKESTOP III - Optimized Method for Atrial Fibrillation Screening
- [ensaio · ClinicalTrials.gov] Artificial Intelligence-enabled Management of Atrial Fibrillation(ABLE-AF Trial)
- [ensaio · ClinicalTrials.gov] AI-Powered Electrocardiography for Diagnosis and Prognostic Prediction in Cardiovascular Disease (AI-CVD): Multicenter Retrospective Study
- [ensaio · ClinicalTrials.gov] Remote Monitoring of AF Recurrence Using mHealth Technology
- [ensaio · ClinicalTrials.gov] Realtime Diagnosis From Electrocardiogram Artificial Intelligence-Guided Screening for Atrial Fibrillation With Long Follow-Up (REGAL)
- [ensaio · ClinicalTrials.gov] Electrocardiogram-based Artificial Intelligence-assisted Detection of Heart Disease

**Segmentação de tumores cerebrais na ressonância magnética** — conceitos exigidos: magnetic resonance, tumors, cerebral

- [2026 · Europe PMC] Neural Gas Network-Based Distinction Between Brain Cysts and Tumors from Magnetic Resonance Images Using a Hybrid Deep Learning Algorithm.
- [2025 · Europe PMC] Artificial Intelligence-Based Approaches for Brain Tumor Segmentation in MRI: A Review.
- [2026 · Europe PMC] Developing artificial intelligence-based techniques for brain MRI image segmentation.
- [2026 · Europe PMC] Super-Resolution and Artificial Transformer with Attention for accurate detection of brain tumor in MRI-based medical imaging
- [2026 · Europe PMC] Machine and deep learning based on magnetic resonance imaging to segment glioblastoma and predict the spread of recurrence: a multicenter retrospective protocol.
- [2026 · Europe PMC] Machine Learning and Deep Learning for Neurological Disease Analysis: A Systematic Review Across Five Major Disorders.
- [2025 · Europe PMC] A swarm intelligence-driven hybrid framework for brain tumor classification with enhanced deep features.
- [2026 · Europe PMC] Convolutional neural networks in brain disease diagnosis: a unified review of Alzheimer's, Parkinson's, and brain tumor classification.
- [2026 · Europe PMC] Hybrid CNN-GCN framework for brain tumor MRI classification: A graph-based approach to smart healthcare diagnostics.
- [2026 · Europe PMC] Advances in artificial intelligence and thermal analysis for brain tumor detection: a review of models, methods, and modalities.
- [2026 · Europe PMC] AI in Neuro-Oncology: A Review in Neuroimaging.
- [2026 · Europe PMC] VMAM-NET: A Model Agnostic Meta-Learning Network for Rare De Novo Glioblastoma Diagnosis.
- [2025 · Europe PMC] Explainable artificial intelligence with UNet based segmentation and Bayesian machine learning for classification of brain tumors using MRI images.
- [2026 · Europe PMC] Artificial intelligence and radiomics for pediatric brain tumor classification and molecular characterization: a systematic review.
- [2026 · Europe PMC] Brain Tumor Classification and Severity Identification Using Deep Convolutional Spiking U-Net Lyrebird Neural Network and Alpha Piecewise Linear-Fuzzy.
- [2026 · Europe PMC] Radiomics-based artificial intelligence models in brain tumors: A systematic review and meta-analysis of diagnostic performance.
- [2026 · Europe PMC] Advancing Brain Tumor Diagnosis Using Deep Learning: A Systematic and Critical Review on Methodological Approaches to Glioma Segmentation and Classification Through Multiparametric MRI.
- [2025 · Europe PMC] GAME-Net: an ensemble deep learning framework integrating Generative Autoencoders and attention mechanisms for automated brain tumor segmentation in MRI.
- [2025 · Europe PMC] Brain tumor classification using MRI images and deep learning techniques.
- [2025 · Europe PMC] Explainable Deep Ensemble Meta-Learning Framework for Brain Tumor Classification Using MRI Images.
- [2025 · Europe PMC] Fine-tuned ResNet34 for efficient brain tumor classification.
- [2026 · Europe PMC] Bridging engineering and neuro-oncology: a scalable FastAPI-deployed CNN framework for real-time explainable brain tumor diagnosis.
- [2025 · Europe PMC] Brain Tumor Classification in MRI Scans Using Edge Computing and a Shallow Attention-Guided CNN.
- [2025 · Europe PMC] Artificial intelligence-driven intelligent nanocarriers for cancer theranostics: A paradigm shift with focus on brain tumors.
- [ensaio · ClinicalTrials.gov] Integrated Analysis of Therapy Response and Resistence in Embryonal Tumors and Gliomas
- [ensaio · ClinicalTrials.gov] AI-assisted Diagnosis of Malignant Brain Tumors
- [ensaio · ClinicalTrials.gov] Developing a New MRI Technique to Understand Changes in Brain Tumors After Treatment
- [ensaio · ClinicalTrials.gov] AI-Based Models for Brain Disease Diagnosis and Management

**Detecção de hanseníase em imagens de lesões de pele** — conceitos exigidos: skin lesion, leprosy

- [2026 · Europe PMC] Independent assessment of the WHO Skin Neglected Tropical Diseases application for leprosy detection.
- [2023 · Europe PMC] Artificial Intelligence on Diagnostic Aid of Leprosy: A Systematic Literature Review.
- [2022 · Europe PMC] Reimagining leprosy elimination with AI analysis of a combination of skin lesion images with demographic and clinical data.

**Classificação de úlceras de pé diabético em fotos** — conceitos exigidos: ulcers, diabetic, foot

- [2026 · Europe PMC] Research Progress on Artificial Intelligence in the Management of Diabetic Foot Ulcers.
- [2026 · Europe PMC] An explainable artificial intelligence system for prognostic assessment and decision support in diabetic foot ulcer care: a multicentre derivation and validation study with prospective randomised evaluation
- [2026 · Europe PMC] Precision nutrition in diabetic foot ulcers: multimodal artificial intelligence for personalized metabolic management.
- [2027 · Europe PMC] Hyperbaric oxygen in the artificial intelligence era: integration and innovation.
- [2026 · Europe PMC] Improving Diabetic Foot Care With Infrared Thermography and Artificial Intelligence: A Review.
- [2026 · Europe PMC] Information Quality Requirements for AI-Generated Patient Education Materials in Diabetic Foot Ulcer Care: A Directed Qualitative Content Analysis of Patient and Nurse Perspectives.
- [2026 · Europe PMC] Artificial intelligence in foot and ankle surgery: Current applications, limitations and future directions.
- [2025 · Europe PMC] Diabetic Foot Ulcers: Artificial Intelligence-Driven Network Analysis for Amputation Risk Prediction
- [2026 · Europe PMC] Accuracy of deep learning for risk prediction and screening of diabetic foot Ulcers: A systematic review and meta-analysis.
- [2026 · Europe PMC] Machine-Learning Prediction of Major Adverse Cardiovascular Events in Type 2 Diabetes With and Without Diabetic Foot Syndrome Using Surrogate Cardiovascular Risk Indices and Circulating Biomarkers: An Exploratory, Internally Validated Study
- [2027 · Europe PMC] Artificial Intelligence and Machine Learning in Diabetic Foot Ulcer Care: Advances in Diagnosis, Treatment, Prognosis, and Novel Therapeutic Strategies.
- [2025 · Europe PMC] A feature explainability-based deep learning technique for diabetic foot ulcer identification.
- [2026 · Europe PMC] Nursing Roles in Diabetic Foot Ulcer Prevention, Wound Management, and Digital Monitoring.
- [2026 · Europe PMC] Use of thermal imaging in the detection of the diabetic foot- review.
- [2025 · Europe PMC] Construction and validation of a deep learning-based diagnostic model for segmentation and classification of diabetic foot.
- [2026 · Europe PMC] From Telemedicine to Early Warning: Embedding Artificial Intelligence in Remote Follow-Up of Diabetic Foot Ulcers.
- [2026 · Europe PMC] AI-Based Models for Diabetic Foot Ulcer Assessment: Scoping Review.
- [2026 · Europe PMC] Advances in the application of artificial intelligence-driven multi-modal imaging technologies in the comprehensive diagnosis and treatment of diabetic foot ulcers.
- [2026 · Europe PMC] Microbial dysbiosis and wound healing in diabetic foot ulcers: a mini review with a note on the role of artificial intelligence.
- [2025 · Europe PMC] Development and external validation of machine-learning based models to predict diabetic foot ulcer in diabetes population.
- [2026 · Europe PMC] Hybrid GAN-LSTM framework for diabetic foot ulcer image synthesis and automated diagnosis.
- [2026 · Europe PMC] Sensing-Integrated Hydrogels for Diabetic Wound Theranostics: From Microenvironment Monitoring to Precision Intervention.
- [ensaio · ClinicalTrials.gov] DiaFootCare to Promote Self-Care of Diabetic Foot Ulcers in Oman
- [ensaio · ClinicalTrials.gov] AI Wound Alert & Home Management for Recurrent DFU
- [ensaio · ClinicalTrials.gov] Prediction Model for the Risk of Developing Foot Ulcers in Diabetes
- [ensaio · ClinicalTrials.gov] Image Features of LSCI and Thermography for Determining the Risk Factor (0,1,2 and 3) of Developing Diabetic Foot Ulcer
- [ensaio · ClinicalTrials.gov] AI-Based Diabetic Foot Recurrence Cohort
- [ensaio · ClinicalTrials.gov] Effectiveness of Diabetic Recovery Shoes and Artificial Intelligence Supported Structured Exercise Program
- [ensaio · ClinicalTrials.gov] Tele-homecare Service for Diabetic Foot Patients (Risk 0, Risk 1 and Risk 2 Level): Testing and Validation of Dedicated APPs and Artificial Intelligence Solutions
- [ensaio · ClinicalTrials.gov] Identification of Biomarkers for the Study of the Diabetic Foot and Evolution.
- [ensaio · ClinicalTrials.gov] Early Percutaneous Transluminal Angioplasty in Diabetic Foot Syndrome (PTA-DFS)

**Classificação de dor lombar crônica por voz** — conceitos exigidos: low back pain, chronic, voice

- [2016 · Europe PMC] Patient-Centered Pain Care Using Artificial Intelligence and Mobile Health Tools: Protocol for a Randomized Study Funded by the US Department of Veterans Affairs Health Services Research and Development Program.
- [2024 · PubMed] Uncovering emotional and network dynamics in the speech of patients with chronic low back pain.

**Rastreamento de câncer colorretal em adultos jovens** — conceitos exigidos: colorectal cancer, adults, young

- [2026 · Europe PMC] Strategies to overcome barriers in access to cancer treatment in Latin America: a regional perspective.
- [2021 · Europe PMC] Screening and prevention of colorectal cancer.
- [2023 · PubMed] Underutilization of pretreatment fertility preservation counseling in reproductive-age women with gastrointestinal cancer.
- [2026 · PubMed] An Exosome-Based Liquid Biopsy for the Detection of Early-Onset Colorectal Cancer: The ENCODER Multicenter Study.
- [2023 · PubMed] Pharmaceutical Agents as Potential Drivers in the Development of Early-Onset Colorectal Cancer: Case-Control Study.
- [2023 · PubMed] Integrated analysis of multi-omics data for the discovery of biomarkers and therapeutic targets for colorectal cancer.
- [2025 · PubMed] Evolving Dynamics of Colorectal Cancer in High Socio-Demographic Regions.
- [2026 · PubMed] Development and internal validation of an immune-based prognostic modeling of early-onset colorectal cancer via machine learning.
- [ensaio · ClinicalTrials.gov] Ovarian-Sparing Adaptive Radiotherapy in Young Adult Women
- [ensaio · ClinicalTrials.gov] Smart Symptom Tracking ALEX Application for Tracking and Monitoring Gastrointestinal Health, Smart Horizons Pilot Trial

**Predição de acidente vascular cerebral em pacientes com fibrilação atrial** — conceitos exigidos: atrial fibrillation, stroke

- [2026 · Europe PMC] Artificial Intelligence-Derived Electrocardiographic Age Enhances Stroke Risk Stratification in Patients With Atrial Fibrillation With a CHA2DS2-VA Score of 1.
- [2026 · Europe PMC] Detecting subclinical atrial fibrillation in cryptogenic stroke patients from photoplethysmography using artificial intelligence
- [2026 · Europe PMC] AI-Driven Atrial Fibrillation Management: From Signal to Strategy.
- [2025 · Europe PMC] Artificial intelligence-powered advancements in atrial fibrillation diagnostics: a systematic review.
- [2025 · Europe PMC] Towards Artificial Intelligence-Based Decision Support for Large-Scale Screening for Atrial Fibrillation.
- [2026 · Europe PMC] Artificial intelligence in atrial fibrillation - Timely diagnosis, risk assessment and personalized management.
- [2025 · Europe PMC] The application of artificial intelligence in stroke research: A bibliometric analysis.
- [2026 · Europe PMC] Integration of clinical data with scanned ECGs using deep learning methods for stroke risk prediction in Indian patients with atrial fibrillation: evidence from the KERALA-AF study.
- [2026 · Europe PMC] ECG Signatures and Long-Term Ischemic Stroke Risk: A Deep Learning Analysis of 200,000 Patients.
- [2026 · Europe PMC] Wearable Arrhythmia Detection: Moving from your Watch to your Shirt?
- [2026 · Europe PMC] Artificial intelligence-enabled multimodal predictive models for atrial fibrillation risk stratification: current state and future directions.
- [2026 · Europe PMC] A multicenter randomized controlled study to evaluate the efficacy of an artificial intelligence-based electrocardiography for the detection of atrial fibrillation in patients with suspected symptoms (DEEP-AF).
- [2026 · Europe PMC] AI-STRATA-AF study: an AI-ECG framework for dynamic thromboembolic risk assessment after atrial fibrillation ablation.
- [2026 · Europe PMC] Capturing multi-disease states on a spectrum with machine learning and routine clinical data.
- [2026 · Europe PMC] Artificial intelligence for microembolic signal detection by transcranial Doppler in ischemic stroke: a mini-review.
- [2025 · Europe PMC] Detecting Atrial Fibrillation by Artificial Intelligence-Enabled Neuroimaging Examination.
- [2026 · Europe PMC] Artificial Intelligence for Prediction and Detection of Atrial Fibrillation from Sinus-Rhythm Electrocardiograms and Ambulatory Monitoring.
- [2026 · Europe PMC] Conversational artificial intelligence HeAlth supporT in Atrial Fibrillation Self-Management (CHAT-AF-S): rationale and randomised controlled trial design.
- [2026 · Europe PMC] Artificial Intelligence Software for Detecting Paroxysmal Atrial Fibrillation from Sinus Rhythm Monitor ECG: Development and Clinical Trial.
- [2025 · Europe PMC] Explainable paroxysmal atrial fibrillation diagnosis using an artificial intelligence-enabled electrocardiogram.
- [2025 · Europe PMC] The Efficacy of Artificial Intelligence in the Detection and Management of Atrial Fibrillation.
- [2026 · Europe PMC] The Europe-Asia-Pacific Divide in Atrial Fibrillation Management: Evidence, Practice, and Policy.
- [2026 · Europe PMC] [Artificial intelligence in the management of stroke].
- [ensaio · ClinicalTrials.gov] STROKESTOP III - Optimized Method for Atrial Fibrillation Screening
- [ensaio · ClinicalTrials.gov] DELTA (Detecting and Predicting Atrial Fibrillation in Post-Stroke Patients)
- [ensaio · ClinicalTrials.gov] Remote Monitoring of AF Recurrence Using mHealth Technology

### Limites desta medição

- Pertinência classificada pelos títulos mantidos, não pelos resumos inteiros (mesmo limite da linha de base e do Duet): artigo que só menciona o recorte no resumo conta como diluição aqui, mesmo tendo passado no filtro título/resumo do motor.
- Bases ao vivo variam entre rodadas (indexação, relevância, 429): contagens de outra rodada podem diferir sem mudança de código — a validação da build pelo builder, por exemplo, registrou hanseníase com 1 artigo e selo, e esta medição encontrou 3 pertinentes sem selo. O que se compara é o padrão (recorte presente/ausente, selo, avisos), não o número exato.
- EN do painel/reserva não foi rerodado (economia de APIs; PT/EN de nódulos já verificado estável na validação da build).
- Selo de evidência escassa confirmado no motor (contagem < 3); a exibição na interface não foi fotografada nesta etapa.
- Cancelamento de cirurgias eletivas e extração de diagnósticos continuam fora do recorte nos títulos — são as duas falhas restantes da reserva, agora sem os absurdos de antes (hotel/voo; 24 genéricos com Crossref antigo), mas ainda sem capturar o problema.

