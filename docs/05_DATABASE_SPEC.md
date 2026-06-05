# Database Specification

## Table: names

id
uuid

name_shan
text

name_english
text

meaning
text

gender
enum

symbolism
text

origin
text

slug
text

created_at
timestamp

updated_at
timestamp

## Indexes

slug
gender
name_shan
name_english

## Relationships

Future:
names
↔ favorites
↔ users