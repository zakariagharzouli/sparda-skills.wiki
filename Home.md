# SPARDA Skills

Compétences destinées aux agents qui travaillent avec SPARDA en local. **sparda-build** explique comment préparer et compiler un backend. **sparda** décrit l’utilisation du graphe, du moteur de preuve et du runtime local.

## Installer dans Claude Code

Dans la session Claude Code, enregistrer le catalogue puis installer le plugin.

~~~text
/plugin marketplace add zakariagharzouli/sparda-skills
/plugin install sparda@residual-labs
~~~

Le moteur d’analyse est distribué sous le nom `sparda-mcp`. Dans un terminal à la racine du backend voulu, `npx sparda-mcp --help` affiche les commandes du moteur. Lancer d’abord la compilation décrite dans le guide de construction et contrôler le périmètre du résultat avant d’interpréter un verdict.

## Choisir une compétence

- [Construire le graphe avec sparda-build](https://github.com/zakariagharzouli/sparda-skills/blob/master/SKILL-BUILD.md). Installation, compilation et préparation du contexte local.
- [Interpréter et utiliser le graphe avec sparda](https://github.com/zakariagharzouli/sparda-skills/blob/master/SKILL.md). Commandes de preuve, lecture des rapports et protocole d’écritures du runtime.
- [Dépôt du moteur](https://github.com/zakariagharzouli/sparda) · [Paquet npm](https://www.npmjs.com/package/sparda-mcp) · [README du plugin](https://github.com/zakariagharzouli/sparda-skills/blob/master/README.md)

**English.** Install the marketplace and the SPARDA plugin in Claude Code. Use the build skill for setup and the SPARDA skill to interpret evidence and operate the runtime within the supported scope.
