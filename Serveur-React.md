Ici la documentation de l'utilisation et du développement sur le serveur react.

## Création d'un composant standard

Pour s'abonner aux évenements en émission et réception du controller, il faut importer l'instance { controller } et ensuite utiliser le design pattern ci-dessous :

```js

import {useEffect, useRef} from 'react';
import {appInstance} from "../../../controller/index.js";

const StandardComponent = () => {
    const instanceName = 'StandardComponent'; // Nom d'instance du composant
    const verbose = true;

    // CALL CONTROLLER
    const [controller] = useState(appInstance.getController());

    // Initialisation de la référence avec un objet contenant le nom d'instance
    // et la fonction de traitement des messages.
    // Peux contenir d'autres propriétés utiles pour le composant. (fonctions, variables, etc.)
    const {current} = useRef({
        nomDInstance,
        traitementMessage: (msg) => {
            console.log('Traitement message NoyauAccueil:', msg);
        }
    });

    useEffect(() => {
        // S'abonner avec la référence actuelle du composant
        controller.subscribe(current, ['test_send'], ['test_receive']);

        // Fonction de nettoyage pour se désabonner lors du démontage du composant
        return () => {
            controller.unsubscribe(current, ['test_send'], ['test_receive']);
        };
    }, [current, controller]); // Dépendances requises pour le fonctionnement

    return (
        <div>
            <h1>StandardComponent</h1>
        </div>
    );
};

export default StandardComponent;
```
