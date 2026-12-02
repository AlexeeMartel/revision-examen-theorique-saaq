# Révision pour l’examen théorique de la SAAQ (permis classe 5)

Les **376 questions du jeu-questionnaire officiel de la SAAQ**, avec leurs illustrations et leurs explications, dans une app faite pour étudier. En prime, **581 panneaux de signalisation** et **18 marques sur la chaussée** du ministère des Transports du Québec. Les questions que tu rates reviennent jusqu’à ce que tu les maîtrises, et tu sais à tout moment où tu en es dans chaque partie de l’examen.

**Utiliser l’app en ligne : https://alexeemartel.github.io/revision-examen-theorique-saaq/**

Gratuit, sans compte, rien à installer. Ça marche aussi sur téléphone.

![Aperçu de l’app : une question illustrée sur l’autobus scolaire, avec la bonne réponse en vert](docs/apercu.jpg)

## Pourquoi pas juste le jeu-questionnaire de la SAAQ?

Le jeu-questionnaire de la SAAQ est la meilleure source de questions : ce sont les siennes. Mais il est conçu pour se tester, pas pour étudier. Cette app reprend exactement les mêmes questions et ajoute ce qui manque pour réviser.

| | Jeu-questionnaire de la SAAQ | Cette app |
|---|---|---|
| **Les questions** | Des séries de 30 tirées au hasard. Il a fallu des dizaines de séries pour voir les 377 au moins une fois. | Les 376 au même endroit, avec le compte de celles que tu n’as jamais vues. |
| **Tes erreurs** | Chaque série repart de zéro. | Une question ratée revient quelques cartes plus loin, jusqu’à ce que tu la maîtrises. |
| **Ton avancement** | Le résultat de la série en cours. | Ta maîtrise de chaque partie de l’examen, mise à jour à chaque réponse. |
| **Entre 2 séries** | Terminer le test, passer le questionnaire statistique, revenir au choix de catégorie. | Pas de pause : la question suivante arrive tout de suite. |
| **L’examen blanc** | Une catégorie à la fois. | 30 questions des 3 parties, avec un résultat par partie et le repère de 75 %. |

En pratique, tu couvres toute la matière plus vite, tu passes ton temps sur ce que tu ne sais pas encore, et tu sais quand tu peux passer l’examen.

## Pourquoi j’ai fait cette app

Je l’ai créée pour réviser la veille de mon propre examen théorique, parce que le jeu-questionnaire ne me permettait pas d’étudier comme j’en avais besoin. J’ai eu 100 %, en 14 minutes. Je la partage pour que ça serve à d’autres.

## Ce que contient l’app

| Section | Cartes |
|---|---|
| Code de la sécurité routière (avec les mises en situation illustrées) | 85 |
| Signalisation routière | 60 |
| Conduite et sécurité | 231 |
| Panneaux de danger (jaunes) | 125 |
| Panneaux de prescription | 159 |
| Panneaux de travaux (orange) | 155 |
| Panneaux d’indication (verts, bleus, bruns) | 142 |
| Marques sur la chaussée | 18 |
| Symboles des illustrations d’examen (Guide visuel de la SAAQ) | 18 |

Chaque question vient avec la bonne réponse et l’explication officielle de la SAAQ. Les 3 premières sections correspondent aux 3 parties de l’examen théorique.

Pour chaque panneau ou marque, tu choisis sa signification parmi 4 réponses qui se ressemblent. Après ta réponse, l’app montre 2 voisins côte à côte, pour que tu apprennes à les distinguer. Les panneaux et les marques ne font pas partie de l’examen blanc, qui reste fidèle aux 3 parties de la SAAQ.

## Les 4 modes de révision

- **Réviser** : l’algorithme choisit la prochaine carte selon ce que tu maîtrises.
- **Nouvelles questions d’abord** : les cartes jamais vues en priorité, avec de temps en temps une erreur récente à revoir.
- **Mes points faibles** : seulement les cartes ratées ou devinées.
- **Examen blanc** : 30 questions, 10 par partie, sans correction avant la fin. Le résultat est donné par partie, comme à la SAAQ.

## Comment fonctionne la répétition

