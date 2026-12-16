# Évaluer la faisabilité climatique du maïs : l'indicateur GICS et sa validation

*Synthèse bibliographique — projet fil rouge AgroParisTech / DESTIAG (PEPR TRACCS)*

---

## 1. Contexte et questionnement

Le maïs grain représente la deuxième grande culture française en surface après le blé ; il couvre environ 6 % de la surface agricole nationale, et la France en est le premier producteur européen (Caubel et al., 2017). Sa production se concentre dans deux bassins aux climats très différents : le Sud-Ouest, qui assure environ 60 % de la production, ainsi que le Nord-Est.

Le changement climatique modifie déjà les conditions de culture. En France, on constate une avancée des semis d'environ un mois entre 1970 et 2010, et des variétés plus tardives deviennent cultivables plus au nord (Caubel et al., 2017). Les projections annoncent en parallèle davantage de stress thermique et hydrique pendant la période de remplissage du grain.

Le démonstrateur DESTIAG, financé par le programme TRACCS, veut fournir aux semenciers un service climatique sur l'évolution des **aires de faisabilité du maïs en Europe** aux horizons 2030, 2050 et 2070 (Perez, 2026c). Les facteurs retenus sont strictement pédoclimatiques : les facteurs économiques, sociaux et politiques sont exclus. La faisabilité y est définie par trois composantes (Perez, 2026a) :

- la phénologie : le climat permettant d'atteindre la maturité physiologique ;
- les opérations agricoles : la faisabilité du semis et de la récolte ;
- l'absence de stress climatique pénalisant fortement la production.

Le rendement en lui-même est volontairement exclu de la définition.

La question qui structure cette synthèse est donc : **comment construire un indicateur de faisabilité climatique du maïs qui soit à la fois interprétable, validé sur des observations historiques et applicable aux projections climatiques ?**

Ce compte rendu contient cinq grandes étapes :
1. Les approches disponibles pour évaluer la faisabilité climatique (§2).
2. La méthode GICS, retenue par DESTIAG (§3), et son application au futur (§4).
3. Les limites du rendement comme référence de validation (§5).
4. Les premiers résultats de validation du GICS en France (§6).
5. Les pistes d'amélioration envisagées dans le projet (§7).

---

## 2. Indicateurs agroclimatiques ou modèles de culture

### 2.1 Les indicateurs agroclimatiques et écoclimatiques

Les indicateurs agroclimatiques permettent de résumer le climat sous une forme utile en agronomie : sommes de degrés-jours, nombre de jours de gel, cumul de pluie sur une période, etc. Ils sont très utilisés pour étudier l'effet du climat sur la productivité, la conduite des cultures ou la répartition des espèces (Caubel et al., 2015). Leur atout principal est leur sobriété : quelques variables météorologiques journalières suffisent, ce qui permet de mettre en place des études à grande échelle et sur de nombreux scénarios climatiques (Caubel et al., 2017).

Leur limite classique est de reposer sur des **périodes fixes du calendrier**, par exemple du 1er janvier au 31 juillet. Or la date de floraison, et donc la période de sensibilité à la chaleur, se déplace d'une année à l'autre avec les températures. C'est encore plus vrai dans un contexte soumis au changement climatique.

Holzkämper et al. (2013) ont donc proposé de calculer ces indicateurs **sur des phases phénologiques simulées** : ce sont les indicateurs « écoclimatiques ». Ils sont ensuite normalisés et agrégés en un indice d'aptitude du maïs grain en Suisse. Ce cadre est le point de départ direct du GICS (Caubel et al., 2015).

### 2.2 Les modèles de culture

Les modèles de culture dynamiques existants simulent la croissance de la plante et la formation du rendement selon un pas de temps journalier, à partir du climat, des caractéristiques pédologiques et des pratiques. Le Simulateur mulTIdisciplinaire pour les Cultures Standard, ou STICS (Brisson et al., 1998), repose ainsi sur un bilan  carbone : la lumière est interceptée par le feuillage puis convertie en biomasse, dont une partie est allouée au grain. Silva et al. (2026) utilisent un autre modèle, WOFOST (WOrld FOod STudies), pour isoler l'effet du climat sur le rendement potentiel du blé.

