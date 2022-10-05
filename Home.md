# Traitement de données massives avec Python
<br/>
<br/>

[Massive-data-processing](https://github.com/isabelleysseric/Massive-data-processing) (GitHub)
&nbsp; • &nbsp;[Massive-data-processing](https://github.com/isabelleysseric/Massive-data-processing/wiki) (Wiki)
&nbsp; • &nbsp;[isabelleysseric](https://hub.docker.com/u/isabelleysseric) (Docker)
&nbsp; • &nbsp;[isabelleysseric.com](https://isabelleysseric.com) (Portfolio)
&nbsp; • &nbsp;[isabelle-eysseric](https://www.linkedin.com/in/isabelle-eysseric/) (Linkedin)
<br/>
<br/>


## Telechargement

<p align='justify'>On peut constater qu'il y a des valeurs manquantes dans le fichier "<i>Amazon_Unlocked_Mobile.csv</i>" dans les colonnes essentielles comme la marque du produit "<i>Brand Name</i>" et celle des commentaires "<i>Reviews</i>" qui nous seront utiles pour les prochaines questions. Il a donc été nécessaire de supprimer les lignes concernées.</p><br/>

<p align='justify'>J'ai créé un nouveau fichier en vue de la prochaine question. J'ai supprimé les colonnes qui ne nous intéressent pas pour garder seulement celles de "<i>Brand Name</i>" et "<i>Reviews</i>".</p><br/>

<p align="center">
  <img src="https://github.com/isabelleysseric/Massive-data-processing/blob/main/images/massive_data_processing_output_0.png" /><br/>
  <i>Figure: Sortie du Téléchargement du contenu de la base de données.</i><br/>
</p>
<br/>
<br/>


## Analyse de donnees

<p align='justify'>On constate que la marque "Samsung" se retrouve deux fois dans la liste sous le nom "Samsung" et "samsung". Il est donc nécessaire de fusionner les deux marques. Ce qui donnerait à "Samsung" un total de 68178 occurrences et permet de rajouter la marque "Casio".</p><br/>

<p align='justify'>Pour éviter ce genre de problème, il est nécessaire de mettre tous les noms de marques, ainsi que les commentaires en minuscules, ce qui est à faire par la suite pour avoir de meilleurs résultats.</p>

<p align="center">
  <img src="https://github.com/isabelleysseric/Massive-data-processing/blob/main/images/massive_data_processing_output_1.png" /><br/>
  <i>Figure: Affichage des 20 marques les plus fréquentes.</i><br/>
</p>
<br/>
<br/>


<p align="center">
  <img src="https://github.com/isabelleysseric/Massive-data-processing/blob/main/images/massive_data_processing_output_2.png" /><br/>
  <i>Figure: Calcul de la fréquence des mots avec la fonction Map Reduce.</i><br/>
</p>
<br/>
<br/>


à<p align="center">
  <img src="https://github.com/isabelleysseric/Massive-data-processing/blob/main/images/massive_data_processing_output_3.png" /><br/>
  <i>Figure: ...</i><br/>
</p>
<br/>
<br/>


<p align="center">
  <img src="https://github.com/isabelleysseric/Massive-data-processing/blob/main/images/massive_data_processing_output_4.png" /><br/>
  <i>Figure: ...</i><br/>
</p>
<br/>
<br/>


<p align="center">
  <img src="https://github.com/isabelleysseric/Massive-data-processing/blob/main/images/massive_data_processing_output_5.png" /><br/>
  <i>Figure: ...</i><br/>
</p>
<br/>
<br/>


<p align="center">
  <img src="https://github.com/isabelleysseric/Massive-data-processing/blob/main/images/massive_data_processing_output_6.png" /><br/>
  <i>Figure: ...</i><br/>
</p>
<br/>
<br/>


<p align="center">
  <img src="https://github.com/isabelleysseric/Massive-data-processing/blob/main/images/massive_data_processing_output_7.png" /><br/>
  <i>Figure: ...</i><br/>
</p>
<br/>
<br/>


<p align="center">
  <img src="https://github.com/isabelleysseric/Massive-data-processing/blob/main/images/massive_data_processing_output_8.png" /><br/>
  <i>Figure: ...</i><br/>
</p>
<br/>
<br/>