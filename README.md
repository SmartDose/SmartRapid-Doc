# SmartRapid-Doc — documentation utilisateur et ressources visuelles

Dépôt documentaire de l'écosystème SmartDose : [SmartDose/SmartRapid-Doc](https://github.com/SmartDose/SmartRapid-Doc), branche `main`, commit de référence `3d19c7c389dd914ff50a5c9daef7ea0b542d9f26`.

Ce dépôt conserve un guide d'utilisation illustré de SmartRapid T90 ainsi que des ressources visuelles SmartDose et SmartControl. Il ne contient pas, à cette révision, le code des applications ni un moteur d'analyse d'images. Le code consolidé de SmartRapid est dans [SmartDose/SmartRapid](https://github.com/SmartDose/SmartRapid) (`main`, et non sa branche par défaut master).

Documentation révisée le 23 décembre 2026 à partir du README d'origine et de l'inventaire Git. Aucune image n'a été inspectée visuellement, aucune machine n'a été connectée et aucun parcours opérateur n'a été rejoué. Les étapes ci-dessous conservent le guide original ; l'interface d'une version installée peut différer.

## 1. Organisation

| Chemin | Contenu observé |
| --- | --- |
| `README.md` | Guide SmartRapid : démarrage, connexion, tableau de bord, remplissage, scan, production et reproduction ciblée. |
| `SmartRapid/Images/` | Neuf fichiers : huit PNG et un GIF de démonstration. |
| `SmartDose/Images/` | Six fichiers de marque : SmartAuto, SmartDose et SmartFelix, chacun en PNG et ICO. |
| `SmartControl/Images/Counter/` | Une visualisation de prédiction et onze images numérotées d'objets détectés. |
| `SmartControl/Images/Analyzer/.folder` | Fichier de maintien de dossier ; aucun autre contenu Analyzer à cette révision. |
| `SmartControl/Images/Identifier/.folder` | Fichier de maintien de dossier ; aucun autre contenu Identifier à cette révision. |
| `SmartControl/Images/Counter/.folder` | Fichier de maintien de dossier. |

Aucun manifeste de compilation, projet .NET, site statique, fichier d'installation ou workflow CI n'apparaît dans l'arbre. Le README est le point d'entrée ; GitHub rend le Markdown et les images.

## 2. Guide opérateur SmartRapid T90

### Démarrage et connexion

Le logiciel a été conçu pour piloter la machine ensacheuse SmartRapid T90 depuis une interface tactile épurée. Selon le guide historique :

1. Mettre la machine en service conformément à ses instructions avant de lancer SmartRapid.
2. Vérifier la liaison PC-machine par connecteur USB A vers USB B.
3. Lancer l'application SmartRapid. Un signal sonore peut indiquer l'initialisation du plateau lorsque la connexion est correctement établie.
4. Vérifier la présence de l'interface principale, l'état machine et la disponibilité. Le logiciel est alors destiné à recevoir les ordres par API REST ou connexion TCP.

Ne pas considérer le seul signal sonore comme une validation de sécurité, de température ou de conformité de la production. Les pilotes, profils, ports et procédures spécifiques dépendent de la version et du matériel.

### Interface principale

![Interface principale annotée](SmartRapid/Images/IMG_MainScreen_Annoted.png)

| Repère du guide | Fonction |
| --- | --- |
| 1 — Play | Accès à l'assistant de remplissage ; grisé en l'absence d'ordre reçu. |
| 2 — Prescriptions | Liste des spécialités, quantité totale, unités et fractions. |
| 3 — Ordres | Identifiant et nom du patient pour chaque ordre de production en cours. |
| 4 — Historique | Consultation des productions effectuées. |
| 5 — Layout designer | Conception visuelle du layout imprimé sur les sachets. |
| 6 — Paramètres | Configuration du logiciel et de la machine. |
| 7 — SmartFelix | Accès à l'écosystème SmartAssist / SmartControl lorsqu'un équipement compatible est présent. |
| 8 — Température | Température des mâchoires de scellage, en bas à droite. |

![Interface principale sans annotations](SmartRapid/Images/IMG_MainScreen.png)

Le tableau de bord permet de vérifier que l'ordre affiché correspond à celui attendu avant d'ouvrir l'assistant. Les exemples du guide original (patient de démonstration, médicaments génériques) n'ont pas vocation à servir de données de production.