Ces modèles représentent les interactions entre processus (eau, azote, température), mais ils sont **exigeants en données et en temps de calcul** (Caubel et al., 2015). Leurs résultats sont aussi très dépendants des hypothèses retenues. Brisson et al. (2010) le montrent en comparant deux modèles aux structures différentes (STICS et PANORAMIX) pour le blé : les deux donnent des « rendements climatiques » dont la tendance diffère selon que l'azote ou la recharge hivernale du sol sont pris en compte ou non.

Caubel et al. (2015) voient dans les indicateurs écoclimatiques un **complément** des modèles de culture plutôt qu'un substitut. Ils servent à repérer à grande échelle les zones d'opportunité ou de risque, que l'on étudie ensuite plus finement avec un modèle.

**Bilan :** Le GICS occupe une position intermédiaire. Il est plus mécaniste qu'un simple indicateur à dates fixes, puisqu'il raisonne par phase et par processus. Il est plus léger qu'un modèle de culture et il reste interprétable, ce qui compte pour des utilisateurs comme les semenciers.

---

## 3. La méthode GICS (Caubel et al., 2015)

### 3.1 Principe : un arbre d'évaluation en quatre niveaux

Caubel et al. (2015) généralisent l'approche de Holzkämper et al. (2013) pour qu'elle s'applique à des cultures et à des problématiques variées comme l'écophysiologie, les opérations culturales ou la qualité. La méthode procède en deux temps.

**Premier temps : construction d'un arbre d'évaluation**, élaboré avec des experts. Il comporte quatre niveaux :
1. les **périodes phénologiques** (par exemple semis–levée, levée–début montaison, autour de la floraison, floraison–maturité) ;
2. les **processus écophysiologiques** (croissance, mortalité) ou les **pratiques culturales** (semis, traitements, récolte) concernés ;
3. les **effets climatiques** qui s'y exercent (déficit ou excès d'eau, gel, froid, chaleur, fortes pluies, déficit de rayonnement) ;
4. les **indicateurs écoclimatiques** qui les mesurent (par exemple le nombre de jours où Tmax dépasse un seuil autour de la floraison).

**Second temps : normalisation et agrégation.** Chaque indicateur est converti en un indice d'aptitude compris entre 0 et 1, où 1 correspond à un fonctionnement optimal. Ces indices sont ensuite agrégés niveau par niveau jusqu'à obtenir l'indice global : le **GICS** (*Global Index of Climate Suitability*).

### 3.2 Normalisation et agrégation

Trois formes de **fonctions de normalisation** sont proposées :
- une **sigmoïde** pour les effets qui réduisent la croissance ;
- une **exponentielle négative** pour les effets qui entraînent la mortalité de la culture ;
- une **fonction en cloche (loi normale)** pour les indicateurs qui ont un optimum, avec des situations de manque comme d'excès (par exemple la pluie).

Les paramètres de ces fonctions sont fixés **selon les dires d'experts et d'après la littérature**.

Les **règles d'agrégation** traduisent des hypothèses agronomiques :
- entre effets **létaux**, on prend le **minimum** des indices : l'effet le plus létal l'emporte ;
- entre effets **non létaux**, on fait une **somme pondérée**, comme chez Holzkämper et al. (2013) ;
- entre un bloc létal et un bloc non létal, on fait le **produit**, en considérant que les effets non létaux s'appliquent à la part de culture qui a survécu.

Le GICS vaut 0 si la culture n'atteint pas la fin de son cycle. Dans la version adoptée par DESTIAG, l'indice global est la moyenne des cinq indices de phase, chacun pesant 0,2 (Perez, 2026a). Certains constats justifient le réapprentissage de l'agrégation, comme Otegui & Slafer (2004) qui décrivent que le rendement est bien plus lié au nombre de grains par m² (fixé autour de la floraison) qu'au poids moyen du grain (fixé pendant le remplissage), ou encore que les effets les plus lourds sont observés quand le stress tombe entre le début de la méiose et le début de la formation du grain (Westgate & Thomson Grant 1989).

