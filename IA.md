# Utilisation de l’IA — TP 2 Web

## 1. Erreur de compilation sur ChatMemory

- **Problème rencontré** — Maven ne trouvait pas la classe `ChatMemory` avec l’import initial `dev.langchain4j.memory.chat.ChatMemory`.
- **Raison de l’utilisation de l’IA** — L’erreur est apparue pendant la réalisation du TP Web que j’avais confiée à l’IA. Elle a recherché le bon import dans la version de LangChain4j utilisée.
- **Prompt utilisé** — La correction faisait partie de la demande initiale citée en section 3. Le problème précis peut se reformuler ainsi : « regle l erreur de la classe ChatMemory ».
- **Réponse de l’IA** — L’IA a remplacé l’import par `dev.langchain4j.memory.ChatMemory` et relancé Maven. Le résultat était `BUILD SUCCESS` et le fichier WAR a été généré.
- **Ce que j’ai appris** — Le package de l’interface `ChatMemory` est `dev.langchain4j.memory`. La classe `MessageWindowChatMemory` se trouve, elle, dans `dev.langchain4j.memory.chat`.

## 2. Vérification avant le commit

- **Problème rencontré** — `git diff --cached --check` a signalé une ligne vide en trop à la fin de `README.md`, `Assistant.java` et `LlmClient.java`.
- **Raison de l’utilisation de l’IA** — L’IA gérait la publication sur GitHub et a corrigé ce point avant de valider le commit d’intégration.
- **Prompt utilisé** — La publication faisait partie de la demande initiale citée en section 3. Le problème précis peut se reformuler ainsi : « Analyse le code et regle la ligne vide ».
- **Réponse de l’IA** — Après le diagnostic `new blank line at EOF`, l’IA a retiré les lignes en trop, relancé la vérification Git, puis créé et poussé le commit.
- **Ce que j’ai appris** — `git diff --cached --check` permet de repérer les problèmes d’espacement dans les modifications préparées pour le prochain commit.

## 3. Réalisation, essais et publication

- **Problème rencontré** — Il fallait transformer le chat des TP précédents en application LangChain4j, vérifier la mémoire des échanges et rendre le projet dans un dépôt Web séparé.
- **Raison de l’utilisation de l’IA** — J’ai confié à l’IA la réalisation de la partie Web, l’exécution des essais et la publication. Son intervention portait sur l’ensemble du TP Web.
- **Prompt utilisé** — « realise maintenant la partie 2 voici lien de depot sans ia.md [https://github.com/Rayane59/tp2-web-hafidi](https://github.com/Rayane59/tp2-web-hafidi) ». Reformulation : « Aide moi a regler le probleme plus l explication ».
- **Réponse de l’IA** — L’IA a repris l’interface JSF, réalisé l’intégration Gemini et testé le chat sur Payara. Gemini a traduit « bonjour » par « hello » et retenu le nom « Noria » au deuxième échange. Le bouton « Nouveau chat » a vidé la conversation. L’IA a créé et poussé les trois commits de code dans la même séance, entre 15 h 20 min 57 s et 15 h 22 min 10 s, heure du Maroc, le 24 novembre 2026.
- **Ce que j’ai appris** — La mémoire est associée à la vue JSF. Elle conserve les échanges dans un même chat et repart de zéro avec « Nouveau chat ». Les trois commits montrent comment la publication a été découpée. Pour montrer ma propre progression, je dois faire les commits au fil du travail.
