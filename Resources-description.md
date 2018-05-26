## User
- id
- firstName
- lastName
- email
- phone
- address
- birthDate
- gender
- privilegesLevel
- avatar

## UserAuth
- email
- password

## City
- id
- name
- idCountry

## Country
- id
- name

## Species
- id
- name

## Race
- id
- name
- idSpecies

## Animal
- id
- name
- gender
- ageRange
- sizeRange
- isDewormed
- isVaccinated
- isSterilized
- description
- lastLocation
- dateCreated
- idRace

## AnimalPhotos
- id
- dateCreated
- photo

## Posts
- id
- dateCreated
- dateFinished
- status

## Favorites
- id
- dateCreated
- idUser
- idPost

## Forms
- id
- dateCreated
- status
- description
- idUser
- idPost

## Reviews
- id
- dateCreated
- description
- score
- idUser
- idPost

## Comments
- id
- description
- dateCreated
- status
- idUser
- idPost

## Reports
- id
- description
- dateCreated
- status
- idUser
- idPost

## Notifications
- id
- description
- dateCreated
- status
- idUser
- idPost

## FormQuestions
- id
- question
- dateCreated

## FormAnswers
- id
- answer
- dateCreated
- idFormQuestions
- idPost

// revisar el sistema de como será: Questions, Answers, Forms & Posts.