### 3.3 Résultats et analyse de sensibilité

Un cas d'étude sur le maïs compare Toulouse et Colmar sur 1980-2010 (Perez, 2026,a). Depuis 1980, la sole de maïs grain a reculé de 44 % en Midi-Pyrénées et a quadruplé en Alsace. Les principaux résultats sont les suivants :

- **Avec irrigation**, c'est-à-dire sans compter le déficit hydrique, Toulouse est plus favorable que Colmar à la culture de maïs.
- **Sans irrigation**, le GICS à Toulouse chute et devient très variable d'une année à l'autre, tandis que Colmar devient la zone la plus favorable à cette culture.
- **À Colmar, le GICS augmente sur 30 ans.** Cette hausse s'explique surtout par la baisse du froid entre semis et levée et par un meilleur rayonnement pendant le remplissage du grain (corrélations de Spearman de 0,71 et 0,58).

Ces résultats sont cohérents avec l'évolution observée des surfaces. Ils montrent aussi l'intérêt des **indices intermédiaires** : ils identifient le facteur limitant de chaque zone.

L'**analyse de sensibilité** est un résultat clé pour ce projet. La variation du GICS s'explique **surtout par les paramètres des fonctions de normalisation** ; les poids d'agrégation ont un effet secondaire. Cette sensibilité augmente lors des années climatiquement extrêmes.

### 3.4 Limites reconnues par les auteurs

Caubel et al. (2015) soulignent eux-mêmes plusieurs limites :
- **une évaluation difficile** : il n'existe pas de « vraie » valeur d'aptitude climatique à laquelle comparer le GICS ;
- **une part de subjectivité** : les seuils, les paramètres de normalisation et les poids dépendent des experts consultés ;
- **une sensibilité aux extrêmes** : il est recommandé de tester les choix sur des années extrêmes ;
- **une prise en compte incomplète des événements extrêmes** : vagues de chaleur, sécheresses enchaînées…, dont les effets sur la plante restent mal connus.

---

## 4. Application au futur : Caubel et al. (2017)

Caubel et al. (2017) appliquent la méthode aux projections climatiques en Île-de-France et en Midi-Pyrénées. Le dispositif est le suivant :

- **Climat :**
  - historique SAFRAN (8 km, 1950-2011) ;
  - projections ARPEGE et CNCM, régionalisées et corrigées ;
  - trois scénarios SRES : B1, proche du RCP 4.5 ; A1B, proche du RCP 6 ; A2, proche du RCP 8.5 ;
  - trois périodes futures (2010-2039, 2040-2069, 2070-2099), comparées à 1980-2009.
- **Variétés :** une précoce (Meribel) et une tardive (dkc5783). Leur phénologie est calculée en degrés-jours, base 6 °C. Par exemple, il faut 585 ou 805 °C·j entre le stade 8 feuilles et la floraison, puis 600 ou 750 °C·j jusqu'à la maturité.
- **Semis automatique :** c'est l'apport méthodologique majeur, car il imite l'adaptation des agriculteurs.
  - Le semis exige un sol ressuyé, d'humidité inférieure ou égale à la capacité au champ.
  - Il exige aussi, Tmin ≥ 4 °C, Tmoy ≥ 8 °C et une réserve en eau supérieure à la réserve facilement utilisable pendant les quatre jours qui suivent le semis.
  - On le cherche dans une fenêtre de ±15 jours autour de la médiane des dates de semis des dix années précédentes, et on retient le premier jour favorable.
  - Cet algorithme retrouve la date moyenne observée récemment, autour du 10 avril.

Les résultats montrent que :
- les semis avancent sous tous les scénarios, surtout dans le Sud ;
- le réchauffement rend les **variétés tardives** cultivables dans le Nord ;
- en revanche, **les stress thermiques et hydriques augmentent entre floraison et maturité** dans les deux régions, quel que soit le scénario ;
- dans le Sud, semer plus tôt pour esquiver ces stress fait apparaître un **risque de gel à la levée**, qui n'existe pas aujourd'hui.

