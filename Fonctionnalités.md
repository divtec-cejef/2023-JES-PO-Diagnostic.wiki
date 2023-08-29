## Drag and Drop
### Préparation de la scène
1. aucune forme ne doit être inclue dans un Canva, cela créé un gros bug qui fait disparaitre la forme lorsqu'on la bouge.
2. Toutes les formes que l'on veut drag doivent posséder un collider 2D.
 
![collider](https://github.com/divtec-cejef/2023-JES-PO-Diagnostic/assets/94681675/f1d2345c-f701-4a8c-9063-1d74d0df7ecb)

3. Aucune forme ne doit posséder de position fixe. 

### code
La première étape est de créer la fonction `OnMouseDrag()` Qui captera le drag du pointeur sur l'écran comme ceci : 

`private void OnMouseDrag(){`

> `Vector3 newPosition = Camera.main.ScreenToWorldPoint(Input.mousePosition);`

> `newPosition.z = 0;`

> `transform.position = newPosition;`
`}`

Ce code prend la position de la souris à chaque fois qu'elle bouge en maintenant le clic, il est important de fixer la position Z afin d'empêcher la forme de devenir invisible.
Ce code donne cela : 

![bloggif_64edbe0c3c555](https://github.com/divtec-cejef/2023-JES-PO-Diagnostic/assets/94681675/30069f9b-46ca-420c-8fe5-2d8576005e3c)

la prochaine étape consiste à récupérer la position de base de la forme afin qu'elle revienne à sa position initiale lorsqu'on la lâche.

`Vector3 startPosition;`

> `void Start()`
`{`

> > `startPosition = transform.position;`
> `}`

`private void OnMouseUp(){`

> `transform.position = startPosition;`
`}`

Le code mémorise la position de base de la forme et la réapplique au relâchement de la souris comme ceci : 

![bloggif_64edd3aea69af](https://github.com/divtec-cejef/2023-JES-PO-Diagnostic/assets/94681675/b6358197-ccb2-4273-95f1-d5d59385ffc8)


## Zoom de la loupe

## Balayage de la poussière