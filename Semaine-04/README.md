Cette semaine, on a approfondi notre compréhension d'Arduino. En classe, on a appris à réaliser des choses beaucoup plus complexes avec le code et 
à explorer davantage les possibilités de la plateforme.

Après le cours, on devait encore une fois développer un projet à l'aide du code. J'ai donc utilisé le vibe coding pour explorer une nouvelle idée.
Mon concept était de créer un système capable de détecter si une boisson avait été spiked (contaminée à l'insu de la personne) dans un contexte de bar ou de club.

J'ai utilisé ChatGPT pour m'aider à développer le code et à concrétiser mon idée. Cependant, j'ai rapidement réalisé que le projet ne serait pas 
réalisable avec le matériel dont je disposais, puisque je n'avais pas accès aux capteurs nécessaires pour détecter les substances recherchées.

Malgré cela, j'ai tout de même réussi à développer quelques lignes de code, que j'ai ajoutées ci-dessous.


if (sensorValue < 300) {
  display.println("DRINK: OK");
  digitalWrite(GREEN_LED, HIGH);
}

else if (sensorValue < 600) {
  display.println("WARNING");
  digitalWrite(YELLOW_LED, HIGH);
}

else {
  display.println("DANGER");
  digitalWrite(RED_LED, HIGH);
  tone(BUZZER, 1000);
}



-----------------------------


if (colorChange && conductivityChange) {
    // HIGH WARNING
}
else if (colorChange || conductivityChange) {
    // POSSIBLE CONTAMINATION
}
else {
    // NO UNUSUAL CHANGES
}

------------------------------

if (colorChange) riskScore += 2;
if (gasLevel > threshold) riskScore += 3;
if (conductivityChange) riskScore += 2;

------------------------------


if (riskScore >= 6) {
    // HIGH ALERT
}
else if (riskScore >= 3) {
    // CAUTION
}
else {
    // NORMAL
}
