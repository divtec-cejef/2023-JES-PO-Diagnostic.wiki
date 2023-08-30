## Drag and Drop
### Préparation de la scène
1. aucune forme ne doit être inclue dans un Canva, cela créé un gros bug qui fait disparaitre la forme lorsqu'on la bouge.
2. Toutes les formes que l'on veut drag doivent posséder un collider 2D.
 
![collider](https://github.com/divtec-cejef/2023-JES-PO-Diagnostic/assets/94681675/f1d2345c-f701-4a8c-9063-1d74d0df7ecb)

3. Aucune forme ne doit posséder de position fixe. 

### Code
La première étape est de créer la fonction `OnMouseDrag()` Qui captera le drag du pointeur sur l'écran comme ceci : 

_private void OnMouseDrag(){_

   _Vector3 newPosition = Camera.main.ScreenToWorldPoint(Input.mousePosition);_

   _newPosition.z = 0;_

   _transform.position = newPosition;_
_}_

Ce code prend la position de la souris à chaque fois qu'elle bouge en maintenant le clic, il est important de fixer la position Z afin d'empêcher la forme de devenir invisible.
Ce code donne cela : 

![bloggif_64edbe0c3c555](https://github.com/divtec-cejef/2023-JES-PO-Diagnostic/assets/94681675/30069f9b-46ca-420c-8fe5-2d8576005e3c)

la prochaine étape consiste à récupérer la position de base de la forme afin qu'elle revienne à sa position initiale lorsqu'on la lâche.

_Vector3 startPosition;_


_void Start(){_

_startPosition = transform.position;}_


_private void OnMouseUp(){_

   _transform.position = startPosition;_
_}_

Le code mémorise la position de base de la forme et la réapplique au relâchement de la souris comme ceci : 

![bloggif_64edd3aea69af](https://github.com/divtec-cejef/2023-JES-PO-Diagnostic/assets/94681675/b6358197-ccb2-4273-95f1-d5d59385ffc8)


## Zoom de la loupe
### Préparation de la scène

La loupe est créée en 2 formes, le modèle de la loupe lui même et la lentille de la loupe qui est transparent.

Le modèle de la loupe doit posséder le script de drag et un collider afin que l'on puisse le bouger.

La lentille doit posséder un Sprite Mask (la forme dépend de celle de la lentille)

![loupe](https://github.com/divtec-cejef/2023-JES-PO-Diagnostic/assets/94681675/d4d4d5a9-a5c5-4fbe-a3dd-5a483695e6b6)

Pour la forme à agrandir, il faut l'ajouter sur la scène et la dupliquer. La forme dupliquée doit être 2,5 fois plus grande que la forme d'origine et placée aux mêmes coordonnées.

Le Sprite renderer de la forme agrandie doit être légerement modifié en changant le Mask interaction à visible inside mask au lieu de none.

![sprite-renderer](https://github.com/divtec-cejef/2023-JES-PO-Diagnostic/assets/94681675/ac001064-e909-4901-835c-f461a892e334)

### Code

Le code suivant permet de bouger la grande forme en même temps que la loupe ce qui permet de l'afficher dans la lentille de la loupe au bon endroit par rapport à la petite forme.

_[SerializeField]_

_private Transform smallSheet, bigSheet;_

_void Update()_
_{_
_bigSheet.position = smallSheet.position * 2 - transform.position;_
_}_

Voici le résultat : 

![bloggif_64eeeec0c7fd9](https://github.com/divtec-cejef/2023-JES-PO-Diagnostic/assets/94681675/c8c24b9e-3f38-4fab-b971-0625077985b7)


## Balayage de la poussière
### Préparation de la scène

La forme que l'on veut balayer doit être sur la scène avec un collider 2D.

![poussière](https://github.com/divtec-cejef/2023-JES-PO-Diagnostic/assets/94681675/f8fb924b-df99-4ff1-a8da-a32c9a167be9)

### Code

_private static int accompli;_

_private SpriteRenderer spriteRenderer;_

_private Material spriteMaterial;_

_private static int accompli;_

_private SpriteRenderer spriteRenderer;_

_private Material spriteMaterial;_

_private Color targetColor;_

_private Color originalColor;_

_private void Start()_
    _{_

   _spriteRenderer = GetComponent<SpriteRenderer>();_

   _spriteMaterial = spriteRenderer.material;_

   _originalColor = spriteMaterial.color;_

   _targetColor = originalColor;_
    
_}_

_private void OnMouseExit()_
_{_

_targetColor.a -= 0.2f;_

_originalColor = targetColor;_


_if (spriteMaterial.color.a < 0.6f)_
_{_
_Destroy(spriteRenderer.gameObject);_
_}_

_spriteMaterial.color = originalColor;_
_}_

Ce code capte la sortie du pointeur de la souris et augmente la transparence de la forme a chaque fois. Après que la transparence ait dépassé une certaine limite, la forme disparait.

Résultat : 

![bloggif_64ef2b1ad2e40](https://github.com/divtec-cejef/2023-JES-PO-Diagnostic/assets/94681675/434db3e5-4ec2-4eb7-a8c6-7039e714ae6f)