**Limites :**
- l'effet fertilisant du CO₂ n'est pas pris en compte ;
- le temps thermique est supposé linéaire, alors que le développement ralentit sous fortes températures ou en conditions sèches ;
- les événements extrêmes sont mal représentés ;
- l'article présente les stress **indicateur par indicateur**, sans valider l'indice global agrégé.

La méthode de DESTIAG reprend directement ce cadre (Perez, 2026a) :
- semis automatique inspiré de Caubel et al. (2017) et de Maton et al. (2007), dans une fenêtre de 30 jours, avec en plus une condition de température du sol issue de STICS ;
- phénologie par cumul d'unités de développement STICS, avec les seuils tdmin, tdmax et tcxstop (Brisson et al., 1998) ;
- trois variétés représentant trois groupes de précocité : précoce G1, demi-tardive G4 et très tardive G6.

---

## 5. Le rendement comme référence : ce qu'il mesure et ce qu'il ne mesure pas

Le GICS n'est pas censé prédire un rendement. Mais le rendement observé est la seule référence historique disponible à grande échelle pour juger si l'indicateur « voit » les bonnes et les mauvaises années. Deux travaux rappellent que le rendement agrège bien plus que le climat.

**Brisson et al. (2010).** Ils analysent la stagnation des rendements du blé en France depuis le milieu des années 1990, en croisant statistiques, essais variétaux et modèles de culture.
- Le **progrès génétique n'a pas ralenti** : il permet une augmentation du rendement de 0,10 à 0,12 t ha⁻¹ an⁻¹.
- Il a été **en partie compensé par le climat**, avec plus de chaleur pendant le remplissage et des sécheresses à la montaison : effet estimé entre −0,02 et −0,05 t ha⁻¹ an⁻¹.
- Depuis 2000, il est aussi freiné par des **causes agronomiques** : recul des légumineuses dans les rotations et baisse de la fertilisation azotée, jusqu'à −0,05 t ha⁻¹ an⁻¹.

**Silva et al. (2026).** Ils reprennent la question pour le blé du nord-ouest de l'Europe, plafonné vers 7,4 t ha⁻¹ depuis le milieu des années 1990, avec des essais variétaux et le modèle WOFOST :
- Le progrès génétique vaut 74 à 84 kg ha⁻¹ an⁻¹ (1994-2016).
- Le changement climatique historique y a été jusqu'ici **favorable** à cette idée (+26 à +60 kg ha⁻¹ an⁻¹), notamment grâce au CO₂ et au rayonnement pendant le remplissage.
- Ils concluent que **la conduite agronomique** explique le plateau.

Ces deux études portent sur le blé et ne sont pas d'accord sur le rôle du climat. Elles imposent pourtant trois précautions pour valider un indicateur purement climatique :
1. **Retirer la tendance de fond des rendements** (progrès génétique, pratiques) et travailler sur les **anomalies interannuelles**. C'est ce que retient le protocole de validation du projet.
2. **Ne pas attendre une explication totale** : une part importante de la variabilité des rendements vient de facteurs non climatiques (génétique, pratiques, maladies, contexte économique).
3. **Distinguer irrigué et pluvial.** L'irrigation masque le signal hydrique, ce qui rend la statistique Agreste, qui sépare les deux, particulièrement précieuse.

Schauberger et al. (2018) fournissent par ailleurs des séries centenaires de rendements par département. Elles sont utiles pour caractériser les tendances et les ruptures, mais ne séparent ni maïs grain et ensilage, ni irrigué et pluvial (Perez, 2026b).

---

## 6. Premier bilan de validation du GICS en France

Le stage de Louise Thomazeau (2026) au LSCE est la première confrontation systématique du GICS aux rendements observés dans le cadre du projet. Il compare le GICS calculé sur les données SAFRAN aux rendements Agreste du maïs grain de 2010 à 2025, soit 93 départements × 16 ans, pour du maïs irrigué et du maïs non irrigué.

