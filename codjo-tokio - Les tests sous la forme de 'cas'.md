{excerpt:hidden=true}
La librairie offre à présent la faculté de décrire les tests sous la forme de "cas de tests". Cette fonctionnalité s'avère particulièrement utile lorsque l'on doit écrire une série de tests dont les données diffèrent peu les unes des autres (par exemple, si l'on doit écrire un cas 'nominal' et plusieurs cas dégradés pour tester une fonctionnalité).
{excerpt}

Le but de la fonctionnalité est de permettre l'écriture de tests fonctionnels de la manière la plus synthétique possible en autorisant la décomposition des tests sous forme de "cas de tests". 

L'utilisateur peut alors décrire ses tests fonctionnels sous la forme d'un "cas nominal" qui va contenir la définition principale des données à insérer en base et de plusieurs "cas dégradés" qui vont être exprimés de manière très synthétique par héritage du cas nominal et l'utilisation des balises permettant de modifier, ajouter ou encore supprimer une ligne d'une table donnée.

A noter que les entités peuvent être utilisées via la balise "include-entities" à l'intérieur de la balise "cases" et que les référentiels peuvent également être utilisés via la balise "include-story" à l'intérieur de la balise "case". 

<u>Exemple</u> : 

Création d'un fichier regroupant un cas nominal et deux cas "dégradés". 
```
<?xml version="1.0" encoding="ISO-8859-1"?>
<!DOCTYPE cases PUBLIC "-//AGF, Inc.//DTD cases 2.0//EN" "cases.dtd">
<cases>
    <case id="NominalCase">
      <include-story file="referential.tokio"/>
        <input>
            <table name="MY_TABLE">
                <row id="row1">
                    <field name="FIELD1" value="valueField1"/>
                    <field name="FIELD2" value="valueField2"/>
                </row>
            </table>
        </input>
        <output>
            <table name="MY_TABLE">
                <row id="row2">
                    <field name="FIELD1" value="valueOutputField1"/>
                    <field name="FIELD2" value="valueOutputField2"/>
                </row>
            </table>
        </output>
    </case>
    <case id="AuxiliaryFirstCase" inheritId="NominalCase">
        <input>
            <table name="MY_TABLE">
                <remove row="row1"/>
                <row id="row3">
                    <field name="FIELD1" value="valueField1NewRow"/>
                    <field name="FIELD2" value="valueField2NewRow"/>
                </row>
            </table>
        </input>
        <output>
            <table name="MY_TABLE">
                <remove row="row2"/>
                <row id="row4">
                    <field name="FIELD1" value="valueOutputField1NewRow"/>
                    <field name="FIELD2" value="valueOutputField2NewRow"/>
                </row>
            </table>
        </output>
    </case>
    <case id="AuxiliarySecondCase" inheritId="AuxiliaryFirstCase">
        <input>
            <table name="MY_TABLE">
                <replace row="row3">
                    <field name="FIELD1" value="valueRow3Replaced"/>
                </replace>
            </table>
        </input>
        <output>
            <table name="MY_TABLE">
                <remove row="row4"/>
            </table>
        </output>
    </case>
</cases> 
```

Les différents "cases" décrits ci-dessus seront chargés successivement via la balise "tokio-set-db". 
* Au chargement du premier case "NominalCase", la base sera chargée avec le référentiel et les lignes "row1" et "row2" de la table "MY_TABLE". 
* Au chargement du second case "AuxiliaryFirstCase", la base sera chargée avec tout le contenu du premier case "NominalCase" mais sans les lignes "row1" et "row2" et avec 2 lignes supplémentaires "row3" et "row4". 
* Enfin, au chargement du dernier case "AuxiliarySecondCase", la base sera chargée avec tout le contenu du second case "AuxiliaryFirstCase" mais sans la ligne "row4" et avec une modification sur la ligne "row3". 
