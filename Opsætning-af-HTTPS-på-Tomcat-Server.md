Step 1: åben terminalen og cd til  `%JAVA_HOME%/bin` <br>
På Windows: `C:\Program Files\Java\jdk1.8.0_111\bin`

Step 2: Kør dette i terminalen: `keytool -genkey -alias tomcat -keyalg RSA`

Step 3: Udfyld spørgsmålene, VIGTIGT at du sætter `Keystore password` til at være password, alt andet kan du udfylde som du vil.

Step 1: Naviger til Tomcat programstien og find mappen conf, på windows: <br>
`C:\Program Files\Apache Software Foundation\Tomcat 8.5\conf`

Step 2: Overskriv server.xml filen i mappen, med filen som findes her `src/main/java/devTools/SSL Setup/server.xml`

Step 3: Åbn server.xml filen og find `keystoreFile="/Users/Filip/.keystore"`, her skal du ændre `Filip` til din bruger

Step 4: Done. Nu kan du tilgå serveren via `https://localhost:8443`