| Résultat | Valeur |
|---|---|
| R² des anomalies GICS / rendement (non irrigué) | **0,23** |
| Pente de la régression anomalie rendement / anomalie GICS | **1,75** |
| Anomalies de même signe | **66,7 %** |
| R² des anomalies (irrigué) | 0,023 |

Quatre enseignements ressortent :

1. **Le GICS irrigué est presque constant**, proche de 1. En retirant le stress hydrique, on retire la principale source de variabilité de l'indice. Il est donc peu informatif pour le maïs irrigué.
2. **Le GICS non irrigué capte le sens des variations mais en sous-estime l'amplitude**, d'où une pente nettement supérieure à 1. L'analyse montre que **la normalisation élimine presque toute la variabilité interannuelle des indicateurs bruts**. C'est cohérent avec la forte sensibilité aux fonctions de normalisation déjà relevée par Caubel et al. (2015).
3. **Le stress thermique est sous-estimé.** Le stress thermique est sous-estimé. Les indicateurs de chaleur ne se déclenchent qu'au-delà de 35-36 °C, alors que la croissance du maïs diminue dès environ 31 °C. En 2022, année de sécheresse et de fortes chaleurs, ils restent proches de 1 (pas de stress) autour de la floraison. Le GICS non irrigué capte la sécheresse, mais baisse beaucoup moins que le rendement. Le GICS irrigué, qui ne tient pas compte du stress hydrique, ne réagit pas du tout et augmente même légèrement, alors que le rendement irrigué chute (Thomazeau, 2026). De plus, une température moyenne de 27 °C (maximum de 30 °C) pendant le remplissage raccourcit la durée de remplissage (surtout documenté sur blé). Un indicateur de chaleur cumulée ou moyenne pourrait compléter le comptage de jours au-dessus d'un seuil. (Barnabás, 2007)
4. **Plusieurs facteurs de rendement manquent.** Le cas de 2016 l'illustre : asphyxie racinaire liée à l'excès d'eau au printemps, enchaînement d'un stress froid et humide puis d'un stress chaud et sec, et pression biotique (pyrale).

Le stage relève aussi une limite statistique : les observations ne sont pas indépendantes, car elles présentent une autocorrélation spatiale et temporelle. Les p-valeurs sont donc optimistes.

Ces constats ont motivé une **version améliorée** du GICS dans le code de DESTIAG :
- excès d'eau tiré du bilan hydrique plutôt que de la fréquence des pluies ;
- déficit hydrique calculé à partir de Ks (rapport ETR/ETM) ;
- seuil de chaleur abaissé à 31 °C ;
- seuil de rayonnement à 15 MJ m⁻² j⁻¹.

Cette version reste à valider selon le même protocole.

---

## 7. Pistes d'amélioration

### 7.1 Apprendre la normalisation et l'agrégation à partir des observations

La sensibilité du GICS aux paramètres de normalisation (Caubel et al., 2015) et la faible amplitude de ses variations (Thomazeau, 2026) vont dans le même sens. Les fonctions et les poids fixés à dire d'expert sont le maillon faible de cette méthode. Trois pistes d'apprentissage automatique sont envisagées dans le projet (Perez, 2026c) :

1. **Apprendre automatiquement les coefficients**, voire la forme des fonctions de normalisation.
2. **Réapprendre la méthode d'agrégation** des indicateurs normalisés. C'est aujourd'hui la limite jugée la plus importante.
3. **Partir directement des données climatiques et pédologiques** avec de l'apprentissage profond, sans passer par les indicateurs.

Les deux premières pistes conservent la structure de l'arbre d'évaluation, et donc l'accès aux indices intermédiaires, que Caubel et al. (2015) présentent comme l'un des principaux atouts de la méthode. La troisième peut être plus performante, mais elle perd en interprétabilité. Elle servirait plutôt de **référence de performance**, contre laquelle juger le GICS.

### 7.2 Mieux représenter l'eau et le sol

