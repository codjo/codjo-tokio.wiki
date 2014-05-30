Il est possible de faire générer automatiquement les données référencées par une clé étrangère.

#### Exemple :

Soient les tables suivantes :
```
AP_INSTRUMENT (INSTRUMENT_CODE varchar(255),
               DEVISE_CODE varchar(3),
               DES_TRUCS varchar(255))

AP_DEVISE (DEVISE_CODE varchar(3),
           DEVISE_LABEL varchar(255),
           COUNTRY_CODE varchar(3))

AP_COUNTRY (COUNTRY_CODE varchar(3),
            COUNTRY_LABEL varchar(255))
```

Soient les clés étrangères suivante :
```
AP_INSTRUMENT(DEVISE_CODE) => AP_DEVISE(DEVISE_CODE)

AP_DEVISE(COUNTRY_CODE) => AP_COUNTRY(COUNTRY_CODE)
```

Soit le tokio suivant (en entrée) :
```xml
<AP_INSTRUMENT>
    <row autoComplete="true">
        <INSTRUMENT_CODE value="FR0010004796"/>
        <DEVISE_CODE value="EUR"/>
    </row>
    <row autoComplete="true">
        <INSTRUMENT_CODE value="US0100405687"/>
        <DEVISE_CODE value="USD"/>
    </row>
    <row>
        <INSTRUMENT_CODE value="UK0100054616"/>
        <DEVISE_CODE value="GBP"/>
    </row>
</AP_INSTRUMENT>

<AP_DEVISE>
    <row autoComplete="true">
        <DEVISE_CODE value="GBP"/>
        <DEVISE_LABEL value="Devise GBP"/>
        <COUNTRY_CODE value="GB"/>
    </row>
    <row autoComplete="true">
        <DEVISE_CODE value="JPY"/>
    </row>
</AP_DEVISE>
```

Les lignes ```EUR``` et ```USD``` seront insérées automatiquement dans la table ```AP_DEVISE```.
Les lignes ```GB``` et ```Z``` seront insérées automatiquement dans la table ```AP_COUNTRY```.

Voici les tables ```AP_DEVISE``` et ```AP_COUNTRY``` finales en équivalent tokio :
```xml
<AP_DEVISE>
    <row>
        <DEVISE_CODE value="GBP"/>
        <DEVISE_LABEL value="Devise GBP"/>
        <COUNTRY_CODE value="GB"/>
    </row>
    <row>
        <DEVISE_CODE value="JPY"/>
        <DEVISE_LABEL value="Z"/>
        <COUNTRY_CODE value="Z"/>
    </row>
    <row>
        <DEVISE_CODE value="EUR"/>
        <DEVISE_LABEL value="Z"/>
        <COUNTRY_CODE value="Z"/>
    </row>
    <row>
        <DEVISE_CODE value="USD"/>
        <DEVISE_LABEL value="Z"/>
        <COUNTRY_CODE value="Z"/>
    </row>
</AP_DEVISE>

<AP_COUNTRY>
    <row>
        <COUNTRY_CODE value="GB"/>
        <COUNTRY_LABEL value="Z"/>
    </row>
    <row>
        <COUNTRY_CODE value="Z"/>
        <COUNTRY_LABEL value="Z"/>
    </row>
</AP_COUNTRY>
```