### Interface de remplissage

![Interface de remplissage annotée](SmartRapid/Images/IMG_FillingScreen_Annoted.png)

Le guide décrit le plateau T90 sous la forme d'une grille de **6 lignes de 15 cellules**, soit 90 cellules. Cette géométrie s'applique au modèle documenté ; ne pas la transposer aux variantes Mini sans contrôle.

Quatre orientations de remplissage sont documentées, à configurer dans les paramètres :

- Gauche à droite, du bas vers le haut.
- Droite à gauche, du bas vers le haut.
- Gauche à droite, du haut vers le bas.
- Droite à gauche, du haut vers le bas.

Les patients à produire se trouvent dans le tableau supérieur gauche (2). La sélection d'un patient charge les médicaments du tableau inférieur gauche (3). Le guide historique signale un texte rouge pour les médicaments externes et vert pour les médicaments si besoin. La grille virtuelle colore en orange les cellules à remplir pour la spécialité sélectionnée et indique la quantité attendue dans chaque cellule.

Vérifier l'orientation, le patient, la spécialité, les quantités et le plateau physique conformément à la procédure locale. La couleur affichée représente un état logiciel, elle ne suffit pas à démontrer la conformité du remplissage physique.

### Scan et traçabilité

Une fois le remplissage physique contrôlé, le bouton « Remplir » (4) ouvre l'écran de saisie/scan de la boîte.

![Écran de scan](SmartRapid/Images/IMG_ScanScreen.png)

Le guide décrit la saisie des informations de traçabilité puis la validation. Après validation, la ligne du médicament devient verte ; en sélectionnant de nouveau cette spécialité, les cellules correspondantes sont également indiquées comme remplies.

![Médicament rempli](SmartRapid/Images/IMG_FillingScreen_FilledPill.png)

![État du plateau après remplissage](SmartRapid/Images/IMG_FillingScreen_FilledPill2.png)

En cas d'incohérence de quantité, de scan impossible ou de différence entre l'état physique et l'écran, utiliser la procédure de correction du site avant de poursuivre. Ne pas inventer de données de traçabilité pour débloquer une production.

### Lancement et suivi

Quand toutes les spécialités ont été traitées selon le parcours logiciel, le bouton « Remplir » change d'aspect et présente l'icône Play. Le guide prévoit une barre de progression et l'affichage de l'état machine en bas de l'écran (5).

![Séquence de production](SmartRapid/Images/IMGF_ProductionSequence.gif)

Avant envoi réel, confirmer les contrôles requis par la machine et le site. En cas d'arrêt ou d'anomalie, vérifier l'état physique de l'automate et des sachets avant une nouvelle commande. Le GIF illustre le parcours historique ; il n'est pas une procédure de sécurité.

### Renvoyer des sachets spécifiques

Le guide décrit le bouton « Renvoyer des sachets spécifiques » (7), dans la partie supérieure gauche du parcours de remplissage. Il ouvre la fenêtre de sélection des sachets par jour et heure de prise.

![Filtre des sachets](SmartRapid/Images/IMG_FilterPouchesScreen.png)

Sélectionner les sachets concernés, puis « Charger la sélection » pour revenir à l'écran de remplissage. Le guide indique que les cellules ciblées deviennent violettes.

![Remplissage ciblé](SmartRapid/Images/IMG_FillingCustomPouchesScreen.png)

Avant de relancer une partie de production, rapprocher la sélection et les sachets réellement produits, conformément à la procédure locale de réconciliation. Cette fonction ne garantit pas à elle seule l'absence de doublons.

## 3. Ressources graphiques et périmètre SmartControl

Les ressources suivantes sont présentes à la révision documentée. Le contenu exact et les droits des images n'ont pas été inspectés.

| Ressource | Chemin relatif |
| --- | --- |
| SmartAuto | `SmartDose/Images/SmartAuto.png`, `SmartDose/Images/SmartAuto.ico` |
| SmartDose | `SmartDose/Images/SmartDose.png`, `SmartDose/Images/SmartDose.ico` |
| SmartFelix | `SmartDose/Images/SmartFelix.png`, `SmartDose/Images/SmartFelix.ico` |
| Visualisation compteur | `SmartControl/Images/Counter/prediction_visual.png` |
| Objets détectés | `SmartControl/Images/Counter/detected_objects/object_1_Pill.jpg` à `object_11_Pill.jpg` |
| Analyzer et Identifier | Dossiers réservés via `.folder`, sans guide technique ni source à cette révision. |

