<html>
Les objectifs de ce lexique sont de :

*  connaître le vocabulaire de base pour s’acculturer à l intelligence artificielle
*  pouvoir suivre des formations liées à l’IA . 

Il est à noter que le format tableau a été préféré pour une lisibilité optimale et adapté. 

Les définitions sont concises et que le lexique  a été créé par une IA (Perplexity)	

text
# Voici le glossaire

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

> **Usage RAG** : Copie ce markdown dans `glossaire_ai_geomatique.md` puis chunk par ligne pour PostGIS/pgvector.