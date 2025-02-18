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
