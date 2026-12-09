# Extraire les infos de Wikidata

## Extraire la population concernée

```
SELECT ?person ?person_label ?birthyear ?deathyear ?gender ?gender_label ?conviction ?conviction_label ?deathplace ?deathplace_label
WHERE {

  ?person wdt:P31 wd:Q5; # tout humain 
          wdt:P1196 wd:Q8454; # mort de peine capitale
          wdt:P20 ?deathplace. # lieu de mort = ?deathplace
  
  ?deathplace wdt:P17 wd:Q30. # ?deathplace a comme pays USA
  ?deathplace rdfs:label ?deathplace_label. # récupérer son label
  FILTER(LANG(?deathplace_label) = 'en') # filtrer en anglais
  
  ?person rdfs:label ?person_label # récupérer son label
          FILTER(LANG(?person_label)='en'). # filtrer en anglais
  ?person wdt:P569 ?birthdate # date de naissance
          BIND(year(?birthdate) as ?birthyear). # année de naissance
  ?person wdt:P570 ?deathdate # date de mort
          BIND(year(?deathdate) as ?deathyear). # année de mort
  
  OPTIONAL {
    ?person wdt:P21 ?gender. # stocke le genre (optionnel)
    ?gender rdfs:label ?gender_label. # récupère son label
    FILTER(LANG(?gender_label) = 'en') # filtrer en anglais
    }
  
  OPTIONAL {
    ?person wdt:P1399 ?conviction. # idem avec motif de condamnation
    ?conviction rdfs:label ?conviction_label.
    FILTER(LANG(?conviction_label) = 'en')
    }
}
```

Problèmes jusqu'à présent:
- certaines personnes ont deux raison de mort, lignes dupliquées
- filtre par langue anglaise probablement pas un problème car Etats-Unis, mais à affiner si possible