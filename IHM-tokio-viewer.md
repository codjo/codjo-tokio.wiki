{excerpt}Outil permettant de visualiser les fichiers tokio dans intelliJ. {excerpt}

### Utilisation


#### Lancement

Voir la documentation du plugin pour intelliJ : [[codjo-tokio-viewer|https://github.com/codjo/codjo-tools-tokio-viewer/wiki]]

#### Visualisation de l'origine d'une ligne

Il est possible de visualiser facilement l'origine d'une ligne dans tokio-viewer.
Pour cela il suffit de séléctionner une ligne. Dans la zone de texte dans le coin inférieur gauche s'affichent les informations permettant de comprendre l'origine de la ligne.

![Alt attribute text Here](attachments/tokioViewerFramePosition.JPG|thumbnail)

#### Navigation vers une table donnée

Il est possible de naviguer directement vers une table donnée dans l'input ou l'output en passant par un clic droit dans la partie gauche de l'IHM sur le nom de la table souhaitée.

![Alt attribute text Here](attachments/tokio.jpg|thumbnail)

### Améliorations

<table>
<tr>
<th>Descriptif</th><th>Demandé par \</th><th>Fait ?</th></tr>
<tr>
<td> Pouvoir copier le contenu d'une cellule de table </td>
<td> Alexandre Bunod </td>
<td> (x) </td>
</tr>
<tr>
<td> Trier les tables en OUTPUT en fonction du tri demandé sur la table du tokio. </td>
<td> Sébastien Crego, Olivier Gaudefroy </td>
<td> (x) </td>
</tr>
<tr>
<td> Afficher les ids des rows de façon plus user-friendly (les gens ne savent pas que ça existe, les cons !) </td>
<td> Sébastien Crego </td>
<td> (x) </td>
</tr>
<tr>
<td> Trouver une solution pour sauver le fichier lorsque tokio viewer prend le focus \ </td>
<td> M Manifeste et JB Potonnier </td>
<td> (x) </td>
</tr>
<tr>
<td> Conserver la configuration des colonnes (sélection, tri, selection des colones affichées), lors du rafraîchissement du tokio </td>
<td> David Boissier et JB Potonnier </td>
<td> (x) </td>
</tr>
<tr>
<td> Pouvoir visualiser un fichier xml qui n'a pas nécessairement une extension ```.tokio``` </td>
<td> Alexandre Bunod </td>
<td> (x) </td>
</tr>
<tr>
<td> Ajouter un moyen d'aller directement sur une ligne du fichier tokio en cliquant sur l'origine de la ligne \ </td>
<td> M Manifeste et JB Potonnier </td>
<td> (x) </td>
</tr>
<tr>
<td> Mettre en surbrillance la ligne Input(Output) en suivant les ids pour les copy-row et replace-row \ </td>
<td> M Manifeste et JB Potonnier </td>
<td> (x) </td>
</tr>
<tr>
<td> Filtre des valeurs sur le contenu des colonnes \ </td>
<td> M Manifeste et JB Potonnier </td>
<td> (x) </td>
</tr>
<tr>
<td> Export excel ou csv \ </td>
<td> M Manifeste et JB Potonnier </td>
<td> (x) </td>
</tr>
<tr>
<td> Réfléchir à une réorganisation par onglet ou autres (ordonner l'affichage des tables ?) quand on visualise beaucoup de tables. \ </td>
<td> M Manifeste et JB Potonnier </td>
<td> (x) </td>
</tr>
<tr>
<td> Possibilite de fermer une vue (input ou output) sans avoir à la rechercher dans la liste des tables \ </td>
<td> M Manifeste et JB Potonnier </td>
<td> (/) </td>
</tr>
<tr>
<td> Différencier visuellement plus fortement les parties input et output \ </td>
<td> M Manifeste et JB Potonnier </td>
<td> (x) </td>
</tr>
<tr>
<td> Affichage sous forme de vue intellij (comme la vue resource bundle), au lieu d'une frame séparée. \ </td>
<td> David Boissier \ </td>
<td> (x) </td>
</tr>
<tr>
<td> Colorer les différences entre l'input et l'output (si c'est possible...) \ </td>
<td> Sébastien Crego \ </td>
<td> (x) </td>
</tr>
</table>

### Bugs

<table>
<tr>
<th>Descriptif</th><th>Découvert par \</th><th>Corrigé</th></tr>
<tr>
<td> L'affichage n'est pas synchronisé lorsqu'on ne touche pas le fichier tokio mais une entité utilisée par ce tokio qui est définie dans un autre module (ex : data-test). </td>
<td> Olivier Gaudefroy </td>
<td> (x) </td>
</tr>
</table>
| Le menu de selection des colonnes n'est pas totalement utilisable lorsqu'il y a beaucoup de colonnes dans la table. \\ | M Manifeste et JB Potonnier | (x) 