# Welcome to Family Migration Research
## Introduction
Family Migration Research (FMR) is a webapp that tracks the movement of families over 4 generations. It collects a sample of people who were born in a given place and time and returns statistics of where the decedents or ancestors moved to. 

## What external dependencies does FMR use?
### Familysearch API
FMR relies heavily on the Familysearch database for the records of people that make up the research samples.

### Google Maps
The migration of families are plotted on maps using the Google Maps api.

## What Technologies are used in FMR?
### PHP
the Server is written in PHP. 

### react.js
Some elements of the client are written in react to make the page more responsive. These include saving searches under groups of searches.

### postgres sql
The php server connects to a postgres sql server for data persistance. 
