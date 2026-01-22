text
# Glossaire IA/Géomatique
Les objectifs de ce lexique sont de :

* connaître le vocabulaire de base pour s’acculturer à l intelligence artificielle
* pouvoir suivre des formations liées à l’IA . 

Il est à noter que le format tableau a été préféré pour une lisibilité optimale et adapté. 
Les définitions sont concises et que le Glossaire a été créé par une IA (Perplexity)

| Terme | Définition |
|-------|------------|
| **Agent (IA)/Agentique** | Entité IA autonome qui planifie, exécute et auto-évalue ses actions via boucle (LLM + outils + mémoire). Ex: agent QGIS automatisé pour validation COVADIS. |
| **Alignement** | RLHF + DPO : évaluateurs humains notent réponses LLM pour privilégier utile/honnête/inoffensif. Critique pour rapports publics MTE. |
| **API** | Interface standardisée permettant agents IA d'appeler services externes (PostGIS, GDAL, WMS IGN). Ex: `ST_Intersects()` via API spatiale. |
| **Biais (cognitifs)** | Distorsions apprises des données d'entraînement reflétant inégalités société. Risque: cartes biaisées ZNT/PC* par sur-représentation agricole intensive. |
| **Chaîne de pensée** | Prompting structuré ("Raisonnez étape par étape") pour tâches complexes comme buffer ZNT + intersection PC* EPSG:2154. |
| **Chaîne de vérification** | Plan multi-étapes : 1)Hypothèse, 2)Vérif sources (IGN/PostGIS), 3)Synthèse. Idéal validation COVADIS. |
| **Chatbot** | Interface conversationnelle simple (vs agent autonome). Ex: FAQ QGIS déploiement ministériel. |
| **Cinématographie générative** | IA vidéo (Runway, Luma) pour visualisations MNT 3D, évolutions occupation sol. |
| **Context Window** | Mémoire court-terme LLM (~128K-200K tokens). Limite critique: specs COVADIS 50pages = ~25K tokens. |
| **Custom Instructions** | Instructions permanentes OpenAI ChatGPT (ton, contexte pro). Ex: "Répondez toujours en normes COVADIS/INSPIRE EPSG:2154". |
| **Deepfakes** | Vidéos falsifiées IA (visage, voix). Risque: communications officielles MTE falsifiées. |
| **Few-shot learning** | 0/1/2 exemples dans prompt pour format sortie (ex: QML styles INPN). |
| **Fine-tuning** | Adaptation LLM sur dataset spécialisé (PyQGIS scripts, docs COVADIS). Coûtux, préférez RAG. |
| **Génération d'images/vidéo** | StableDiffusion3, Veo2 pour cartes climatiques animées, évolutions littoral. |
| **GPT (OpenAI)** | ChatGPT personnalisé (GPTs). Rival: Claude Sonnet 4.5, Gemini 2.5 Pro. |
| **Hallucinations** | Faits inventés cohérents. Solution RAG: PostGIS + pgvector COVADIS vérifié. |
| **IA constitutionnelle** | Anthropic Claude : principes éthiques programmés dès design. Sécurité publique. |
| **IA générale (AGI)** | IA surpassant humains tous domaines. Horizon: 2030+ (optimiste). Actuel: systèmes multi-modaux avancés. |
| **JSON** | Format structuré pour sorties IA. Essentiel: GeoJSON + PostGIS/pgvector RAG. |
| **Liar's dividend** | Deepfakes discréditent vrai ("tout est faux de toute façon"). Enjeu: rapports officiels MTE. |
| **LLM** | Transformer prédisant tokens probables. Base: apprentissage profond non supervisé sur To de texte. |
| **Méta-prompting** | IA génère prompts optimaux. Ex: "Créez prompt analyse topologie VVV COVADIS". |
| **Modèles fondamentaux** | Base tous LLM : Llama3.2, Mistral Large2 (open-source) ; GPT-4.5, Claude Sonnet 4.5, Gemini (propriétaires). |
| **Multimodal** | Texte+image+audio+vidéo. Ex: analyse ortho IGN + rapport PLU. |
| **Navigateurs IA** | Agents web (Perplexity, Tavily) synthétisant recherches. Ex: data IGN/API Adresse. |
| **No code** | n8n, Make.com, Zapier pour automatisations. Ex: QGIS→PostGIS→rapport auto. |
| **NotebookLM** | Google RAG sur docs uploadés. Génial: formations QGIS/COVADIS. |
| **Ollama** | LLM local (Llama3.2, Mistral) RGPD-compliant, parfait administrations. |
| **Open source** | Code public modifiable. QGIS, PostGIS, Ollama = souveraineté données publiques. |
| **Pré-entraînement** | Phase 1 apprentissage : textes → grammaire, corrélations statistiques. Phase 2: RLHF alignement. |
| **Prompt** | Consigne claire/precise. "Prompter" = art formulation optimale. |
| **Prompt injections** | Attaques manipulant IA via prompts malveillants. Sécurité publique critique. |
| **Prompting** | Science prompts structurés. Optimise RAG géomatique 30% précision. |
| **RAG** | LLM + base docs externes évitant hallucinations. PostGIS/pgvector = RAG géospatial. |
| **Reasoning** | Réflexion lente/étagée (OpenAI o1/o3, Claude Thinking). Complexe: ST_Union() + analyse surface. |
| **RLHF** | Feedbacks humains ajustent LLM post-entraînement. Base alignement actuel. |
| **Self-consistency** | Générer N réponses, voter consensus. Fiabilise analyses SIG incertaines. |
| **SynthID** | Filigrane invisible Google traçant contenus IA. Traçabilité rapports publics. |
| **Tokens** | Unités texte LLM (~4car=1token). 200K tokens = ~150K mots. |
| **Vector Database** | Stockage embeddings similarité sémantique. PostGIS+pgvector = RAG géo ultime. |
| **Workflow** | Automatisation rigide/scriptée vs agent autonome. Ex: n8n QGIS→PDF rapport. |
| **XML** | Balises structurantes prompts complexes. Ex: `<GEOM>POLYGON...</GEOM>`. |

