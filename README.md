# UEFA Champions League RAG Assistant


https://github.com/user-attachments/assets/cfa31313-638d-49cb-b09f-a58f37da2594


Un assistant conversationnel intelligent spécialisé dans les statistiques et l'histoire de la Ligue des Champions de l'UEFA. Ce projet implémente une architecture **RAG (Retrieval-Augmented Generation)** s'exécutant localement, couplée à une interface utilisateur sur mesure reproduisant la charte graphique officielle de l'UEFA.

## Stack Technique

* **LLM :** Zephyr-7B-beta (Quantification 4-bit via BitsAndBytes pour optimisation VRAM)
* **Orchestration :** LangChain
* **Base Vectorielle :** ChromaDB
* **Embeddings :** HuggingFace (`all-MiniLM-L6-v2` exécuté sur CUDA)
* **Interface Graphique :** Gradio (Injection CSS/JS personnalisée)

## Fonctionnalités Principales

* Ingestion et découpage (chunking) de documents PDF complexes.
* Inférence optimisée sur GPU (Google Colab T4).
* Pipeline LCEL (LangChain Expression Language) pour un chaînage fluide.
* Interface "Pixel Perfect" (Dark mode désactivé, structure en cartes, images redimensionnées dynamiquement).

## Comment l'utiliser

1. Clonez ce dépôt.
2. Assurez-vous d'avoir un environnement avec GPU (NVIDIA T4 ou supérieur recommandé ou d'utiliser des environnements comme Google collab).
3. Installez les dépendances : `pip install -r requirements.txt`
4. Lancez le notebook `UEFA_CL_RAG.ipynb`.
