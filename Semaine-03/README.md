Cette semaine, on a commencé à utiliser Arduino. À partir de différents exemples de code qui nous ont été fournis en classe, on a appris plusieurs possibilités de programmation.
J'ai réalisé qu'on pouvait créer des projets beaucoup plus complexes avec Arduino, puisqu'on n'est plus limités par le système de blocs de programmation.

Après le cours, j'ai utilisé le vibe coding pour créer un concept de jeu. Mon jeu se joue à deux joueurs qui doivent s'affronter en cliquant le plus rapidement possible 
sur leur bouton respectif. Chaque fois qu'un joueur appuie sur son bouton, une lumière s'allume. Le but est d'allumer toutes les lumières avant l'autre joueur. 
Le premier à réussir remporte donc la partie.


#include <Adafruit_CircuitPlayground.h>

int player1Position = 0;
int player2Position = 9;

bool gameOver = false

int player1Color[] = {255, 0, 0};    // RED
int player2Color[] = {0, 0, 255};    // BLUE

void setup() {
  CircuitPlayground.begin();

  // Start with all lights OFF
  CircuitPlayground.clearPixels();
  CircuitPlayground.setBrightness(50);
}

void loop() {

  // -------------------------
  // PLAYER 1 - BUTTON A
  // -------------------------

  if (CircuitPlayground.leftButton()) {

    if (!gameOver) {

      // Light the current pixel in Player 1's color
      CircuitPlayground.setPixelColor(
        player1Position,
        player1Color[0],
        player1Color[1],
        player1Color[2]
      );

      // Move Player 1 one pixel forward
      player1Position++;

      // Check if Player 1 filled the whole circle
      if (player1Position > 9) {
        gameOver = true;

        // Show winner
        for (int i = 0; i < 10; i++) {
          CircuitPlayground.setPixelColor(
            i,
            player1Color[0],
            player1Color[1],
            player1Color[2]
          );
        }
      }

      // Wait until button is released
      while (CircuitPlayground.leftButton()) {
        delay(10);
      }
    }
  }


  // -------------------------
  // PLAYER 2 - BUTTON B
  // -------------------------

  if (CircuitPlayground.rightButton()) {

    if (!gameOver) {

      // Light the current pixel in Player 2's color
      CircuitPlayground.setPixelColor(
        player2Position,
        player2Color[0],
        player2Color[1],
        player2Color[2]
      );

      // Move Player 2 one pixel backward
      player2Position--;

      // Check if Player 2 filled the whole circle
      if (player2Position < 0) {
        gameOver = true;

        // Show winner
        for (int i = 0; i < 10; i++) {
          CircuitPlayground.setPixelColor(
            i,
            player2Color[0],
            player2Color[1],
            player2Color[2]
          );
        }
      }

      // Wait until button is released
      while (CircuitPlayground.rightButton()) {
        delay(10);
      }
    }
  }

  delay(10);
}