Caubel et al. (2015) soulignent que la méthode permet de choisir des indicateurs selon les données disponibles : un déficit hydrique estimé à partir de la pluie seule, ou à partir de la teneur en eau du sol simulée. Les défauts observés en 2016, en particulier l'excès d'eau printanier non détecté (Thomazeau, 2026), plaident pour la seconde option. C'est le choix fait dans la version améliorée : bilan hydrique à un ou deux réservoirs, réserve utile issue des bases de sols, et coefficient Ks (coefficient utilisé pour calculer le débit et la vitesse d'écoulement de l'eau dans les canalisations, fossés ou cours d'eau).

En Europe, la base de sols constituée par Senges et al. (2025) fournit la réserve utile par maille. Elle ne permet cependant pas de calculer la réserve à saturation, ce qui limite la détection de l'excès d'eau.

### 7.3 Étendre la validation à l'Europe

Un indicateur calibré en France n'est pas forcément valide ailleurs, car les conditions pédoclimatiques françaises ne sont pas représentatives de l'Europe (Perez, 2026c). La construction d'un jeu de validation européen s'appuie sur plusieurs sources (Perez, 2026b) :

- **Rendements régionaux :**
  - Tani et al. (2025) : surfaces et productions harmonisées par région pour l'UE-27, avec la distinction maïs grain / ensilage, mais pas irrigué / pluvial ;
  - les statistiques AGRI4CAST du JRC ;
  - pour l'Allemagne, les rendements par district.
- **Irrigation :** le jeu ECIRA (Zhu et al., 2025) donne la surface irriguée par culture à 1 km, annuellement de 2010 à 2020. Il permet de ne retenir que les régions où le maïs est surtout pluvial.
- **Sols :** la base de Senges et al. (2025).

### 7.4 Passer de l'indicateur météorologique à l'indicateur climatique

Le GICS est calculé pour une année météorologique donnée. Pour une information *climatique*, il faut décrire sa **distribution sur une fenêtre de 20 ans** autour de chaque horizon, afin de tenir compte de la variabilité interannuelle (Perez, 2026c). Caubel et al. (2017) ont montré la voie en comparant des périodes de 30 ans pour plusieurs combinaisons de scénarios, de modèles climatiques et de variétés différents, de façon à couvrir les principales sources d'incertitude. Dans DESTIAG, ce travail portera sur les projections EURO-CORDEX corrigées.

---

## 8. Conclusion

La littérature place le GICS dans une niche utile : plus mécaniste et plus interprétable qu'un indicateur à dates fixes, plus léger qu'un modèle de culture, et adapté à des projections multi-scénarios. Sa construction par phase phénologique et par processus permet d'identifier le **facteur limitant** de chaque zone, ce qui intéresse directement les semenciers.

Trois verrous ressortent cependant, et ils correspondent aux problématiques du projet :

1. **La représentation des processus hydriques et du sol.** Les proxys pluviométriques et l'absence de réserve utile limitent la détection des stress hydriques et des excès d'eau. *(Problématique 1 : apport des données de sol.)*
2. **La paramétrisation experte de la normalisation et de l'agrégation.** C'est la principale source de sensibilité de l'indice et de la sous-estimation de l'amplitude des variations. *(Problématique 2 : recalibration.)*
3. **La validation et la confiance.** Le rendement intègre de nombreux facteurs non climatiques (Brisson et al., 2010 ; Silva et al., 2026). La validation doit donc porter sur des anomalies détrendées, tenir compte de l'autocorrélation et s'étendre à l'Europe avant toute projection. *(Problématique 3 : niveau de confiance.)*

---

## Références

### Sources fournies

