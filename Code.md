# Introduction
Pour que ca fonctionne j'ai combiné deux programmes différents en un pour faire fonctionner les limitSwitches et le panneau en même temps. Dans cette page je vais t'expliquer comment le code fonctionne en le séparant en plusieurs section les décrire un par un.

## Imports

Pour les imports le code utilise deux extensions:
 
 * [ezButton](https://github.com/ArduinoGetStarted/button)

 * [TM1637Display](https://github.com/avishorp/TM1637)

J'utilise **ezButton** pour gérer les limitSwitches  et j'utilise l'extension **TM1637Display** pour afficher les chiffres sur le panneau.

Pour utiliser les extensions ont doit les importer pour faire cela on utilise c bout de code au lignes **9** et **10** 
`#include <ezButton.h> #include <TM1637Display.h>` et maintenant ont est prêt a les utiliser!

## Constantes

Ensuite il faut créer une instance de notre panneau a 7 segments pour afficher les points dessus. Mais avant de faire ca ont va créer des Constantes qui vont contenir les ports des câbles **CLK** et **DIO** du panneau qui dans le cas si dessous sont les ports 9 et 10.

`#define CLK 9`

`#define DIO 10`

## Construction du Panneau

Pour créer une instance du panneau dans le code il faut utiliser un constructeur de Display comme indiqué plus bas.
`TM1637Display display = TM1637Display(CLK, DIO);`
Ont crée un TM1937Display nommé display et qui a un **CLK** branche dans le port **9** et un **DIO** branche dans le port **10**.

## Construction des LimitSwitches

Pour créer une instance de limitSwitch il faut utiliser un type de variable nommée **ezButton** et qui est fournie par l'extension ezButton. Comme indiqué plus bas.

`ezButton limitSwitchA(7);`

Ont crée une instance ezButton nommée LimitSwitchA qui va représenter la limitSwitchA de notre Arduino et ont lui dit que elle est branchée dans le port numéro 7 de la carte Arduino.

## Variables
