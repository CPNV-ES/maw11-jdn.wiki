# Database

This file concerns the structure of our database for the MAW11 project.  
You'll find conceptual model and the logical model of the database, as well as information to help you better understand the structure.

## Conceptual Data Model

```mermaid
---
title: MAW11-JDN-MCD
---
classDiagram
    note "Project: MAW11 \n Title: JDN_MAW11-MCD \n Authors: DIEPERINK David, SCHNEIDER Julien, CHAUVEAU Nathan \n Version: 1.5 \n"

    class TypeDeChamp["Type de champ"] {
        numéro du type de champ$
        nom
    }

    class Statut {
        numéro du statut$
        nom
    }

    class Exercice {
        numéro de l'exercice$
        titre
    }

    class Champ {
        numéro du champ$
        label
    }

    class Reponse {
        numéro de réponse$
        valeur
    }

    class Realisation {
        numéro de réalisation$
        date de création
        date de modification
    }

    TypeDeChamp "0-N" -- "1-1" Champ : définit
    Statut "0-N" -- "1-1" Exercice : caractérise
    Exercice "0-N" -- "1-1" Champ : contient
    Exercice "0-N" -- "1-1" Realisation : possède
    Champ "0-N" -- "1-1" Reponse : assigner
    Realisation "1-N" -- "1-1" Reponse : inclut
```

## Logical Data Model

```mermaid
---
title: MAW11-JDN-MLD
---
classDiagram
	note "Project: MAW11 \n Title: JDN_MAW11-MLD \n Authors: DIEPERINK David, SCHNEIDER Julien, CHAUVEAU Nathan \n Version: 1.5 \n"

class exercises {
    pk(id_exercises)
    id_exercises Int
    title Text
    fk(id_status)
    id_status Int
}

class fields {
    pk(id_fields)
    id_fields Int
    label Text
    fk(id_exercises, id_fields_type)
    id_exercises Int
    id_fields_type Int
}

class fields_type {
    pk(id_fields_type)
    id_fields_type Int
    name Text
}

class status {
    pk(id_status)
    id_status Int
    name Text
}

class answers {
    pk(id_answers)
    id_answers Int
    value Text
    fk(id_fields, id_fulfillments)
    id_fields Int
    id_fulfillments Int
}

class fulfillments {
    pk(id_fulfillments)
    id_fulfillments Int
    created_at Date
    updated_at Date
    fk(id_exercises)
    id_exercises Int
}

status --|> exercises

exercises --|> fields
fields_type --|> fields

fields --|> answers

fulfillments --|> answers
fulfillments --|> exercises
```

## Entity Relational Diagram

```mermaid
---
title: MAW11-JDN-ERD
---
erDiagram
    fields_type {
        INTEGER id_fields_type PK
        TEXT name
    }

    status {
        INTEGER id_status PK
        TEXT name
    }

    exercises {
        INTEGER id_exercises PK
        TEXT title
        INTEGER id_status FK
    }
    exercises ||--o{ status : "has"

    fields {
        INTEGER id_fields PK
        TEXT label
        INTEGER id_exercises FK
        INTEGER id_fields_type FK
    }
    fields ||--o{ exercises : "contains"
    fields ||--o{ fields_type : "has"

    answers {
        INTEGER id_answers PK
        TEXT value
        INTEGER id_fields FK
        INTEGER id_fulfillments FK
    }
    answers ||--o{ fields : "relates to"
    answers ||--o{ fulfillments : "relates to"

    fulfillments {
        INTEGER id_fulfillments PK
        DATE created_at
        DATE updated_at
        INTEGER id_exercises FK
    }
    fulfillments ||--o{ exercises : "fulfills"
```

### List of available field types :

- single_line : Only one line of text
- single_line_list : Textarea
- multi_line : Textarea

### List of available exercise statuses :

- edit : In edit mode, the user can add fields to the exercise
- answering : In answering mode, the user can only answer the exercise.
- closed : In closed mode, the user can only see the answers to an exercise result.

## SQL Scripts

### 1. Creation of database

