**Body content type:** application/json

**Editor view:** Text input

Da der ikke er lavet et interface endnu, bruges Advanced REST client til at teste forskellige inputs. For at Advanced REST client skal virke, skal serveren køre. Følgende post metoder testes således:

# POST

## **Create user**

Request url: http://localhost:8080/api/users

For at lave en bruger skal følgende parametre fyldes ud:
* password
* firstName
* lastName
* email
* description
* gender
* major
* semester: (dette er en integer og skal ikke stå i " ") 

![](https://github.com/Distribuerede-Systemer-2017/NexusROFL/blob/master/Project%20Mangement/Billeder%20advanced%20REST%20client/Create%20name.png?raw=true)

## **Create event**

Request url: http://localhost:8080/api/events

For at lave et event skal følgende parametre fyldes ud:

* owner_id: (integer)
* title 
* startDate: "år-måned-dag 00:00:00" (skal oprettes på eller efter nuværende tidspunkt)
* endDate: "år-måned-dag 00:00:00" (skal oprettes på eller efter nuværende tidspunkt)
* description

![](https://github.com/Distribuerede-Systemer-2017/NexusROFL/blob/master/Project%20Mangement/Billeder%20advanced%20REST%20client/Create%20event.png?raw=true)

## **Create post**

Request url: http://localhost:8080/api/posts

Et post kan laves på 3 forskellige måder:
1. Som opslag (intet event id eller parent id)
Her udfyldes følgende parametre:
* owner (integer)
* content (selve teksten)

![](https://github.com/Distribuerede-Systemer-2017/NexusROFL/blob/master/Project%20Mangement/Billeder%20advanced%20REST%20client/Post.png?raw=true)

2. Som kommentar til et event (bruger event id, ikke parent id).
Her udfyldes følgende parametre:
* owner (integer)
* content (selve teksten)
* event (eventets id - integer)

![](https://github.com/Distribuerede-Systemer-2017/NexusROFL/blob/master/Project%20Mangement/Billeder%20advanced%20REST%20client/Comment%20to%20event.png?raw=true)

3. Som svar til en kommentar (bruger parent id)
* owner (integer)
* content (selve teksten)
* parent (postets id - integer)

![](https://github.com/Distribuerede-Systemer-2017/NexusROFL/blob/master/Project%20Mangement/Billeder%20advanced%20REST%20client/Comment%20to%20comment.png?raw=true)

## **Subscribe to event**

Request url: http://localhost:8080/api/events/subscribe

Subscribe to event bruges når en bruger skal tilmelde sig til et event. Her skal kun bruges brugerensid og id'et på eventet man vil tilmelde sig.

Følgende parametre skal indtastes:
* user_id: (integer)
* event_id: (integer)

![](https://github.com/Distribuerede-Systemer-2017/NexusROFL/blob/master/Project%20Mangement/Billeder%20advanced%20REST%20client/Subscribe%20to%20event.png?raw=true)
