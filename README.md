# Atelier IA · IEEE Student Branch EMSI Marrakech

Supports des deux sessions de l'Atelier IA, animées par **Rayan Haddi** pour l'IEEE Student Branch EMSI Marrakech.

| Session | Thème | Présentation | Pratique |
|---|---|---|---|
| **1** | Initiation à l'IA : comment un réseau de neurones apprend et voit | [▶ Ouvrir la présentation](https://ieee-sb-emsi-marrakech.github.io/Atelier-IA/session-1/presentation.html) | [Atelier sur Google Colab](https://vnullptr.github.io/atelier-ia-vision/) |
| **2** | Au-delà du modèle : comment on construit un système IA | [▶ Ouvrir la présentation](https://ieee-sb-emsi-marrakech.github.io/Atelier-IA/session-2/presentation.html) | Démo : bientôt disponible |

> Les présentations s'ouvrent directement dans le navigateur. Si un lien ne marche pas, télécharge le fichier `presentation.html` du dossier de la session et ouvre-le.

---

## Session 1 · Initiation à l'IA

**Mercredi 25 novembre 2026 · 17h15 · Salle C, EMSI Targa**
[Présentation](https://ieee-sb-emsi-marrakech.github.io/Atelier-IA/session-1/presentation.html) · [Atelier](https://vnullptr.github.io/atelier-ia-vision/)

Une introduction visuelle aux réseaux de neurones, sans maths compliquées, puis un atelier pratique où chacun fait tourner de vraies IA de vision sur ses propres photos.

### La présentation : comment une machine reconnaît un chiffre

- **Le problème** : impossible d'écrire à la main les règles pour reconnaître un « 3 ».
- **Une image, c'est des nombres** : 28 × 28 = 784 pixels, chacun entre 0 et 1.
- **Le neurone** : une somme pondérée des entrées, plus un biais, puis une activation.
- **Les activations** : ReLU, sigmoïde et softmax, et le rôle de chacune.
- **Les couches** : chaque couche combine les motifs trouvés par la précédente.
- **La réponse** : dix neurones de sortie, un par chiffre ; le plus allumé gagne.
- **L'entraînement** :
  - les poids partent au hasard ;
  - la **perte** mesure à quel point le réseau se trompe ;
  - la **descente de gradient** ajuste les poids pour la faire baisser ;
  - la **rétropropagation** calcule la responsabilité de chaque poids dans l'erreur.
- **La convolution et les CNN** : un petit filtre qui glisse sur l'image pour détecter des bords et des formes.
- **Sûr de lui, et faux** : un modèle peut se tromper avec 97 % de confiance.

### L'atelier : deux versions sur Google Colab

- **Version découverte**, sans code : on fait tourner de vraies IA de vision (YOLO, CLIP, OCR) en changeant des réglages, jusqu'à créer sa propre appli web avec Gradio.
- **Version codeur**, en Python : des exercices du plus simple au plus costaud, jusqu'à coder son propre réseau de neurones.

👉 **Ouvrir les notebooks de l'atelier :** https://vnullptr.github.io/atelier-ia-vision/ (choisis ta version, puis le notebook s'ouvre dans Google Colab).

---

## Session 2 · Au-delà du modèle : comment on construit un système IA

**Samedi 5 décembre 2026 · 17h · En ligne, sur le serveur Discord de l'IEEE Student Branch**
[Présentation](https://ieee-sb-emsi-marrakech.github.io/Atelier-IA/session-2/presentation.html)

> **Démo :** pas encore disponible. Elle sera publiée ici dans les prochains jours.

Derrière chaque assistant IA se cache une architecture, pas juste un modèle. Cette session aborde l'IA comme un problème de system design : quels composants assembler, comment les faire communiquer, et quels compromis faire entre latence, coût et qualité.

### Les modèles

- **LLM** :
  - pre-training, post-training (SFT) et RLHF ;
  - tokens, next-token prediction, context window, temperature ;
  - ce qu'un LLM seul ne sait pas faire.
- **Inference** :
  - training vs inference ;
  - prefill et decode (TTFT, TPOT, throughput) ;
  - la mémoire : paramètres et KV cache ;
  - pourquoi les GPU (bande passante mémoire), et comment on sert un modèle (batching, vLLM, Ollama, llama.cpp).
- **Rendre les modèles petits** :
  - **quantization** (FP16 → INT8 → INT4, formats GGUF, AWQ, GPTQ) et son compromis qualité / mémoire ;
  - **distillation** (teacher → student, l'exemple DeepSeek-R1) ;
  - les **small language models** et ce qu'ils font bien.
- **Actu** :
  - GPT-6 Astra modifie 0,016 % des poids d'un petit modèle Qwen, et son score en maths passe de 7,9 % à 48,1 % ;
  - en réalité, c'était un « loop fix » : la capacité était déjà là.
- **System 1 / System 2** :
  - non-reasoning vs reasoning models (thinking tokens) ;
  - les **System One models** : des decision models qui répondent en millisecondes (Cloudflare Clef et Clef-flash, Jev).

### Les composants d'un système

- **Embeddings** : un texte devient un vecteur, la cosine similarity, les embeddings multimodaux, l'embedding model comme side model.
- **Vector databases et RAG** :
  - chunking et indexing ;
  - retrieval (ANN, HNSW) ;
  - generation avec sources ;
  - hybrid search (BM25), reranker, metadata filters.
- **Fine-tuning** :
  - prompting, RAG ou fine-tuning : comment choisir ;
  - SFT, preference tuning (DPO), RL fine-tuning ;
  - LoRA / PEFT ;
  - fine-tuning vs distillation.
- **Tool calling et structured outputs** : comment un LLM demande une action, avec un exemple de tool en JSON.
- **Agents** :
  - la boucle ReAct (thought → action → observation) ;
  - planning, short-term et long-term memory ;
  - workflow vs agent ;
  - comment un agent échoue.
- **MCP** (Model Context Protocol) :
  - le problème N × M ;
  - MCP host, client et server ;
  - tools, resources et prompts.
- **Multi-agent et orchestration** : router, orchestrator-workers, pipeline, parallel, handoff, evaluator-optimizer.
- **Les composants autour** :
  - side models (classifier, reranker, PII detector, OCR, speech-to-text, moderation) ;
  - guardrails, cache (exact et semantic), gateway, observability et evals.

### L'architecture

- **L'architecture complète** d'un système IA hybride.
- **Local vs cloud** : qualité, coût, latence, hors ligne, données.
- **On-prem vs à l'étranger** : souveraineté des données et loi 09-08.
- **Cas réel, LinkedIn** :
  - leur assistant IA (routing → retrieval → generation) et ses leçons : 80 % en un mois, puis quatre mois pour dépasser 95 % ;
  - les erreurs de structured output ;
  - le coût en latence du raisonnement ;
  - le Hiring Assistant, un système multi-agent en production.
- **Démo en direct** : un assistant hybride qui envoie chaque question au bon modèle (local ou cloud, rapide ou qui raisonne) et affiche la route prise, la latence, le coût et où sont parties les données.

Pour aller plus loin : *AI Engineering*, Chip Huyen (O'Reilly).

---

## Organisation du dépôt

```
.
├── README.md
├── session-1/
│   ├── README.md
│   └── presentation.html
└── session-2/
    ├── README.md
    └── presentation.html
```