```sql
DROP TABLE IF EXISTS exercises;
DROP TABLE IF EXISTS fields;
DROP TABLE IF EXISTS fields_type;
DROP TABLE IF EXISTS status;
DROP TABLE IF EXISTS answers;
DROP TABLE IF EXISTS fulfillments;

CREATE TABLE fields_type (
    id_fields_type INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL
);

CREATE TABLE status (
    id_status INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL
);

CREATE TABLE exercises (
    id_exercises INTEGER PRIMARY KEY AUTOINCREMENT,
    title TEXT NOT NULL,
    id_status INTEGER,
    FOREIGN KEY (id_status) REFERENCES status(id_status)
);

CREATE TABLE fields (
    id_fields INTEGER PRIMARY KEY AUTOINCREMENT,
    label TEXT NOT NULL,
    id_exercises INTEGER,
    id_fields_type INTEGER,
    FOREIGN KEY (id_exercises) REFERENCES exercises(id_exercises),
    FOREIGN KEY (id_fields_type) REFERENCES fields_type(id_fields_type)
);


CREATE TABLE answers (
    id_answers INTEGER PRIMARY KEY AUTOINCREMENT,
    value TEXT,
    id_fields NOT NULL,
    id_fulfillments INTEGER,
    FOREIGN KEY (id_fields) REFERENCES fields(id_fields),
    FOREIGN KEY (id_fulfillments) REFERENCES fulfillments(id_fulfillments)
);


CREATE TABLE fulfillments (
    id_fulfillments INTEGER PRIMARY KEY AUTOINCREMENT,
    created_at DATE NOT NULL,
    updated_at DATE,
    id_exercises NOT NULL,
    FOREIGN KEY (id_exercises) REFERENCES exercises(id_exercises)
);
```

### 2. Insert fake data

```sql

INSERT INTO fields_type (name) VALUES ('single_line');
INSERT INTO fields_type (name) VALUES ('single_line_list');
INSERT INTO fields_type (name) VALUES ('multi_line');

INSERT INTO status (name) VALUES ('edit');
INSERT INTO status (name) VALUES ('answering');
INSERT INTO status (name) VALUES ('closed');

INSERT INTO exercises (title, id_status) VALUES ('Exercise with Status 1', 1);
INSERT INTO exercises (title, id_status) VALUES ('Exercise with Status 2', 2);
INSERT INTO exercises (title, id_status) VALUES ('Exercise with Status 3', 3);

INSERT INTO fields (label, id_exercises, id_fields_type) VALUES ('Fields linked to exercise 1 with type 1', 1, 1);
INSERT INTO fields (label, id_exercises, id_fields_type) VALUES ('Fields linked to exercise 1 with type 2', 1, 2);
INSERT INTO fields (label, id_exercises, id_fields_type) VALUES ('Fields linked to exercise 1 with type 3', 1, 3);
INSERT INTO fields (label, id_exercises, id_fields_type) VALUES ('Fields linked to exercise 2 with type 1', 2, 1);
INSERT INTO fields (label, id_exercises, id_fields_type) VALUES ('Fields linked to exercise 2 with type 2', 2, 2);
INSERT INTO fields (label, id_exercises, id_fields_type) VALUES ('Fields linked to exercise 2 with type 3', 2, 3);
INSERT INTO fields (label, id_exercises, id_fields_type) VALUES ('Fields linked to exercise 2 with type 1', 3, 1);
INSERT INTO fields (label, id_exercises, id_fields_type) VALUES ('Fields linked to exercise 2 with type 2', 3, 2);
INSERT INTO fields (label, id_exercises, id_fields_type) VALUES ('Fields linked to exercise 2 with type 3', 3, 3);

INSERT INTO answers (value, id_fields, id_fulfillments) VALUES ('Answer for field 1', 1, 1);
INSERT INTO answers (value, id_fields, id_fulfillments) VALUES ('Answer for field 2', 2, 1);
INSERT INTO answers (value, id_fields, id_fulfillments) VALUES ('Answer for field 3', 3, 2);
INSERT INTO answers (value, id_fields, id_fulfillments) VALUES ('Answer for field 4', 4, 4);
INSERT INTO answers (value, id_fields, id_fulfillments) VALUES ('Answer for field 5', 5, 3);
INSERT INTO answers (value, id_fields, id_fulfillments) VALUES ('Answer for field 6', 6, 3);
INSERT INTO answers (value, id_fields, id_fulfillments) VALUES ('Answer for field 7', 7, 5);
INSERT INTO answers (value, id_fields, id_fulfillments) VALUES ('Answer for field 8', 8, 5);
INSERT INTO answers (value, id_fields, id_fulfillments) VALUES ('Answer for field 9', 9, 5);

INSERT INTO fulfillments (id_exercises, created_at) VALUES (1,"2024-11-22 07:35:02");
INSERT INTO fulfillments (id_exercises, created_at) VALUES (1,"2024-10-22 08:35:02");
INSERT INTO fulfillments (id_exercises, created_at) VALUES (2,"2024-11-22 07:35:02");
INSERT INTO fulfillments (id_exercises, created_at) VALUES (2,"2024-09-22 07:35:02");
INSERT INTO fulfillments (id_exercises, created_at) VALUES (3,"2024-11-22 06:35:02");
INSERT INTO fulfillments (id_exercises, created_at) VALUES (3,"2024-08-22 07:35:02");
```

## Note conception :

- answers table : This table will store every answer related to a fields of an exercise
