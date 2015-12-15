Pour indiquer dans les données en ```input``` ou en ```output``` que la donnée en base est à NULL, positionner l'attribut ```null='true'``` sur les balises ```field``` et ```parameter``` des entités. Il est aussi possible de ne pas spécifier la ```value``` d'un paramètre d'une entité pour avoir le même comportement.
<u>Exemple</u> : 
```
<table name="AP_VL_QUARANTINE">
    <row>
        <field name="ANOMALY" value="1" />
        <field name="RESULT" null="true"/>
    </row>
</table>
```
