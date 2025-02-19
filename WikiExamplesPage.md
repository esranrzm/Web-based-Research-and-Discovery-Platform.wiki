# First Example
* This is a query that queries finds people who were born in 2000-01-01 at the midnight.
```
Select ?PersonALabel ?occupationLabel where {
  ?PersonA wdt:P569 "2000-01-01T00:00:00Z"^^xsd:dateTime.
  ?PersonA wdt:P106 ?occupation.
  SERVICE wikibase:label {
    bd:serviceParam wikibase:language "en" .
  }
} LIMIT 10
```

# Example 2
* this query returns top 10 populous countries
```
SELECT ?country ?countryLabel ?population
WHERE
{
  ?country wdt:P31/wdt:P279* wd:Q3624078;
           wdt:P1082 ?population.
  SERVICE wikibase:label { bd:serviceParam wikibase:language "en". }
}
ORDER BY DESC(?population)
LIMIT 10
```

# Example 3
* This query finds all instances of fictional human and tests if their label starts with Mr.
```
SELECT ?human ?label
WHERE
{
  ?human wdt:P31 wd:Q15632617;
         rdfs:label ?label.
  FILTER(LANG(?label) = "en").
  FILTER(STRSTARTS(?label, "Mr. ")).
}
```
