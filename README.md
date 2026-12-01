# Révision pour l’examen théorique de la SAAQ (permis classe 5)

Une app gratuite pour réviser l’examen théorique de la SAAQ avec **les 376 questions du jeu-questionnaire officiel**, leurs illustrations et leurs explications. Elle fonctionne comme des cartes mémoire : les questions que tu maîtrises le moins reviennent plus souvent.

**Utiliser l’app en ligne : https://alexeemartel.github.io/revision-examen-theorique-saaq/**

Rien à installer, aucun compte, et ça marche aussi sur téléphone.

![Aperçu de l’app : une question illustrée sur l’autobus scolaire, avec la bonne réponse en vert](docs/apercu.jpg)

## Ce que contient l’app

| Section | Cartes |
|---|---|
| Code de la sécurité routière (avec les mises en situation illustrées) | 85 |
| Signalisation routière | 60 |
| Conduite et sécurité | 231 |
| Symboles des illustrations d’examen (Guide visuel de la SAAQ) | 18 |

Chaque question vient avec la bonne réponse et l’explication officielle de la SAAQ. Les 3 premières sections correspondent aux 3 parties de l’examen théorique.

## Les modes de révision

- **Réviser** : l’algorithme choisit la prochaine carte selon ce que tu maîtrises.
- **Nouvelles questions d’abord** : les cartes jamais vues en priorité, avec de temps en temps une erreur récente à revoir.
- **Mes points faibles** : seulement les cartes ratées ou devinées.
- **Examen blanc** : 30 questions, 10 par partie, sans correction avant la fin. Le résultat est donné par partie, comme à la SAAQ.

## Comment fonctionne la répétition

Après chaque bonne réponse, tu indiques à quel point tu étais sûr : coup de chance, hésitation ou facile. Une mauvaise réponse remet la carte à « À revoir ».

- Une carte à revoir revient après 3 autres cartes, et elle est tirée 14 fois plus souvent qu’une carte maîtrisée.
- Une carte maîtrisée attend au moins 50 cartes avant de revenir.
- Quand tu as beaucoup de points faibles, l’app ralentit l’arrivée des nouvelles questions.
- Après chaque symbole du Guide visuel, l’app montre les symboles voisins pour t’aider à les distinguer (soleil éblouissant ou non, feux de croisement ou de route, etc.).

Raccourcis clavier : `1` à `4` (ou `A` à `D`) pour répondre, `1` `2` `3` pour ta confiance, `Entrée` pour continuer.

## L’examen théorique de la SAAQ en bref

D’après la [page officielle de la SAAQ](https://saaq.gouv.qc.ca/permis-conduire/obtenir-permis/auto-classe-5) :

- 3 parties : le Code de la sécurité routière, la signalisation, et les comportements et techniques de conduite.
- Uniquement des questions à choix multiple, dont plusieurs mises en situation illustrées.
- Il faut **75 % dans chacune des 3 parties**. En cas d’échec, il faut attendre 28 jours et reprendre seulement les parties échouées.
- L’examen dure entre 30 et 60 minutes et coûte 13,50 $. La carte de crédit n’est pas acceptée.
- Il faut détenir un permis d’apprenti conducteur depuis au moins 10 mois.

Vérifie toujours ces informations sur le site de la SAAQ, qui a préséance.

## Utiliser l’app sur ton ordinateur

Télécharge le projet (bouton **Code**, puis **Download ZIP**), décompresse-le et ouvre `index.html` dans ton navigateur. Ta progression est enregistrée dans ton navigateur seulement : rien n’est envoyé nulle part.

## Comment la banque de questions a été construite

Les questions ont été recueillies en répondant au [jeu-questionnaire sur la sécurité routière](https://testdeconnaissances.saaq.gouv.qc.ca) de la SAAQ, une série à la fois, à rythme humain, jusqu’à ce que plusieurs séries de suite n’apportent plus aucune question nouvelle dans chaque catégorie. Le site contient 377 questions pour l’auto. L’une d’elles est publiée en double (même texte, même image), d’où les 376 de l’app.

Chaque bonne réponse a été contrôlée. Sur le site de la SAAQ, la bonne réponse porte toujours le plus petit numéro interne de la question, et les 377 questions respectent cette règle.

## Sources et droits

Questions, explications et illustrations : © Société de l’assurance automobile du Québec, tirées du [jeu-questionnaire sur la sécurité routière](https://testdeconnaissances.saaq.gouv.qc.ca) et du [Guide visuel pour les examens théoriques](https://saaq.gouv.qc.ca/blob/saaq/documents/publications/guide-visuel-examens-theoriques.pdf). Elles sont reproduites sans modification et sans but commercial, comme le permet la [politique de droits d’auteur de la SAAQ](https://saaq.gouv.qc.ca/droits-auteur).

Ce projet est indépendant et n’est pas affilié à la SAAQ. La SAAQ précise que son jeu-questionnaire n’est pas une réplique de l’examen théorique : pour te préparer, consulte aussi le *Guide de la route* et *Conduire un véhicule de promenade*, offerts gratuitement sur son site.

Le code de l’app est sous [licence MIT](LICENSE). Cette licence ne s’applique pas au contenu de la SAAQ.
