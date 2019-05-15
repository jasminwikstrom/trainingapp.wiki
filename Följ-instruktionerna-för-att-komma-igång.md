Observera att URL kommer att förändras inför redovisningstillfälle då allt kommer att köras via molnet. Detta publiceras närmare redovisningen då vissa funktioner kostar hos aws.

Skapa en user:
URL:localhost:8080/weight
Headers:
Accept application/json
Content-Type application/json

POST
Body:
    {
        
        "name": "Jasmin",
        "username": "jaw89",
        "goals": "stronger"
        
    }


Lägg till en exercise:
URL:localhost:8080/exercises/
Headers:
Accept application/json
Content-Type application/json

POST
Body:
    {
        
        "name": "Legpress",
        "muscleGroup": "LOWER_BODY",
        "userId": "1"
        
    }

Lägg till en activity:
URL:localhost:8080/exercises/3/exerciseactivities
Headers:
Accept application/json
Content-Type application/json

POST
Body:
{
	
	"weight": 90
	
}

Lägg till vikten på en user:
URL:localhost:8080/weight/1/weighttrack
Headers:
Accept application/json
Content-Type application/json

POST
Body:
    {
        
        "weight": "85"
        
        
    } 

Hämta progress:
URL:localhost:8080/exercises/3/progress
Headers:
Accept application/json
Content-Type application/json

GET
Body:
{
	"from": "2019-05-03 17:17",
	"to": "2019-06-06 17:17"
}

Hämta average:
URL:localhost:8080/exercises/3/average
Headers:
Accept application/json
Content-Type application/json

GET
Body:
{
	"from": "2019-05-03 17:17",
	"to": "2019-06-06 17:17"
}





