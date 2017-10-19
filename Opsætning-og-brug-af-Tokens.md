For at benytte din personlige token, skal du først have fat i den!  
Du får fat i din egen token ved at bruge loginfunktionen i http://localhost:8080/api/auth  
Du skal bruge @POST i din rest client.  
***
Indtast nedentående information
![Auth](https://image.prntscr.com/image/f39WKfLbR2K_GwkILyCr_w.png)
***
Tryk send!
***
Nu får du en statuskode 200 OK tilbage med en tilhørende besked!
![Token](https://image.prntscr.com/image/kLHYBCTJQquM0Jj8V9d_dg.png)
***
Det er din token! Den skal du bruge til at kunne interagere med serveren.  
Nu skal du indsætte din token i en HTTP header med "Bearer" foran. Tryk på Header for at finde det.  
Husk at tilføje en ny header med:  
Header name: Authorization  
Header value: Bearer + din token  
***
Se nedenstående billede som eksempel
![Headers](https://image.prntscr.com/image/A5zPVXoJQhSz5j91_Gbjiw.png)
***

Nu har du implementeret din token. Din token udløber hver 4. time, så der skal du logge ind igen gennem /Auth og få en ny token.  
Nu kan du bruge samtlige @GET og @POST metoder på serveren.
  
  
***
Hvis du har lyst til at se hvad der ligger i din token, så kan du hoppe ind på https://jwt.io/ og indsætte den!
