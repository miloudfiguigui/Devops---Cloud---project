# Mise en place du déploiement continu

Un runner GitLab a été configuré pour déployer automatiquement l'application sur une machine virtuelle local lorsqu'un commit est poussé sur la branche "aventure 1".

# Tester le déploiement continu

## 1 - Créer une vm et mettre en place un runner gitlab

1. Créer la vm faire les installations nécessaires
~~~
cd vagrant
vagrant up 
~~~

2. Enregistrer le Runner dans GitLab

    Aller sur le projet GitLab → Settings → CI/CD → Runners → Set up a specific runner (bien mettre le tag tlc lors de la création du runner)

    Copier le Registration Token

    Sur la VM, lancer (ou copier coller la commande donnée à la création du runner):
~~~
gitlab-runner register  
--url https://gitlab2.istic.univ-rennes1.fr  
--token <token obtenu à la création du runner sur gitlab>
~~~
Et entrer les informations demandées

**Important : le tag associé au runner doit être le même que celui inscrit dans le .gitlab-ci.yml**

## 2 - Tester le déploiement

Pour tester le processus de déploiement continu :

1. Effectuez un push sur la branche "aventure 1" (par exemple, en apportant une modification mineure).
2. Rendez-vous sur le projet GitLab dans l'onglet "Code", puis "Commits".
3. Sélectionnez la branche "aventure 1".
4. Une pastille apparaît à droite de chaque commit, indiquant si le pipeline de déploiement a réussi ou échoué.

![Capture d'écran](screenshots/screen_aventure1.png)