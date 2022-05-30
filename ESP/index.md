L’application BadSender contient des connecteurs qui permet d’envoyer directement un mail a un **fournisseur de services de messagerie** **( ESP ),** cette feature est diviser en deux parties.

### La partie Administrateur:

la premiere elle parmet a un administrateur de l’application badsender d’ajouter un ESP dans l’application suivant le type.

![Add esp profile](./add-esp-profile.png)

pour le moment on a 3 connecteurs ESP: 

- SendinBlue
- Actito
- DSC

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/38e2db4b-d265-4da2-a2ba-2cd08ac17724/Untitled.png)

Le formulaire de saisies des ESPs change suivant la selection de type de connecteur. Par example pour Actito on doit selectionner deux champs supplémentaires unique au connecteur: Entity et Target Table.

### La partie client:

La deuxieme partie de la feature ESP s’applique a la partie client de l’editeur de Mail.

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/92fe0395-9823-4049-a722-935be2cd4375/Untitled.png)

Dans l’example ci-dessus on a la liste des connecteurs en plus des fonctionnalités du téléchargements. Si un utilisateur choisi de cliquer sur un connecteur une modal s’ouvre avec un formulaire pour envoyer le connecteur.

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/31e6a6bf-c723-489e-a3d2-f2b9ba934af6/Untitled.png)