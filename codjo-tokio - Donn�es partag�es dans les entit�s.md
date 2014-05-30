La gestion de données partagées permet, grâce aux balises ```required``` et ```unique-key```, de déclarer les données nécessaires à une entité mais qui ne devront pas être dupliquées.
* ```required``` : balise dans laquelle on spécifie les données partagées (i.e. les pré-requis de l'entité),
* ```unique-key``` : balise permettant de spécifier la clé fonctionnelle. 
**NB:** Si la balise n'est pas spécifiée, alors toutes les colonnes de la ligne seront considérées comme faisant parti de la clé fonctionnelle.

Soit la ligne de données suivante, nous pouvons regrouper les champs en trois groupes :
|| Clé fonctionnelle | FIRSTNAME : Donald
LASTNAME : DUCK | cette clé gère l'unicité des données partagées
|| Caractéristiques | GENDER : male
AGE : 35 | données explicites devant être associées à la clé fonctionnelle
|| Données non pertinentes | UPDATE_BY : user_tr
COMMENT : | données non spécifiées dont la valeur importe peu

Suivant les cas, une ligne sera au choix :
** **<u>ignorée</u>* : si une ligne identique existe déjà.
{section}
{column:width=50%}
```xml|title=Entité
<entity id="familyMember">
  <body>...</body>
  <required>
    <AP_FAMILY>
      <row>
        <FIRSTNAME value="Donald"/>
        <LASTNAME value="DUCK"/>
      </row>
    </AP_FAMILY>
  </required>
</entity>
```
{column}
{column:width=50%}
```xml|title=Tokio
<create-entity name="familyMember"/>
<AP_FAMILY>
  <row>
    <FIRSTNAME value="Donald"/>
    <LASTNAME value="DUCK"/>
  </row>
</AP_FAMILY>
```
{column}
{section}
```xml|title=Résultat
<AP_FAMILY>
  <row>
    <FIRSTNAME value="Donald"/>
    <LASTNAME value="DUCK"/>
  </row>
</AP_FAMILY>
```
** **<u>insérée</u>* : si aucune ligne ne contient la même clé fonctionnelle.
{section}
{column:width=50%}
```xml|title=Entité
<entity id="familyMember">
  <body>...</body>
  <required>
    <AP_FAMILY>
      <row>
        <FIRSTNAME value="Daisy"/>
        <LASTNAME value="DUCK"/>
      </row>
    </AP_FAMILY>
  </required>
</entity>
```
{column}
{column:width=50%}
```xml|title=Tokio
<create-entity name="familyMember"/>
<AP_FAMILY>
  <row>
    <FIRSTNAME value="Donald"/>
    <LASTNAME value="DUCK"/>
  </row>
</AP_FAMILY>
```
{column}
{section}
```xml|title=Résultat
<AP_FAMILY>
  <row>
    <FIRSTNAME value="Daisy"/>
    <LASTNAME value="DUCK"/>
  </row>
  <row>
    <FIRSTNAME value="Donald"/>
    <LASTNAME value="DUCK"/>
  </row>
</AP_FAMILY>
```
** **<u>mise à jour</u>* : si une et une seule ligne contient la même clé fonctionnelle mais des caractéristiques incomplètes.
{section}
{column:width=50%}
```xml|title=Entité
<entity id="familyMember">
  <body>...</body>
  <required>
    <AP_FAMILY>
      <row>
        <unique-key>
          <LASTNAME/>
        </unique-key>
        <FIRSTNAME value="Donald"/>
        <LASTNAME value="DUCK"/>
        <AGE value="34"/>
      </row>
    </AP_FAMILY>
  </required>
</entity>
```
{column}
{column:width=50%}
```xml|title=Tokio
<create-entity name="familyMember"/>
<AP_FAMILY>
  <row>
    <FIRSTNAME value="Donald"/>
    <LASTNAME value="DUCK"/>
  </row>
</AP_FAMILY>
```
{column}
{section}
```xml|title=Résultat
<AP_FAMILY>
  <row>
    <FIRSTNAME value="Donald"/>
    <LASTNAME value="DUCK"/>
    <AGE value="34"/>
  </row>
</AP_FAMILY>
```
** **<u>en erreur</u>* : si une ligne contient la même clé fonctionnelle mais des caractéristiques différentes.
{section}
{column:width=50%}
```xml|title=Entité
<entity id="familyMember">
  <body>...</body>
  <required>
    <AP_FAMILY>
      <row>
        <unique-key>
          <LASTNAME/>
        </unique-key>
        <FIRSTNAME value="Daisy"/>
        <LASTNAME value="DUCK"/>
      </row>
    </AP_FAMILY>
  </required>
</entity>
```
{column}
{column:width=50%}
```xml|title=Tokio
<create-entity name="familyMember"/>
<AP_FAMILY>
  <row>
    <FIRSTNAME value="Donald"/>
    <LASTNAME value="DUCK"/>
  </row>
</AP_FAMILY>
```
{column}
{section}
```xml|title=Résultat
=> Exception ![Alt attribute text Here](attachments/)!
```