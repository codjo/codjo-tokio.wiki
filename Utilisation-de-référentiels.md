Le but de la fonctionnalité est de permettre le regroupement des données à insérer en base dans un fichier unique qui servira de référence à une série de tests fonctionnels. 

Exemple : 

* Création d'un fichier de référence "referential.tokio". 
```
<?xml version="1.0" encoding="ISO-8859-1"?>
<!DOCTYPE entities PUBLIC "-//AGF, Inc.//DTD entities 2.0//EN" "entities.dtd">
<entities>
  <entity id="Portefeuille_OPCVM">
    <parameters>
      <parameter name="codePortefeuille"/>
      <parameter name="gestionnaire"/>
    </parameters>

    <body>
      <table name="AP_PORTFOLIO">
        <row id="portfolioRefRow">
          <field name="PORTFOLIO_CODE" value="@codePortefeuille@"/>
          <field name="PORTFOLIO_TYPE" value="OPCVM"/>
        </row>
      </table>

      <table name="AP_LEGAL">
        <row>
          <field name="PORTFOLIO_CODE" value="@codePortefeuille@"/>
          <field name="MANAGER" value="@gestionnaire@"/>
        </row>
      </table>
    </body>
  </entity>
</entities>
```

* Utilisation des entités. 

Le but du test suivant est de vérifier qu'un utilisateur peut modifier le type d'un portefeuille. 

Au cours du test, le type de 'portefeuille2' passe de 'OPCVM' à 'Mandat'. 
```
<?xml version="1.0" encoding="ISO-8859-1"?>
<!DOCTYPE story PUBLIC "-//AGF, Inc.//DTD story 2.0//EN" "story.dtd">
<story id="ChangementDeTypeDePortefeuille">
  <include-entities file="portfolio.entities"/>
  <input>
    <table name="REF_MANAGER">
      <row>
        <field name="NAME" value="Jean-Paul"/>
        <field name="FUNCTION" value="Directeur financier"/>
      </row>
      <row>
        <field name="NAME" value="Richard"/>
        <field name="FUNCTION" value="Responsable pôle Europe"/>
      </row>
    </table>

    <create-entity name="Portefeuille_OPCVM" id="portefeuille1">
      <parameter name="codePortefeuille" value="005"/>
      <parameter name="gestionnaire" value="Jean-Paul"/>
    </create-entity>

    <create-entity name="Portefeuille_OPCVM" id="portefeuille2">
      <parameter name="codePortefeuille" value="006"/>
      <parameter name="gestionnaire" value="Richard"/>
    </create-entity>

    <create-entity name="Portefeuille_OPCVM" id="portefeuille3">
      <parameter name="codePortefeuille" value="007"/>
      <parameter name="gestionnaire" value="Jean-Paul"/>
    </create-entity>
  </input>

  <output>
    <copy-entity entity="portefeuille1" id="outputPtf1"/>
    <copy-entity entity="portefeuille2" id="outputPtf2"/>
    <table name="AP_PORTFOLIO">
      <replace row="outputPtf2.portfolioRefRow">
          <field name="PORTFOLIO_TYPE" value="Mandat"/>
      </replace>
    <copy-entity entity="portefeuille3" id="outputPtf3"/>
    </table>
  </output>
</story> 
```
