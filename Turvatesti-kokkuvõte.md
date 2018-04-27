* Hetkel on olemas AB salvestades Password hashing. Samuti on implementeeritud xss injection, Näiteks uut portfooliot tehes pannes nimeks <script>alert(document.cookie);</script> ei kuva alerti, mis näitaks cookiet. 
Implementeeritud on ka sql injection. Testitud OR 1=1 injection, kuid backend ei tagasta midagi.

* Projekt on open-source ja meie Github lehel on kirjas ka meie andmebaasi aadress ja parool.

* Mida parandada? Võiksime implementeerida Spring security, mis annaks authenticationi ja authorizationile parema turvalisuse, aitaks näiteks fixation, clickjacking, cross site request forgery asjade vastu.