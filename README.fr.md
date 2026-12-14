[English](README.md)

# Veille outils

Un plugin Claude Code qui guette les nouveaux outils utiles à vos projets. Chaque semaine, Claude parcourt votre dossier de projets, cherche les skills, plugins, serveurs MCP, librairies et services qui pourraient leur servir, et dépose 6 à 10 propositions vérifiées sur une page privée de claude.ai.

Pour chacune, vous cliquez **Approfondir** ou **Rejeter**. Un approfondissement est une analyse détaillée (intégration dans votre projet, prix, risques, recommandation), rédigée par une tâche quotidienne. Les rejets ne reviennent plus, et vos notes orientent les passages suivants.

Claude n'installe, n'achète et ne configure **rien**. Il propose, vous décidez.

Une réalisation de [Crystal Trois](https://crystal-trois.com), société d'accompagnement à la transformation IA orientée fonds, dirigeants et comex.

Nos autres réalisations :

- [Ideat-IA](https://ideat-ia.com) : aide à la décision par un collège d'experts tenus par plusieurs IA
- [Partie Adverse](https://partie-adverse.com) : préparation d'une issue amiable à un litige par des IA qui confrontent les deux camps
- [Accessibility Sentinel](https://accessibility-sentinel.com) : recherche et audit en accessibilité numérique (RGAA et WCAG)
- [Tradeshow Video Player](https://video-player.crystal-trois.com) : lecteur vidéo autonome pour salons, musées et halls d'accueil
- [Listen AI Pro](https://listen-ai-pro.com) : transcription de réunions avec l'IA de votre choix

## Ce qu'il faut

- L'application **Claude desktop** (onglet Code) avec un abonnement claude.ai qui inclut les Artifacts.
- La recherche web. La commande `gh` est recommandée.

## Installation

```bash
claude plugin marketplace add Crystal-Trois/tool-watch
```

```bash
claude plugin install tool-watch@tool-watch
```

Ouvrez ensuite une nouvelle session dans l'onglet Code et écrivez :

> Installe la veille outils

Claude pose quelques questions (langue, dossier de projets, centres d'intérêt, horaires), puis crée vos réglages dans `~/.tool-watch/`, votre page privée et deux tâches planifiées.

**Passez ensuite les deux tâches en mode de permission Auto** (ouvrir la tâche, Edit). En mode par défaut, un passage attend votre accord et peut échouer. Claude ne fait pas ce changement à votre place.

## Bon à savoir

- Les tâches planifiées tournent quand l'application Claude est ouverte ; un passage manqué part au lancement suivant.
- Chaque passage hebdomadaire fait de nombreuses recherches web et compte dans la consommation de votre abonnement.
- Le mode Auto laisse les tâches agir sans demander. Elles lisent des pages web : la skill impose à Claude de les traiter comme des données et de ne rien installer, mais aucune consigne n'est une garantie absolue. Autorisez en connaissance de cause.

## Mises à jour

```bash
claude plugin marketplace update tool-watch
```

```bash
claude plugin update tool-watch@tool-watch
```

## Vie privée

Le plugin ne contient aucune donnée personnelle. Vos réglages et l'inventaire de vos projets restent dans `~/.tool-watch/`. Les propositions, vos décisions et les noms de vos projets avec leurs thèmes sont stockés dans la base de votre page claude.ai, visible de vous seul tant que vous ne la partagez pas.

## Licence

MIT
