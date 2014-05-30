Les fonctions de générations permettent de générer des données uniques qui ne sont pas pertinentes dans le cadre du test.
Elles sont utilisables dans les valeurs des ```field``` ainsi que les ```parameter``` des entités

|| Fonction || Exemple || Explication
| generateNumeric | ```
<field name="FIELD2">
  <generateNumeric precision="6,2"/>
</field>```| génère un nombre de 6 digits dont 2 décimales
Ex. : ```1234.56``` |
| generateInt | ```
<field name="FIELD2">
  <generateInt precision="3"/>
</field>```| génère un entier de 3 digits
Ex. : ```354``` |
| generateString | ```
<field name="FIELD2">
  <generateString precision="255"/>
</field>```| génère une chaine de 255 caractères |
| generateBoolean | ```
<field name="FIELD2">
  <generateBoolean />
</field>```| génère "true" ou "false" |
| generateDate | ```
<field name="FIELD2">
  <generateDate/>
</field>```| génère une ```Date```
Ex. : ```1997-01-01``` |
| generateDateTime | ```
<field name="FIELD2">
  <generateDateTime/>
</field>```| génère un ```DateTime```
Ex. : ```1997-01-01 03:54:05.0``` |

exemples :
* Utilisation avec un ```parameter```

{section}
{column:width=100%}
Dans l'entité (valeur par défaut) :
```
<entity id="MyEntity">
  <parameters>
    <parameter name="param1" default="titi"/>
    <parameter name="param2">
      <generateNumeric precision="23,2"/>
    </parameter>
  </parameters>
  <body>
    (...)
  </body>
</entity>
```

{column}

{column:width=100%}
Dans le tokio :
```
<create-entity name="MyEntity">
  <parameter name="param1" value=""/>
  <parameter name="param2">
    <generateString precision="50"/>
  </parameter>
</create-entity>
```
{column}
{section