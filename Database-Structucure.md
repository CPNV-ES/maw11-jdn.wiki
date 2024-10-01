# Database Structure

This file concerns the structure of our database for the MAW11 project.  
You'll find the logical model of the database, as well as information to help you better understand the structure.

## Logical Data Model

```mermaid
---
title: MAW11-JDN
---
classDiagram
	note "Project: MAW11 \n Title: JDN_MAW11-MLD \n Authors: DIEPERINK David, SCHNEIDER Julien, CHAUVEAU Nathan \n Version: 1.0 \n"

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

status --|> exercises

exercises --|> fields
fields_type --|> fields
```

### List of available field types : 
* single_line : Only one line of text
* single_line_list : Textarea 
* multi_line : Textarea

### List of available exercise statuses :
* edit : In edit mode, the user can add fields to the exercise
* answering : In answering mode, the user can only answer the exercise.
* closed : In closed mode, the user can only see the answers to an exercise result.