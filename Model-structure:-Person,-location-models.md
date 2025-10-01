```mermaid
erDiagram
  Country {
      CharField name
      CharField wikidata_id
      DecimalField latitude
      DecimalField longitude
  }
  Place {
      CharField name
      CharField wikidata_id
      DecimalField latitude
      DecimalField longitude
  }
  Street {
      CharField name
      CharField old_name_or_description
  }
  Address {
      CharField house_number
      CharField wikidata_id
      DecimalField latitude
      DecimalField longitude
  }
  PeriodOfResidence {
      CharField start
      CharField end
  }
  Person {
      CharField short_name
      CharField surname
      CharField first_names
      xxx yyy
  }
  Religion {
      CharField name
  }
    
  Country ||--o{ Place : ""
  Place ||--o{ Street : ""
  Street ||--o{ Address : ""
  Person ||--o{ PeriodOfResidence : ""
  PeriodOfResidence }o--|| Address : ""
  Person }o--o| Place : "birthplace of"
  Person }o--o| Place : "deathplace of"
  Person }o--o{ Religion : ""
  Person }o--o{ Person : "related to"
```