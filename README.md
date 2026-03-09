# Astronaut Career Tracking System (ACTS) REST API

## Description

The REST API allows a user to:

- Create a person.
- Get all persons.
- Get a specific person by name.
- Create an Astronaut Duty for a person.
- Get a persons Astronaut Duties.

## Updates that I made

I worked on the following updates:

- Making sure each endpoint performed the appropriate task
  - a GET to /person returns all persons or an empty list
  - a POST to /person creates a person in the database
  - a GET to /person/{name} returnes the first person with the given name (Ideally these names will be unique)
  - a POST to /astronautduty creates an astronaut duty for the person with the given name
  - a GET to /astronautduty/name returns the person and their astronaut duties for the given name
- Adding error handling
  - In the case that a GET request is made to /person/{name} and there is no person with such name, a simple 404 error is returned with a message
  - In the case that a POST request is made to /astronautduty and the there is no person or astronaut with the name a 404 error is returned with a message
  - In the case that a GET request is made to /astronautduty/{name} and there is no person or astronaut with the name a 404 error is returned with a message

## Focus of Work

Most of my work centered around the Frontend application. If I were to continue with this project, I would work on adding better support for astronauts with the same names as well as revisiting the rules for astronaut duties and activity such as retiring the astronauts.
