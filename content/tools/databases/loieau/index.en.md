---
title: "TRANSLATION IN PROGRESS... LOIEAU : Système d'information de données hydrologiques modélisées en contexte d'étiage"
slug: "loieau"
---

<center>
<img src="logo_loieau.png" width="35%">
</center>

**LOIEAU** est une méthode de modélisation hydrologique régionalisée permettant d'estimer les débits des cours d'eau, notamment sur les bassins versants non jaugés. 

Elle contribue à améliorer la connaissance de la disponibilité et de la variabilité spatiale et temporelle de la ressource en eau. 
Elle constitue un support pour les études de gestion quantitative et les expertises hydrologiques territoriales, sur les territoires peu ou non instrumentés.

La méthode exploite les données hydrométéorologiques journalières et les caractéristiques des bassins versants pour régionaliser les paramètres du modèle hydrologique. Les valeurs obtenues restent des estimations issues d'une approche régionale, dont les limites doivent être prises en compte, notamment dans les secteurs présentant des particularités hydrologiques locales.

La méthode permet ainsi de simuler des chroniques de débits journaliers et d'en déduire des indicateurs statistiques caractérisant :

- les bilans hydrologiques ;
- la saisonnalité des écoulements ;
- les étiages.

La méthode a également été adaptée à **l'île de La Guadeloupe** et **l'île de La Réunion**. Sur ce dernier territoire, des développements ont permis notamment de valoriser les mesures ponctuelles de débit pour améliorer les estimations sur les bassins peu instrumentés.

Les développements scientifiques ont conduit à la création de la plateforme [Web LOIEAU](https://loieau.recover.inrae.fr/), destinée à faciliter l'accès aux données hydrologiques simulées et aux indicateurs caractérisant les ressources en eau.
Les bases sont accessibles via des applications web développées avec Shiny en collaboration avec Hydris hydrologie. Ces bases partagent la même organisation.
L’onglet **Interactive Map** affiche une carte sur laquelle un clic sur un exutoire fait apparaître les principaux résultats sous forme de tableau et sa courbe de regime hydrologique. L’onglet **Data Explorer**permet de retrouver des bassins versants à partir d’un département, d’une commune ou d’un nom de cours d’eau.
L’onglet **Data Export**, dont l’accès dépend des droits de l’utilisateur, sert à extraire les données simulées d’un ensemble de points (issus d’une recherche, d’un polygone tracé sur la carte, ou d’un exutoire et de ceux situés dans son bassin) et de les exporter au format .csv ou excel.

<p style="text-align: center;color: gray;">
<img src="Loieau.png" width="100%"> </br>
Onglet Interactive Map de l'application LOIEAU.
</p>

**Trois territoires sont documentés :**

<table style="border-collapse: collapse; width: 100%;">
  <thead>
    <tr>
      <th style="border-bottom: 2px solid #444; padding: 6px;"></th>
      <th style="border-bottom: 2px solid #444; padding: 6px;">LOIEAU Métropole</th>
      <th style="border-bottom: 2px solid #444; padding: 6px;">LOIEAU La Réunion</th>
      <th style="border-bottom: 2px solid #444; padding: 6px;">LOIEAU Guadeloupe</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border-bottom: 1px solid #ccc; padding: 6px;">Exutoires des bases HYDRO, BNBV</td>
      <td style="border-bottom: 1px solid #ccc; padding: 6px;">125 000 bassins</td>
      <td style="border-bottom: 1px solid #ccc; padding: 6px;">808 bassins</td>
      <td style="border-bottom: 1px solid #ccc; padding: 6px;">763 bassins</td>
    </tr>
    <tr>
      <td style="border-bottom: 1px solid #ccc; padding: 6px;"><strong>Variables</strong></td>
      <td colspan="3" style="border-bottom: 1px solid #ccc; padding: 6px;">Bilan annuel - bilan saisonnier - Étiage : minimaux mensuels et journaliers avec période de retour de 2, 5 et 10 ans</td>
    </tr>
    <tr>
      <td style="border-bottom: 1px solid #ccc; padding: 6px;">Périodes de simulation</td>
      <td style="border-bottom: 1px solid #ccc; padding: 6px;">de 1970 à 2020</td>
      <td style="border-bottom: 1px solid #ccc; padding: 6px;">de 1981 à 2018</td>
      <td style="border-bottom: 1px solid #ccc; padding: 6px;">de 1979 à 2021</td>
    </tr>
  </tbody>
</table>
</p>
</p>

<p style="text-align: center;color: gray;">
<img src="3_territoires.png" width="80%"> </br>
Modélisation de LOIEAU sur 3 territoires .
</p>

**En savoir plus:** 

La méthode est décrite en détail dans la [notice LOIEAU](https://loieau.recover.inrae.fr/Notice_LoiEau.pdf)

La cartographie des débits moyens (modules) et des débits d'étiage (QMNA5) calculées par la méthode LoiEau est disponible pour l'ensemble des bassins versants de la métropole sous forme de fichier ".csv" [télèchargeable](https://doi.org/10.57745/6VQ2BP).
Lire [l'avertissement](Lettre_Avertissement_LOIEAU_Data_Inrae.pdf) pour l'utilisation de ces résultats. 

[Précision sur la méthode développée pour la métropole ](https://doi.org/10.1051/lhb/2020034) 

[Précision sur la méthode développée à l'île de la Réunion](https://doi.org/10.1016/j.ejrh.2024.101730)

[DOI](https://doi.org/10.57745/6VQ2BP) à citer pour les données
</p>

Contact : [Nathalie Folton](mailto:nathalie.folton@inrae.fr)

