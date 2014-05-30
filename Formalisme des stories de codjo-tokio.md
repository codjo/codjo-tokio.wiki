Voici quelques exemples d'utilisation des nouvelles fonctionnalités apportées par la librairie de tests fonctionnels ([[codjo-tokio]]).

**NB** Cette page ne présente pas le formalisme simplifié introduit par le Kaizen TR 2009.

### Inclusion de fichiers de référentiel

	# Création d'un fichier de référentiel (.tokio)

```
<?xml version="1.0" encoding="ISO-8859-1"?>
<!DOCTYPE stories PUBLIC "-//AGF, Inc.//DTD stories 2.0//EN" "stories.dtd">
<stories>
   <story id="Referential">
      <comment>Référentiel</comment>
      <input>
        <table name="MY_TABLE">
          <row id="refRow">
            <field name="FIELD1" value="valueField1Row0"/>
            <field name="FIELD2" value="valueField2Row0"/>
          </row>
          <row>
            <field name="FIELD1" value="valueField1Row1"/>
            <field name="FIELD2" value="valueField2Row1"/>
          </row>
        </table>
      </input>
   </story>
</stories>
``` 

	# Inclusion du fichier de référentiel dans une story spécifique


