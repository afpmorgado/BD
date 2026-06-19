Final Presentation and Slides: https://drive.google.com/drive/folders/144EPupO7jNUE5Y2KqfwMSukarVDde6-P?usp=sharing

# BD
Repository for the source code of the project developed for the course "Big Data" 2024-2025, Instituto Superior Técnico.

Authors: André Morgado, João Ambrósio, Alexandre Umbelino

TLDR:

## 1. Data Description

The data originates from video, audio, and text streams, sampled and processed using specialized computer vision and machine learning models. The extracted features are structured into `pandas` DataFrames and saved as `.pkl` (pickle) files for each video (`*_visual.pkl`, `*_audio.pkl`, `*_speech.pkl`, `*_text.pkl`).

### Visual Features (Sampled at 1 FPS)
*   **Detected Objects:** Object bounding boxes expressed as coordinates `[x, y, width, height]`, localized into up to 80 possible classes with associated detector confidence/probability scores.
*   **Detected Human Poses:** 3D coordinates for 33 distinct skeleton keypoints per human pose, alongside visibility and presence probability scores (matrix size: $33 \times 5$ per pose).
*   **Detected Faces & Emotions:** 
    *   Face localization bounding boxes `[x1, x2, y1, y2]`.
    *   Classification into 1 of 8 possible facial expressions/emotions.
    *   A 128-dimensional facial embedding vector characterizing individual facial identities.

### Audio & Speech Features
Audio streams were segmented into distinct speaker turns using the `pyannote` speaker-diarization pipeline. Segments with a minimum duration of 20 seconds were analyzed for:
*   **Acoustic & Prosodic Features:** Scalar metrics capturing Pitch, Harmonic-to-Noise Ratio (HNR), Jitter, Shimmer, Formants, and formant-derived features.
*   **Speech-Rate Features:** Number of pauses, speaking rate, articulation rate, and total speaking time.
*   **Speaker Embeddings:** A 512-dimensional embedding vector extracted via `pyannote` deep learning architectures to represent unique voice profiles.
*   **Text Transcripts:** Automated speech-to-text transcripts synchronized with the audio segments, generated via OpenAI's Whisper model.

### Text & Metadata Features
*   **Global Dictionary:** A comprehensive vocabulary list compiling all unique words appearing across the full corpus of video transcripts.
*   **Debate Scores:** Subjective performance scores assigned to individual debate participants by a Portuguese television station.

---

## 2. Project Objectives

The primary objective is to manage the real-world complexities of "Big Data" engineering—such as handling unaligned multimodal datasets, dimensionality reduction, missing data, and cross-modal correlations—and extract actionable insights.

The project is structured into three progressive core phases:

### Phase 1: Exploratory Data Analysis (EDA) & Visualization
*   Perform initial data cleaning, profiling, and distribution testing across modalities.
*   Develop static and dynamic visualizations to identify data patterns and evaluate missing or unreliable records.

### Phase 2: Single-Video Analysis
Process and analyze a single isolated debate file to handle fine-grained timeline segmentation:
*   **Visual Segmentation:** Programmatically determine when the frame captures a single candidate, the opponent, or wide shots of both participants simultaneously.
*   **Speaker Clustering & Cross-Modal Mapping:** Identify individual speaker identities, map them across discontinuous audio segments, and link voice labels ("Speaker 1", "Speaker 2") directly to corresponding facial identity embeddings to audit total airtime / screen-time distribution.
*   **Cross-Feature Correlations:** Analyze the statistical relationships between acoustic audio markers (e.g., pitch spikes) and visual emotional expressions.
*   **Modality Evaluation:** Assess whether a single sensory modality (e.g., text-only) holds sufficient information to characterize the underlying dynamics of the interaction.

### Phase 3: Multi-Video Analysis
Conduct macro-level cross-video analysis across the complete election dataset:
*   **Political Insights:** Extract behavioral characteristics, linguistic styles, or emotional profiles tied to specific political parties or their representatives.
*   **Dimensionality Reduction:** Utilize techniques like PCA, t-SNE, or Autoencoders to manage high-dimensional feature spaces (embeddings).
*   **Predictive Modeling:** Explore predictive tasks, specifically testing if a combined representation of acoustic, text, and visual features can accurately predict the post-debate scores assigned by TV networks.
