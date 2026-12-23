# Mes réponses : atelier 1

Écrivez à la place des points de suspension. Une ou deux phrases suffisent.

**Prénom ou binôme :** …Yam

## Question 1 (étape 3)

Complétez le schéma avec les noms et les adresses des équipements.

```
Équipement qui envoie les ordres :     écran opérateur
Son adresse :                          …192.168.1.20
        |
        v
Équipement qui commande le moteur :  automate
Son adresse :                         192.168.1.10
        ^
        |
Équipement qui demande l'état :      Supervision 
Son adresse :                          192.168.1.30
```

## Question 2 (étape 4)

Recopiez la ligne qui contient le code. Quel équipement l'a envoyée, et à quel équipement ?

…13:05:54  192.168.1.20  192.168.1.10  ordre=ARRETER code=tapis-42 
de 192.168.1.20 **ecran operateur** à 192.168.1.10 **automate**

## Question 3 (étape 4)

Sur l'écran opérateur, le code est caché par des points quand on le tape. Cela suffit-il à le protéger ? Pourquoi ?

…non, cela le camoufle sur l'IHM mais il est écrit en clair dans les logs donc facile à récupérer  

## Question 4 (étape 6)

Avec le chiffrement, que ne peut-on plus lire en écoutant le réseau ? Que voit-on encore ?
on ne peut plus lire aucune infos concernant l'état , le nb de pièces, le mot de passe. on continue à lire l'horodatage et qui communique avec qui (les adresses IP des équipements) 
…

## Question 5 (étape 6)

Pourquoi fallait-il changer le code, en plus d'activer le chiffrement ?
pcq l'ancien code est compromis ou risque de l'être
…
