# Sujet_Greentech_S3 : performance énergétique des logements des 20 villes les plus peuplées de France

Projet Power BI de la SAE Reporting (IUT SD2, semestre 3), pour le client fictif GreenTech Solutions qui travaille avec Enedis. Le rapport compare les diagnostics de performance énergétique (DPE) des logements neufs et existants de 20 grandes villes françaises : consommation, classes DPE, passoires thermiques, coûts et émissions.

## Liens

- Espace de travail Power BI : [app.powerbi.com](https://app.powerbi.com/groups/99875df5-f940-40c3-a755-5590a6eac0bd/list?experience=power-bi). Le professeur y a accès en administrateur.
- Vidéo de présentation (5 min) : [youtu.be/TlSQrbT9J8k](https://youtu.be/TlSQrbT9J8k)
- Maquette Canva : [canva.link/8imhljxqewrupml](https://canva.link/8imhljxqewrupml)

## Données

Les DPE viennent de la base publique de l'ADEME : [dpe03existant](https://data.ademe.fr/datasets/dpe03existant) pour les logements existants et [dpe02neuf](https://data.ademe.fr/datasets/dpe02neuf) pour les logements neufs. Ils couvrent les diagnostics réalisés depuis juillet 2021. Les DPE des 20 villes sont réunis dans deux fichiers, `dpe_existant.csv` et `dpe_neuf.csv`, déposés sur le SharePoint de l'équipe. Power Query les lit directement, sans API externe. Les informations des villes (région, zone Nord/Sud, population) sont saisies dans Power Query.

Les villes sont les 20 communes les plus peuplées selon l'INSEE (populations légales 2021) : Paris, Marseille, Lyon, Toulouse, Nice, Nantes, Montpellier, Strasbourg, Bordeaux, Lille, Rennes, Toulon, Reims, Saint-Étienne, Le Havre, Villeurbanne, Dijon, Angers, Grenoble et Nîmes. Nîmes (21e) remplace Saint-Denis de La Réunion, qui n'a que 56 DPE. Les arrondissements de Paris, Marseille et Lyon sont rattachés à leur commune.

Après nettoyage, le modèle contient 2 917 510 logements : 2 766 959 existants et 150 551 neufs.

## Contenu du dépôt

Tous les fichiers du rendu sont à la racine du dépôt :

- [`Documentation_technique.pdf`](Documentation_technique.pdf) : la documentation technique.
- [`Documentation_fonctionnelle.pdf`](Documentation_fonctionnelle.pdf) : la documentation fonctionnelle.
- [`Maquette_SAE_PowerBI .pdf`](Maquette_SAE_PowerBI%20.pdf) : la maquette faite sur Canva.
- [`SAE_PowerBI_Video_Presentation.mp4`](SAE_PowerBI_Video_Presentation.mp4) : la vidéo de présentation, la même que sur YouTube.
- [`GreenTech.pbix`](GreenTech.pbix) : le rapport Power BI, à ouvrir avec Power BI Desktop.

Les fichiers de DPE ne sont pas dans le dépôt, car ils dépassent la limite de 100 Mo de GitHub. Ils restent sur le SharePoint.

## Ouvrir et actualiser le rapport

1. Ouvrir `GreenTech.pbix` dans Power BI Desktop.
2. Cliquer sur Accueil > Actualiser. Power Query lit les deux CSV sur SharePoint et demande une connexion avec le compte Microsoft de l'université.
3. Pour lire les fichiers depuis un dossier local, mettre son chemin dans le paramètre `Source_DPE` : Accueil > Transformer les données > Gérer les paramètres.
4. Vérifier les chiffres affichés. Sans filtre, on doit lire 204,8 kWh/m²/an en moyenne, 9,1 % de passoires (F-G) et environ 1 036 € par an.

## Le rapport

Le modèle est en étoile : une table de faits `Faits_DPE` (un DPE par ligne) et quatre dimensions (ville, date, classe DPE, type de logement), plus une table des 13 régions pour la carte. Il contient 34 mesures DAX courtes, toutes utilisées par le rapport.

Cinq pages sont accessibles par le menu de gauche :

1. Vue globale par région : chiffres clés, carte des régions, matrice Région > Ville, classes DPE, part de neuf et d'existant.
2. Ville contre ville : comparaison de deux villes au choix.
3. Neuf vs existant : écart de consommation et classes du neuf et de l'existant.
4. Nord vs Sud : comparaison des villes de part et d'autre du 46e parallèle, par saison.
5. Classement des villes : classement selon l'indicateur choisi, les 5 premières en rouge et les 5 dernières en vert.
Deux pages cachées complètent le rapport : la Fiche ville, ouverte par extraction (clic droit > Extraire), et une info-bulle affichée au survol d'une ville.

La sécurité au niveau des lignes définit deux rôles : Admin voit les 20 villes, et un Responsable de région ne voit que les villes de sa région.

Couleurs : bleu Enedis `#1423DC`, bleu nuit `#0B1460`, vert clair `#96CD32`, aussi utilisé pour les titres de page.

## Équipe

Groupe SAE : FRANCISCO Adonai, KRAOUCHI Ilyes, ARIOUA Badis 
