# Intégrations

L'un des objectifs principaux de Nidou est de pouvoir centraliser les informations provenant de différents services scolaires.

## PRONOTE

PRONOTE est l'une des principales sources envisagées pour Nidou.

Les données potentiellement concernées pourraient inclure :

* emploi du temps ;
* notes ;
* devoirs ;
* absences ;
* informations ;
* messages.

**Important :** l'intégration réelle devra respecter les possibilités techniques et les conditions d'utilisation de PRONOTE. Le prototype actuel ne constitue pas une intégration officielle.

## Skolengo

School & Go fait également partie du concept de Nidou.

Selon les données accessibles, Nidou pourrait notamment récupérer certaines informations relatives à la restauration scolaire et aux services associés.

Comme pour PRONOTE, toute intégration réelle devra respecter les conditions techniques et contractuelles du service.

## Architecture future

À terme, les intégrations pourraient être isolées derrière une couche d'abstraction permettant à Nidou de présenter les données de différents services dans un format commun.

Cela permettrait à l'application de conserver la même expérience utilisateur même lorsque les données proviennent de sources différentes.