- **Brisson N., Gate P., Gouache D., Charmet G., Oury F.-X., Huard F. (2010).** Why are wheat yields stagnating in Europe? A comprehensive data analysis for France. *Field Crops Research*, 119, 201–212.
- **Caubel J., García de Cortázar-Atauri I., Launay M., de Noblet-Ducoudré N., Huard F., Bertuzzi P., Graux A.-I. (2015).** Broadening the scope for ecoclimatic indicators to assess crop climate suitability according to ecophysiological, technical and quality criteria. *Agricultural and Forest Meteorology*, 207, 94–106. https://doi.org/10.1016/j.agrformet.2015.02.005
- **Caubel J., García de Cortázar-Atauri I., Vivant A.-C., Launay M., de Noblet-Ducoudré N. (2017).** Assessing future meteorological stresses for grain maize in France. *Agricultural Systems*, 159 (2018), 237–247. Publié en ligne en mars 2017.
- **Perez E. (2026a).** Cas d'usage n°2 : cadre méthodologique. DESTIAG / PEPR TRACCS, présentation interne, version du 01/07/2026.
- **Perez E. (2026b).** Construction d'un jeu de données européen pour la validation du GICS. DESTIAG, présentation interne, novembre 2026.
- **Perez E. (2026c).** Construction et validation d'un indicateur de faisabilité climatique pour le maïs. Présentation du projet fil rouge AgroParisTech, 02/11/2026.
- **Silva J. V., Rijk B., Berghuijs H. N. C., de Wit A. J. W., Reidsma P., van Ittersum M. K. (2026).** Agronomic management drives the wheat yield plateau in high-yielding environments of northwest Europe. *Nature Food*. https://doi.org/10.1038/s43016-025-01286-w
- **Thomazeau L. (2026).** Validation et analyse d'un indicateur de faisabilité climatique du maïs en France. Rapport de stage de 2ᵉ année, AgroParisTech / LSCE.

### Sources citées dans les documents fournis

- **Brisson N. et al. (1998).** STICS: a generic model for the simulation of crops and their water and nitrogen balance. I. Theory and parametrization applied to wheat and corn. *Agronomie*, 18, 311–346. *(Cité par Caubel et al., 2015, Thomazeau, 2026 et Perez, 2026a.)*
- **Holzkämper A., Calanca P., Fuhrer J. (2013).** Identifying climatic limitations to grain maize yield potentials using a suitability evaluation approach. *Agricultural and Forest Meteorology*, 168, 149–159. *(Cité par Caubel et al., 2015 : méthode à l'origine du GICS.)*
- **Maton L. et al. (2007).** Modèle de déclenchement du semis du maïs. *(Cité par Perez, 2026a ; référence complète à reprendre dans la présentation.)*
- **Schauberger B., Ben-Ari T., Makowski D. et al. (2018).** Yield trends, variability and stagnation analysis of major crops in France over more than a century. *Scientific Reports*, 8, 16865. https://doi.org/10.1038/s41598-018-35351-1 *(Cité par Perez, 2026b.)*
- **Senges H., Raynal H., Clivot H., Constantin J. (2025).** Rapport technique sur la constitution d'un système d'information géographique à l'échelle de l'Europe, projet SLAM-B : volet données sol. INRAE, hal-04920044. *(Cité par Perez, 2026b.)*
- **Tani A. C., Pulighe G., Gabrieli G. et al. (2025).** Comprehensive collection of EU-27 crops statistics: a harmonized regional dataset of area and production. *Scientific Data*, 12, 1076. https://doi.org/10.1038/s41597-025-05436-4 *(Cité par Perez, 2026b.)*
- **Zhu W., Baumert J., Storm H. et al. (2025).** ECIRA – European crop-specific irrigated area at 1 km resolution annually from 2010 to 2020. *Scientific Data*, 12, 1349. https://doi.org/10.1038/s41597-025-05628-y *(Cité par Perez, 2026b.)*

### Autres sources
- **Barnabás B, Jäger K, Fehér A. (2007)** The effect of drought and heat stress on reproductive processes in cereals. Plant Cell Environ. 2008 Jan;31(1):11-38. doi: 10.1111/j.1365-3040.2007.01727.x. Epub 2007 Oct 30. PMID: 17971069.
- **Lucas Borrás, Gustavo A Slafer, Marı́a E Otegui (2004)** Seed dry weight response to source–sink manipulations in wheat, maize and soybean: a quantitative reappraisal, Field Crops Research, Volume 86, Issues 2–3, Pages 131-146, ISSN 0378-4290, https://doi.org/10.1016/j.fcr.2003.08.002.
