# Första gången du kör applikationen
1. Öppna din webbläsare och ange URL: http://54.198.161.112:8080/login

2. Skapa ett konto/användare genom att trycka på "Create an account", fyll i username och password.

3. När du skapat på kontot loggas du automatiskt in. 


# Registrera övningar och aktiviteter i applikationen

1. Behåll webbläsaren uppe och fortsätt vara inloggad. Välj "fler verktyg" och  " verktyg för programmerar" (Chrome).

2. Plocka ut sessionsid under "network" --> "welcome" --> "Request headers" --> "cookie", det ska se ut på följande vis: JSESSIONID=1399113F80DB281F6122943A1DA9CB6G

3. Öppna din valda REST-klient och ange följande för att
 **lägga till en övning**:
POST

URL: http://54.198.161.112:8080/exercises/

Headers: 
Accept application/json
Content-Type: application/json
Cookie: klistra in sessionsid för att hämta aktiv session för inloggad user
Body:
Ange följande data alternativ liknande data:

`{
    "name": "Militärpress",
    "description": "Shoulders and triceps",
    "muscleGroup": "UPPER_BODY"
}`

**Lägg till en ny aktivitet för en övning/maskin**
POST

URL:  http://54.198.161.112:8080/exercises/{id}/exerciseactivities
_Tänk på att plocka med id från maskin/övning du lagt till_

Headers: 
Accept application/json
Content-Type: application/json
Cookie: klistra in sessionsid för att hämta aktiv session för inloggad user
Body:
Ange följande data alternativ liknande data:

`{
	"weight": 15
}`


**Hämta all aktivitet på viss övning/maskin**
GET

URL:   http://54.198.161.112:8080/exercises/{id}/
_Tänk på att plocka med id från maskin/övning du lagt till_

Headers: 
Accept application/json
Content-Type: application/json
Cookie: klistra in sessionsid för att hämta aktiv session för inloggad user


**Hämta din progress för en övning/maskin för önskad period**
GET

URL:    http://54.198.161.112:8080/exercises/{id}/progress
_Tänk på att plocka med id från maskin/övning du lagt till_
Headers: 
Accept application/json
Content-Type: application/json
Cookie: klistra in sessionsid för att hämta aktiv session för inloggad user
Body:

`{
	"from": "2019-05-03 17:17",
	"to": "2019-06-06 17:17"
}`

**Hämta ditt medelvärde för en övning/maskin för önskad period**
GET

URL:    http://54.198.161.112:8080/exercises/{id}/average
_Tänk på att plocka med id från maskin/övning du lagt till_

Headers: 
Accept application/json
Content-Type: application/json
Cookie: klistra in sessionsid för att hämta aktiv session för inloggad user
Body:

`{
	"from": "2019-05-03 17:17",
	"to": "2019-06-06 17:17"
}`




