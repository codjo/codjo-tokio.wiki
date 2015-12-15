Les fonctions de générations permettent de générer des données uniques qui ne sont pas pertinentes dans le cadre du test.
Elles sont utilisables dans les valeurs des ```field``` ainsi que les ```parameter``` des entités

<table>
<tr><th>Fonction</th><th>Exemple</th><th>Explication</th></tr>
<tr><td>generateNumeric</td><td>
&lt;field name="FIELD2"&gt;<br/>
&nbsp;&nbsp;&lt;generateNumeric precision="6,2"/&gt;<br/>
&lt;/field&gt;
</td><td>génère un nombre de 6 digits dont 2 décimales<br/>Ex. : `1234.56`</td></tr>

<tr><td>generateInt</td><td>
&lt;field name="FIELD2"&gt;<br/>
&nbsp;&nbsp;&lt;generateInt precision="3"/&gt;<br/>
&lt;/field&gt;
</td><td>génère un entier de 3 digits<br/>Ex. : `354`</td></tr>

<tr><td>generateString</td><td>
&lt;field name="FIELD2"&gt;<br/>
&nbsp;&nbsp;&lt;generateString precision="255"/&gt;<br/>
&lt;/field&gt;
</td><td>génère une chaine de 255 caractères</td></tr>

<tr><td>generateBoolean</td><td>
&lt;field name="FIELD2"&gt;<br/>
&nbsp;&nbsp;&lt;generateBoolean/&gt;<br/>
&lt;/field&gt;
</td><td>génère "true" ou "false"</td></tr>

<tr><td>generateDate</td><td>
&lt;field name="FIELD2"&gt;<br/>
&nbsp;&nbsp;&lt;generateDate/&gt;<br/>
&lt;/field&gt;
</td><td>génère une ```Date```<br/>Ex. : `1997-01-01`</td></tr>

<tr><td>generateDateTime</td><td>
&lt;field name="FIELD2"&gt;<br/>
&nbsp;&nbsp;&lt;generateDateTime/&gt;<br/>
&lt;/field&gt;
</td><td>génère un ```DateTime```<br/>Ex. : `1997-01-01 03:54:05.0`</td></tr>
</table>

exemples :
* Utilisation avec un ```parameter```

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

Dans le tokio :
```
<create-entity name="MyEntity">
  <parameter name="param1" value=""/>
  <parameter name="param2">
    <generateString precision="50"/>
  </parameter>
</create-entity>
```