La présence d'une visualisation de prédiction et de fichiers nommés Pill ne démontre ni les performances du modèle, ni une validation de comptage. Le dépôt ne contient pas l'algorithme, ses paramètres, un jeu de données qualifié ou un protocole de mesure. Pour documenter SmartControl, obtenir les sources et critères de qualification de l'application correspondante.

## 4. Consultation et contribution

Prérequis : un navigateur ou lecteur Markdown affichant les images, un accès autorisé au dépôt et éventuellement Git pour travailler sur une copie. Aucun SDK ni base de données n'est requis pour consulter ce dépôt.

Procédure proposée (non exécutée pour ce guide) :

```powershell
git clone --branch main https://github.com/SmartDose/SmartRapid-Doc.git
Set-Location SmartRapid-Doc
git rev-parse HEAD
git status --short
```

Ouvrir ensuite `README.md` sur GitHub ou dans un éditeur Markdown. Les chemins d'images sont relatifs au README et sensibles à la casse sur les serveurs. Le guide historique utilisait des URLs absolues vers l'ancien emplacement `Objectif-PDA/SmartRapid-Doc` ; elles ont été remplacées par les chemins relatifs effectivement présents dans la révision pour conserver le rendu lorsque le dépôt change d'organisation. Le rendu final sur GitHub doit être vérifié après intégration.

Pour mettre à jour le guide :

1. Identifier la version, le profil matériel et le commit de SmartRapid documentés.
2. Comparer les écrans et parcours à une installation de recette, sans données personnelles.
3. Préparer des captures anonymisées et annotées, conserver des noms cohérents et mettre à jour les légendes.
4. Vérifier les références relatives, les accents, la lisibilité et la cohérence des repères.
5. Soumettre les modifications à relecture technique et opérateur ; faire valider les procédures par les responsables habilités.

## 5. Build, publication et retour arrière

Ce dépôt ne nécessite aucun build, processus d'exécution ou serveur applicatif observé. La publication du guide peut se faire par rendu natif de Markdown sur GitHub, sans exécuter SmartRapid. Une exportation PDF ou un site de documentation éventuel doit être traité comme un nouvel artefact avec son propre processus de validation.

En cas de modification, sauvegarder la révision source et les ressources visuelles, contrôler le rendu et les liens avant publication, conserver les références historiques utiles. Si un lien ou une procédure devient incorrecte, revenir à la dernière version documentaire validée via une correction Git traçable, sans réécrire l'historique déjà partagé.

Configuration et sécurité : aucun paramètre d'application, identifiant, secret ou valeur de configuration n'est nécessaire pour lire le guide. Ne pas publier de captures non contrôlées contenant noms de patients, identifiants, médicaments associés, données de traçabilité réelles, adresses réseau ou licences. Vérifier aussi les métadonnées des images et les droits d'usage des logos avant diffusion externe.

## 6. Vérification et dépannage

| Problème | Action |
| --- | --- |
| Image absente | Vérifier le fichier et sa casse dans Git, le chemin relatif et les droits d'accès au dépôt. |
| GIF illisible | Tester le rendu du navigateur ; utiliser une séquence de captures anonymisées si nécessaire. |
| Écran différent | Identifier la version de SmartRapid et le profil matériel avant de changer le guide. |
| Pas d'ordre/connexion | Consulter le README technique de SmartRapid, les journaux et la procédure machine ; ce dépôt ne fournit pas de service de diagnostic. |
| Capture ou donnée douteuse | Suspendre sa diffusion et faire vérifier son anonymisation et ses droits. |
| Guide SmartControl incomplet | Se référer aux projets sources concernés ; les dossiers Analyzer/Identifier ne constituent pas une documentation fonctionnelle. |

La vérification de cette restitution porte sur l'existence des chemins dans l'arbre Git et sur le contenu textuel du README d'origine. Le rendu visuel, l'exactitude des captures, les droits et la correspondance avec le code consolidé restent à qualifier. Les images historiques ne doivent pas être considérées comme une preuve d'exécution récente.

Voir `evidence.json` dans le dossier de restitution pour les sources et limites de l'analyse.
