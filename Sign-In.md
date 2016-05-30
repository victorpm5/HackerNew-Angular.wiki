# Descripció del procés d'inici de sessió d'usuari des del client angular

Donat el client web Angular que conforma el Front-End de la nostra aplicació, es pot fer inici de sessió des de qualsevol pantalla. El procés d'inici de sessió consisteix en una crida al servidor Ruby passantli com a parametre la URL des de la qual efectuem el login. El servidor ruby processa l'inici de sessio vinculat amb la compta de google i, un cop verificada la identitat de la persona, retorna a la URL especificada pel client angular durant la crida. No obtant, en retornar a la URL, a més a més, s'afegeix com a parametre el token de la persona i el seu identificador d'usuari, d'aquesta manera el client angular té a la seva disposició el identificador i el token de l'usuari.

En resum:

1. El client angular fa una petició d'inici de sessió al servidor ruby passant-li com a parametre la url des de la que crida.
2. El servidor ruby gestiona el procés d'inici de sessió amb Google de la mateixa manera que si executem des del Front-End ruby.
3. El servidor ruby retorna a la URL passada com a parametre en el pas 1 i inclou com a parametres de la URL el token i el id de l'usuari.
4. El client Angular té a la seva url el id de l'usuari i el seu token i pot fer les operacions pertinents

![](https://drive.google.com/file/d/0B0lNDEMBxWvdSHg1MlBORGRab0U/preview)
https://drive.google.com/file/d/0B0lNDEMBxWvdSHg1MlBORGRab0U/preview