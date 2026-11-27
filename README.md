# Global Market Intelligence (GMI)

Collection de workflows **n8n** pour la collecte et l’analyse d’informations de marché, la production de rapports et leur diffusion. Les fichiers `GMI_*.json` sont des exports de workflows à importer dans n8n ; ce dépôt n’est pas une application autonome.

> **À vérifier avant toute mise en production :** les exports référencent des workflows et des Data Tables propres à une instance n8n. Configurez les identifiants dans n8n et vérifiez les références, les autorisations et les données de chaque environnement avant l’activation.

## Parcours principal

`GMI_01_INTERFACE_ET_REQUETES` est le point d’entrée pour les requêtes. Le workflow orchestre ensuite les étapes spécialisées, puis prépare et enregistre le rapport. Des workflows complémentaires couvrent les réponses rapides, l’administration et le canal WhatsApp.

| Fichier | Rôle indiqué par le nom du workflow |
| --- | --- |
| `GMI_01_INTERFACE_ET_REQUETES.json` | Interface et orchestration des requêtes |
| `GMI_02_COLLECTE_FINANCIERE.json` | Collecte financière |
| `GMI_03_COLLECTE_ECONOMIQUE.json` | Collecte économique |
| `GMI_04_GLOBAL_EVENT_SCANNER.json` | Recherche d’événements mondiaux |
| `GMI_05_DEEPSEEK_CENTRAL_ENGINE.json` | Moteur DeepSeek |
| `GMI_06_SOURCE_VERIFICATION.json` | Vérification des sources |
| `GMI_07_TEMPORAL_ANALYSIS.json` | Analyse temporelle |
| `GMI_08_FACTORS_ENGINE_100.json` | Évaluation des facteurs |
| `GMI_09_FUNDAMENTAL_ANALYSIS.json` | Analyse fondamentale |
| `GMI_10_TECHNICAL_ANALYSIS.json` | Analyse technique |
| `GMI_11_CONTRADICTION_ENGINE.json` | Détection des contradictions |
| `GMI_12_P1_P2_CALCULATOR.json` | Calcul P1/P2 |
| `GMI_13_HISTORICAL_PROBABILITIES.json` | Probabilités historiques |
| `GMI_14_REPORT_GENERATOR.json` | Génération de rapports |
| `GMI_15_DATA_STORAGE.json` | Stockage des données |
| `GMI_16_QUOTA_MONITORING.json` | Suivi des quotas |
| `GMI_17_CONFIGURATION_MANAGER.json` | Gestion de configuration |
| `GMI_18_WHATSAPP_BUSINESS.json` | Réception et réponse via WhatsApp Business |

## Installation et import

1. Utilisez une instance n8n compatible avec les types de nœuds employés par les exports.
2. Importez les fichiers JSON dans n8n. Pour le parcours complet, importez d’abord les workflows spécialisés, puis l’interface et les workflows qui les appellent.
3. Dans n8n, configurez les identifiants requis par les intégrations utilisées. Ne placez pas de secrets dans les exports ou dans Git.
4. Recréez ou adaptez les Data Tables référencées par les workflows (par exemple les tables de paramètres, de facteurs, d’état des services et de rapports).
5. Vérifiez les références des sous-workflows, les chemins de webhook, les paramètres d’accès et les valeurs de configuration pour votre instance.
6. Lancez des tests avec des données non sensibles et confirmez les résultats avant d’activer les webhooks ou les workflows de production.

## Organisation du dépôt

- `GMI_01` à `GMI_18` : exports n8n des workflows.
- `RESPÈTE MW01 – Brouillon du catalogue de facteurs.json` : fichier de brouillon conservé à la racine ; son statut et son usage restent à confirmer.

## Contrôles recommandés avant publication

- Valider que chaque fichier est un JSON bien formé et qu’il s’importe dans la version n8n ciblée.
- Vérifier les dépendances, les identifiants de Data Tables et les références de sous-workflows dans l’instance cible.
- Utiliser uniquement des identifiants stockés dans le gestionnaire de credentials n8n ; examiner les exports avant de les partager.
- Documenter les sources de données, les limites d’utilisation et les tests réalisés pour chaque intégration.
- Ne pas considérer les analyses ou probabilités produites comme une garantie de résultat financier.
