**Architecture:**
- **app** : répertoire contenant les fichiers de configuration du projet, les layouts de vue et extension de twig
    - **Config** : répertoire contenant les fichiers de configuration
    - **Ressources**
        - **Views** : répertoire contenant les layouts de différentes vues
    - **Twig** : répertoire contenant les fichiers d'extension de twig
    - **appKernel.php** : fichier enregistrant les différents bundle du projet

- **src** : répertoire contenant les différents bundle du projet, exemple d'un bundle 
    - **UserBundle**
        - **Controller** : Contient les différents contrôleur lié au bundle
        - **Entity** : Contient les entités correspondant au bundle
        - **Form**
            - **Type** : Contient les différents modèles de formulaire du bundle
        - **Ressources**
            - **Config** : Contient le fichier de route du bundle
            - **Views** : Contient les vues concernant le bundle
        - **UserBundle.php** : class déclarant le répertoire comme un bundle

- **web** : répertoire contenant les fichiers accessible publiquement du projet
    - **index.php**