Après chaque bonne réponse, tu indiques comment tu l’as trouvée : coup de chance, hésitation ou facile. Une mauvaise réponse remet la carte à « À revoir ».

- Une carte à revoir revient après 3 autres cartes, et elle est tirée 14 fois plus souvent qu’une carte maîtrisée.
- Une carte maîtrisée attend au moins 50 cartes avant de revenir.
- Quand tu as beaucoup de points faibles, l’app ralentit l’arrivée des nouvelles questions.
- Après chaque symbole du Guide visuel, l’app montre les symboles voisins pour t’aider à les distinguer (soleil éblouissant ou non, feux de croisement ou de route, etc.).

Raccourcis clavier : `1` à `4` (ou `A` à `D`) pour répondre, `1` `2` `3` pour ta confiance, `Entrée` pour continuer.

## L’examen théorique de la SAAQ en bref

D’après la [page officielle de la SAAQ](https://saaq.gouv.qc.ca/permis-conduire/obtenir-permis/auto-classe-5) :

- 3 parties : le Code de la sécurité routière, la signalisation, et les comportements et techniques de conduite.
- Uniquement des questions à choix multiple, dont plusieurs mises en situation illustrées.
- Il faut **75 % dans chacune des 3 parties**. En cas d’échec, il faut attendre 28 jours et reprendre seulement les parties échouées.
- L’examen dure entre 30 et 60 minutes et coûte 13,50 $. La carte de crédit n’est pas acceptée.
- Il faut détenir un permis d’apprenti conducteur depuis au moins 10 mois.

Vérifie toujours ces informations sur le site de la SAAQ, qui a préséance.

## Utiliser l’app sur ton ordinateur

Télécharge le projet (bouton **Code**, puis **Download ZIP**), décompresse-le et ouvre `index.html` dans ton navigateur. Ta progression est enregistrée dans ton navigateur seulement : rien n’est envoyé nulle part.

## Comment la banque de questions a été construite

Les questions ont été recueillies en répondant au [jeu-questionnaire sur la sécurité routière](https://testdeconnaissances.saaq.gouv.qc.ca) de la SAAQ, une série à la fois, à rythme humain, jusqu’à ce que plusieurs séries de suite n’apportent plus aucune question nouvelle dans chaque catégorie. Le site contient 377 questions pour l’auto. L’une d’elles est publiée en double (même texte, même image), d’où les 376 de l’app.

Chaque bonne réponse a été contrôlée. Sur le site de la SAAQ, la bonne réponse porte toujours le plus petit numéro interne de la question, et les 377 questions respectent cette règle.

## Sources et droits

Questions, explications et illustrations : © Société de l’assurance automobile du Québec, tirées du [jeu-questionnaire sur la sécurité routière](https://testdeconnaissances.saaq.gouv.qc.ca) et du [Guide visuel pour les examens théoriques](https://saaq.gouv.qc.ca/blob/saaq/documents/publications/guide-visuel-examens-theoriques.pdf). Elles sont reproduites sans modification et sans but commercial, comme le permet la [politique de droits d’auteur de la SAAQ](https://saaq.gouv.qc.ca/droits-auteur).

Panneaux de signalisation et marques sur la chaussée : © Gouvernement du Québec, 2026. Les panneaux sont tirés des affiches [La signalisation routière au Québec](https://www.quebec.ca/transports/circulation-securite-routiere/signalisation-routiere/panneaux) (avril 2026), et les marques, du [Répertoire des dispositifs de signalisation routière du Québec](https://www.rsr.transports.gouv.qc.ca/). Ils sont reproduits avec l’autorisation du ministère des Transports et de la Mobilité durable, reçue le 2 décembre 2026.

Ce projet est indépendant et n’est affilié ni à la SAAQ ni au ministère des Transports. La SAAQ précise que son jeu-questionnaire n’est pas une réplique de l’examen théorique : pour te préparer, consulte aussi le *Guide de la route* et *Conduire un véhicule de promenade*, offerts gratuitement sur son site.

Le code de l’app est sous [licence MIT](LICENSE). Cette licence ne s’applique pas au contenu de la SAAQ ni aux panneaux et marques du gouvernement du Québec.
