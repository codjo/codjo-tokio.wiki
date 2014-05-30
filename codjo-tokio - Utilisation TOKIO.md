Exemple de fichier tokio. 

* pour les dates, la date de la BD sera comparée à la valeur de l'étalon + ou - la valeur de param. 
* Il est possible d'écrire value="TODAY - ms", avec ms un nombre en millisecondes. 

```
<?xml version="1.0" encoding="ISO-8859-1"?>
<cases xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="file:C:/dev/platform/cache/xsd/XXX-cases.xsd">
    <case id="scenario id">
        <comment>Ce test permet de ... </comment>
        <input>
            <mytable>
                <row>
                    <field name="PATH" value="FOLDER1/FOLDER2/file.txt" />
                    <field name="AMOUNT" value="1.05247"/>
                    <field name="BEFORE_DATE" value="TODAY" />
                    <field name="AFTER_DATE" value="TODAY" />
                </row>
            </table>
        </input>
        <output>
            <table name="mytable">
                <row id="ligneOk">
                    <field name="PATH" value="file.txt" />
                    <field name="AMOUNT" value="1.05000"/>
                    <field name="BEFORE_DATE" value="TODAY - 360000" /> (today - 1 heure)
                    <field name="AFTER_DATE" value="2004-03-06 10:45:00.0" />
                </row>
            </table>
        </output>
    </case>
</cases>
```