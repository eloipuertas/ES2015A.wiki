# Definició d'una campanya
La definició de la campanya es fa en dues parts: la primera consisteix a definir la missió (s'ha de fer abans de l'escena del joc) i la segona (que es fa a l'escena del joc, abans de començar) que consisteix en la definició de la resta de paràmetres del joc (els jugadors i els seus edificis i unitats inicials). De fet, res impedeix fer totes dues coses abans d'executar la primera escena de la campanya, però les campanyes que hi ha predefinides estableixen les posicions inicials dels edificis a dins de l'escena, per la qual cosa cal dividir la definició en dues parts. Ara, bé, **s'ha de definir la missió abans d'executar la primera escena de la campanya.**

A la classe `GameInformation` (`Assets/Scripts/Gameplay/GameInformation.cs`), a dins de la funció `setGameMode`, s'ha d'indicar quines funcions es vol executar per tal de definir tota la informació de la campanya. Concretament, la funció `SetStoryBattle()` defineix els paràmetres de la missió i la quantitat inicial de recursos.

La segona part de la campanya, definir els jugadors, es fa a la classe `Main_Game` (`Assets/Scripts/Gameplay/Main_Game.cs`), a la funció `LoadCampaign()`. `Main_Game` forma part del controlador del joc (i per tant, és a totes les escenes de les campanyes). Cal indicar que la definició dels jugadors es fa mitjançant una crida a una funció del `GameInformation`.

# Pantalles de benvinguda
Quan es juga, es defineixen els paràmetres del joc i apareix una pantalla de benvinguda, des d'on es pot continuar endavant amb les missions. Després, a cada missió hi ha una pantalla amb la descripció de la història i els objectius. Aquestes pantalles depenen d'un script, `MissionScreen` (`Assets/Scripts/UI/game_init/MissionScreen.cs`), del qual cal tenir present el següent:
* Cada cop que s'inicia, l'escala de temps s'atura, mentre que torna a la normalitat quan s'executa `Close()` o  `LoadMainMenu()`
* **Sempre que s'utilitzi aquest script**, el GameObject que conté la instanciació del prefab de la pantalla ha de tenir el seu _name_ igual que la constant `MissionScreen.SCREEN_NAME`
* La funció `Close()` ha d'utilitzar-se només a dins de l'escena del joc
* Per passar al següent nivell, cal utilitzar `LoadNextLevel()`, que obre el nivell que segueix a l'actual, segons està definit a l'`EditorBuildSettings` de Unity.

# Paràmetres de la campanya
Són els mateixos que en el cas d'una batalla normal: definir la missió, els recursos del món i els paràmetres dels jugadors (humà i IA). Per sber-ne més, llegeix: [Definir una partida] (Definir-una-partida)

Recorda, és molt important **definir la missió abans d'executar la primera escena de la campanya**.