<html>
<body>
<!--StartFragment--><html><head></head><body><h3>Lexique IA – version experte</h3>
Terme | Définition (niveau expert)
-- | --
AEO / GEO (Answer & Generative Engine Optimization) | Ensemble de techniques visant à optimiser la visibilité et la citabilité des contenus dans les réponses produites par les moteurs d’IA générative et agents conversationnels.
Agent IA | Système d’IA autonome combinant un LLM, une mémoire et des outils, capable de percevoir un contexte, de planifier des actions et d’exécuter une tâche de bout en bout.
Alignement | Processus garantissant que les comportements d’un modèle d’IA respectent des objectifs humains, éthiques et réglementaires, notamment via le RLHF ou des règles constitutionnelles.
API (Application Programming Interface) | Interface normalisée permettant à un agent IA d’interagir de manière programmatique avec des systèmes externes (services, bases de données, applications).
Automatisation de workflows | Orchestration d’outils et de services selon des règles prédéfinies afin d’exécuter automatiquement des processus métier récurrents.
Biais (cognitifs) | Distorsions systématiques issues des données d’entraînement ou des choix de modélisation, susceptibles d’affecter l’équité et la fiabilité des résultats.
Chaîne de pensée (Chain of Thought) | Mécanisme de raisonnement explicite ou implicite permettant à un modèle de décomposer une tâche complexe en étapes logiques.
Chaîne de vérification (Chain of Verification) | Stratégie de prompting dans laquelle le modèle génère, puis valide ses réponses à l’aide de sources ou de contrôles intermédiaires.
Chatbot | Application conversationnelle reposant sur des règles ou un LLM, limitée à la génération de réponses sans capacité d’action autonome.
Context window (fenêtre de contexte) | Capacité maximale d’un modèle à traiter et maintenir des informations dans une session, exprimée en tokens.
Deepfake | Contenu synthétique généré par IA imitant fidèlement une personne réelle, posant des enjeux majeurs de confiance et de désinformation.
Fine-tuning | Réentraînement ciblé d’un modèle pré-entraîné sur un corpus spécifique afin d’améliorer ses performances sur un domaine donné.
Génération de contenu IA | Production automatisée de contenus multimodaux par des modèles génératifs entraînés sur de larges jeux de données.
Hallucinations | Production de réponses factuellement incorrectes ou non vérifiables par un modèle génératif, malgré une apparence cohérente.
IA agentique | Paradigme d’IA dans lequel les systèmes sont conçus comme des agents capables de planification, d’exécution et d’auto-correction.
IA multimodale | Modèles capables de traiter et de combiner plusieurs modalités (texte, image, audio, vidéo, code) au sein d’un même raisonnement.
LLM (Large Language Model) | Modèle de deep learning entraîné sur des volumes massifs de données textuelles pour prédire et générer du langage naturel.
Modèles fondamentaux | Modèles de grande taille, généralistes, servant de base à de multiples applications spécialisées via prompting ou fine-tuning.
Open source | Approche de développement dans laquelle le code, les modèles ou les poids sont accessibles, auditables et réutilisables.
Prompt | Instruction structurée fournie à un modèle pour orienter son comportement ou son raisonnement.
Prompt engineering | Discipline consistant à concevoir, structurer et optimiser les prompts afin de maximiser la qualité, la fiabilité et la contrôlabilité des sorties.
RAG (Retrieval-Augmented Generation) | Architecture combinant recherche documentaire et génération afin d’ancrer les réponses d’un modèle dans des sources externes vérifiables.
Reasoning (mode raisonnement) | Capacité avancée d’un modèle à effectuer des inférences complexes et à résoudre des problèmes multi-étapes.
RLHF (Reinforcement Learning from Human Feedback) | Méthode d’apprentissage par renforcement utilisant des évaluations humaines pour ajuster les réponses d’un modèle.
Stacking d’outils IA | Intégration coordonnée de plusieurs outils et services IA pour former un système fonctionnel cohérent.
Token | Unité élémentaire de traitement du texte utilisée par les modèles de langage pour le calcul et le contexte.
Vector database | Base de données spécialisée dans le stockage et la recherche de représentations vectorielles (embeddings), notamment pour le RAG.
Workflow | Séquence structurée d’actions automatisées, généralement déterministe, par opposition à un agent autonome.

</body></html><!--EndFragment-->
</body>
</html>

