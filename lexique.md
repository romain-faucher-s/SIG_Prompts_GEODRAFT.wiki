<html>
Les objectifs de ce lexique sont de :

*  connaître le vocabulaire de base pour s’acculturer à l intelligence artificielle
*  pouvoir suivre des formations liées à l’IA . 

Il est à noter que le format tableau a été préféré pour une lisibilité optimale et adapté. 

Les définitions sont concises et que le lexique  a été créé par une IA (Perplexity)	



Terme | Définition
------|----------
**Agent (IA)/Agentique** | Entité IA autonome qui **planifie, exécute et auto-évalue** ses actions via boucle (LLM + outils + mémoire). Ex: agent QGIS automatisé pour validation COVADIS. [✓ Correcte]
**Alignement** | **RLHF + DPO** : évaluateurs humains notent réponses LLM pour privilégier utile/honnête/inoffensif. **Critique pour rapports publics MTE.** [✓ Correcte] 
**API (Application Programming Interface)** | **Interface standardisée** permettant agents IA d'appeler services externes (**PostGIS, GDAL, WMS IGN**). Ex: `ST_Intersects()` via API spatiale. [✓ Correcte]
**Biais (cognitifs)** | **Distorsions apprises** des données d'entraînement reflétant inégalités société. **Risque: cartes biaisées ZNT/PC* par sur-représentation agricole intensive.** [✓ Correcte]
**Chaîne de pensée (Chain of Thought)** | **Prompting structuré** (`"Raisonnez étape par étape"`) pour tâches complexes **comme buffer ZNT + intersection PC* EPSG:2154**. [✓ Correcte]
**Chaîne de vérification (Chain of Verification)** | **Plan multi-étapes** : 1)Hypothèse, 2)Vérif sources (IGN/PostGIS), 3)Synthèse. **Idéal validation COVADIS.** [✓ Correcte]
**Chatbot** | **Interface conversationnelle simple** (vs agent autonome). **Ex: FAQ QGIS déploiement ministériel.** [✓ Correcte]
**Cinématographie générative** | **IA vidéo** (Runway, Luma) pour **visualisations MNT 3D, évolutions occupation sol**. [✓ Correcte]
**Context Window ou Fenêtre de contexte** | **Mémoire court-terme LLM** (~128K-200K tokens). **Limite critique: specs COVADIS 50pages = ~25K tokens.** [✓ Correcte]
**Custom Instructions** | **Instructions permanentes** OpenAI ChatGPT (ton, contexte pro). **Ex: "Répondez toujours en normes COVADIS/INSPIRE EPSG:2154".** [✓ Correcte]
**Deepfakes** | **Vidéos falsifiées IA** (visage, voix). **Risque: communications officielles MTE falsifiées.** [✓ Correcte]
**Few-shot learning** | **0/1/2 exemples** dans prompt pour **format sortie** (ex: QML styles INPN). [✓ Correcte]
**Fine-tuning** | **Adaptation LLM** sur dataset spécialisé (**PyQGIS scripts, docs COVADIS**). **Coûtux, préférez RAG.** [✓ Correcte]
**Génération d'images/vidéo** | **StableDiffusion3, Veo2** pour **cartes climatiques animées, évolutions littoral**. [✓ Correcte] 
**GPT (chez OpenAI)** | **ChatGPT personnalisé** (GPTs). **Rival: Claude Sonnet 4.5, Gemini 2.5 Pro.** [Partiellement faux: GPT=Generative Pre-trained Transformer]
**Hallucinations** | **Faits inventés cohérents**. **Solution RAG: PostGIS + pgvector COVADIS vérifié.** [✓ Correcte]
**IA constitutionnelle** | **Anthropic Claude** : principes éthiques programmés dès design. **Sécurité publique.** [✓ Correcte]
**IA générale (AGI)** | **IA surpassant humains tous domaines**. **Horizon: 2030+ (optimiste). Actuel: systèmes multi-modaux avancés.** [✓ Correcte]
**JSON** | **Format structuré** pour sorties IA. **Essentiel: GeoJSON + PostGIS/pgvector RAG.** [✓ Correcte]
**Liar's dividend** | **Deepfakes discréditent vrai** ("tout est faux de toute façon"). **Enjeu: rapports officiels MTE.** [✓ Correcte]
**LLM (Large Language Models)** | **Transformer** prédisant tokens probables. **Base: apprentissage profond non supervisé sur To de texte.** [✓ Correcte]
**Méta-prompting** | **IA génère prompts optimaux**. **Ex: "Créez prompt analyse topologie VVV COVADIS".** [✓ Correcte]
**Modèles fondamentaux** | **Base tous LLM** : Llama3.2, Mistral Large2, Gemma2 **(open-source)** ; GPT-4.5, Claude Sonnet 4.5, Gemini (propriétaires). [✓ Correcte]
**Multimodal/Multimodale** | **Texte+image+audio+vidéo**. **Ex: analyse ortho IGN + rapport PLU.** [✓ Correcte]
**Navigateurs IA** | **Agents web** (Perplexity, Tavily) synthétisant recherches. **Ex: data IGN/API Adresse.** [✓ Correcte]
**No code (sans code)** | **n8n, Make.com, Zapier** pour automatisations. **Ex: QGIS→PostGIS→rapport auto.** [✓ Correcte]
**NotebookLM** | **Google RAG** sur docs uploadés. **Génial: formations QGIS/COVADIS.** [✓ Correcte]
**Ollama** | **LLM local** (Llama3.2, Mistral) **RGPD-compliant, parfait administrations.** [✓ Correcte]
**Open source** | **Code public modifiable**. **QGIS, PostGIS, Ollama = souveraineté données publiques.** [✓ Correcte]
**Pré-entraînement** | **Phase 1 apprentissage** : textes → grammaire, corrélations statistiques. **Phase 2: RLHF alignement.** [✓ Correcte]
**Prompt (Instruction générative)** | **Consigne claire/precise**. **"Prompter" = art formulation optimale.** [✓ Correcte]
**Prompt injections** | **Attaques** manipulant IA via prompts malveillants. **Sécurité publique critique.** [✓ Correcte]
**Prompting (Prompt engineering)** | **Science prompts structurés**. **Optimise RAG géomatique 30% précision.** [✓ Correcte]
**RAG (Génération augmentée par récupération)** | **LLM + base docs externes** évitant hallucinations. **PostGIS/pgvector = RAG géospatial.** [✓ Correcte]
**Reasoning (mode Raisonnement)** | **Réflexion lente/étagée** (OpenAI o1/o3, Claude Thinking). **Complexe: ST_Union() + analyse surface.** [✓ Correcte]
**RLHF (Reinforcement Learning from Human Feedback)** | **Feedbacks humains** ajustent LLM post-entraînement. **Base alignement actuel.** [✓ Correcte]
**Self-consistency / Autocohérence** | **Générer N réponses**, voter consensus. **Fiabilise analyses SIG incertaines.** [✓ Correcte]
**SynthID** | **Filigrane invisible** Google traçant contenus IA. **Traçabilité rapports publics.** [✓ Correcte]
**Tokens (Jetons)** | **Unités texte LLM** (~4car=1token). **200K tokens = ~150K mots.** [✓ Correcte]
**Vector Database** | **Stockage embeddings** similarité sémantique. **PostGIS+pgvector = RAG géo ultime.** [✓ Correcte]
**Workflow (Flux de travail)** | **Automatisation rigide/scriptée** vs agent autonome. **Ex: n8n QGIS→PDF rapport.** [✓ Correcte]
**XML** | **Balises structurantes** prompts complexes. **Ex: <GEOM>POLYGON...</GEOM>.** [✓ Correcte]