Step 1: Naviger til Tomcat programstien og find mappen conf, på windows: <br>
`C:\Program Files\Apache Software Foundation\Tomcat 8.5\conf`

Step 2: Overskriv server.xml filen i mappen, med filen som findes her `src/main/java/devTools/SSL Setup/server.xml`

Step 3: Åbn server.xml filen og find `keystoreFile="/Users/Filip/.keystore"`, denne sti skal ændres til den komplette sti
til .keystore filen i `src/main/java/devTools/SSL Setup/server`.

Step 4: Done. Nu kan du tilgå serveren via `https://localhost:8443`