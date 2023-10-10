# Bouton pour changer de scène

Cette page à pour but de vous montrer comment rajouter un bouton capable de vous faire changer de scène lors d'un clique dessus

## rajout d'une nouvelle scène

pour rajouter la nouvelle scène il suffit d'aller dans le dossier scène et faire un _clique droit -> create -> scene_

Une scène devrait apparaitre vierge de tout contenu sauf une caméra et un event systeme

## rajout du bouton et ajustement de sa taille

Une liste déroulante avec le nom de votre scène à du apparaître sur un des coté du votre écran

Faites un clique droit dans l'espace vide sous la liste déroulante et allez dans _UI -> Button - TexteMeshPro_

![image](https://github.com/divtec-cejef/2023-JES-PO-Diagnostic/assets/94681686/fbc41389-7392-4820-8f7b-f59da785ebc1)

Votre liste déroulante devrai ressembler à ça

![image](https://github.com/divtec-cejef/2023-JES-PO-Diagnostic/assets/94681686/3272cd1e-f9ac-45f4-9836-31267b5eda1d)

pour régler le problème de la taille du bouton aller dans le Canvas et ses propriétés apparaitront dans l'inspecteur

![image](https://github.com/divtec-cejef/2023-JES-PO-Diagnostic/assets/94681686/8892342b-456d-465f-93fc-4efa3661f350)

Dans les propriété partie _Canvas -> Render mode_ changer la en _Screen space - camera_, une option Render camera est apparue cliquez dessus et choisissez la "Main camera" donnée de base lors de la création de la scène, le bouton devrai maintenant avoir une taille raisonnable comparé à la scène

## rajout du script de changement de scène sur le bouton

Allez dans le dossier _script -> global_ et glissez "button" dans les propriétés du bouton

une section comme cela à du apparaitre

![image](https://github.com/divtec-cejef/2023-JES-PO-Diagnostic/assets/94681686/8142d0cf-6314-4aec-aa41-f698a088514e)

Dans les propriétés du bouton, dans "OnClick" appuyez le petit plus et des options se rajoutent glissez y le script qui est les propriétés dans le "None"

![image](https://github.com/divtec-cejef/2023-JES-PO-Diagnostic/assets/94681686/a0ba4b84-f81e-415a-a119-2fbc31d87392)

Une fois le script rajouté une liste déroulant se débloque et porte le nom "No function" choisissez la fonction _changerScene(int)_

![image](https://github.com/divtec-cejef/2023-JES-PO-Diagnostic/assets/94681686/24897f2a-f620-48cf-9e60-731066e94a6e)

un champ avec un valeur c'est rajouté c'est le numéro de la scène sur la quel vous voulez changer

pour trouver le numéro des scènes utilisez _CTRL + SHIFT + B_

![image](https://github.com/divtec-cejef/2023-JES-PO-Diagnostic/assets/94681686/f8fbdeea-3f35-4cad-9d2f-37e182ee460b)

en haut vous trouvez tout les numéros des scènes, choisissez la scène vous voulez aller

si aucune scène et affiché en haut, cliquez simplement sur _Add Open Scenes_ cela vous rajoutera vos scènes

ATTENTION DE NE PAS METTRE LA MÊME VALEUR QUE LE NUMÉRO DE VOTRE SCÈNES SINON AUCUN CHANGEMENT SERA VISIBLE

vous pouvez changer la taille de votre bouton ou le déplacer à l'aide de ses propriété, mais maintenant clique sur le bouton devrai vous chargez sur une autre scène

## Tester le fonctionnement

Il vous suffit de cliquer sur la flèche au centre haut de votre écran alors que vous êtes sur la scène que nous venons de construire et de cliquer, si vous apparaissez sur une autre scène du projet c'est que tout est réussi