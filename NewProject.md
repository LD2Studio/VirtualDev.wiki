# Création d'un nouveau projet avec VirtualDev

## Prérequis

**VirtualDev** est un framework Javascript pour développer des applications Web 3D. Il est donc nécessaire d'avoir plusieurs outils installés sur sa machine.

- Un éditeur de code (par exemple [Visual Studio Code](https://code.visualstudio.com/)).
- Un serveur Web de dévelopement local (par exemple [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) pour Visual Studio Code).
- [Node.js](https://nodejs.org) pour installer les bibliothèques de VirtualDev sur sa machine.

## Création d'un nouveau projet

Un projet VirtualDev est contenu dans un dossier.

- Créer un nouveau dossier sur votre machine (exemple : `mon-projet-virtualdev`).
- Lancer Visual Studio Code et ouvrir le dossier `mon-projet-virtualdev`.
- Ouvrir un terminal dans Visual Studio Code (Menu `Terminal` > `Nouveau Terminal` ou le raccourci `CTRL+J`).
- Dans le terminal, saisir la commande suivante pour installer VirtualDev sur votre machine:
    ```bash
    npm i git+https://github.com/LD2Studio/VirtualDev.git
    ```
    Un sous-dossier `node_modules` ainsi qu'un fichier `package.json` apparaitront dans le dossier `mon-projet-virtualdev`.
- Créer un nouveau fichier nommé `index.html`.
- Copier le contenu suivant dans le fichier `index.html`:

    ```html
    <html>
        <head>
            <meta charset="utf-8">
            <meta name="viewport" content="width=device-width, initial-scale=1.0">
            <title>Mon Projet VirtualDev</title>
            <script type="importmap">
                {
                    "imports": {
                        "three" : "./node_modules/three/build/three.module.js",
                        "three/addons/": "./node_modules/three/examples/jsm/",
                        "tweakpane" : "./node_modules/tweakpane/dist/tweakpane.js",
                        "virtualdev" : "./node_modules/virtualdev/dist/virtualdev.es.js"
                    }
                }
            </script>
            <script type="module" src="main.js"></script>
        </head>
        <body>
        </body>
    </html>
    ```

- Créer un nouveau fichier nommé `main.js`.
- Copier le contenu suivant dans le fichier `main.js`:

    ```js
    import * as THREE from 'three'
    import VDEV from 'virtualdev'

    const app = VDEV.init(THREE, {
        interactive: true
    })

    const cube = new THREE.Mesh(
        new THREE.BoxGeometry(),
        new THREE.MeshMatcapMaterial()
    )
    app.scene.add(cube)
    ```

- Lancer le serveur Web de dévelopement local (Live Server).
- Dans un navigateur, taper l'adresse suivante : `http://localhost:5500/index.html` (Si vous utilisez Live Server, le navigateur s'ouvrira automatiquement).

![alt text](img/my-project.png)