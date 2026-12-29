# Dépannage

Ces fiches sont à utiliser uniquement si INDIM@J ne fonctionne pas correctement après l'installation, ou si une erreur apparaît à l'import du certificat.

!!! tip "Certificat expiré ?"
    Si Firefox affiche le code `SSL_ERROR_EXPIRED_CERT_ALERT`, suivez plutôt le guide [Renouvellement du certificat](../renouvellement/index.md).

## A — Vider les fichiers temporaires de Java { #dep-a }

<figure markdown="span">
  ![Paramètres des fichiers temporaires](cache-java-parametres.png){ width="760" }
  <figcaption>Java › Général › Paramètres des fichiers temporaires (sous-étapes 1 à 3)</figcaption>
</figure>

1. Dans le panneau Java, onglet **Général**, cliquez sur **Paramètres…** (Fichiers Internet temporaires).
2. Cliquez sur **Supprimer les fichiers…** et confirmez.
3. Placez le curseur d'espace disque sur **0**, puis cliquez sur **OK**.
4. Cliquez sur **Appliquer**.
5. Rouvrez **Paramètres…** et remettez la taille de stockage à sa valeur précédente, puis cliquez sur **OK**.
6. Cliquez à nouveau sur **Appliquer**.

<figure markdown="span">
  ![Appliquer la modification](cache-java-appliquer.png){ width="560" }
  <figcaption>Appliquer la modification (sous-étape 4)</figcaption>
</figure>

<figure markdown="span">
  ![Rétablir la taille de stockage](cache-java-retablir.png){ width="560" }
  <figcaption>Rétablir la taille de stockage (sous-étapes 5 et 6)</figcaption>
</figure>

## B — Vérifier qu'une seule version de Java est installée { #dep-b }

<figure markdown="span">
  ![Versions de Java installées](versions-java.png){ width="760" }
  <figcaption>Java › onglet Java › Visualiser</figcaption>
</figure>

1. Dans le panneau Java, cliquez sur l'onglet **Java** puis sur **Visualiser…**
2. Vérifiez qu'**une seule ligne** apparaît dans la liste.
3. Si plusieurs versions apparaissent, désinstallez les autres via **Panneau de configuration** › **Programmes et fonctionnalités**.

## C — Erreur « Keystore was tampered with » à l'import du certificat { #dep-c }

Lors de l'importation du certificat dans Java ([étape 12](../installation/java/index.md#etape-12)), la fenêtre **Erreur d'application — Exception générale** peut afficher le message suivant :

`IOException: Keystore was tampered with, or password was incorrect`

<figure markdown="span">
  ![Erreur d'application Java : Keystore was tampered with, or password was incorrect](erreur-keystore.png){ width="480" }
  <figcaption>Java › Sécurité › Gérer les certificats : message d'erreur à l'importation</figcaption>
</figure>

Cette erreur signifie que Java ne parvient pas à lire son fichier de certificats : il est probablement endommagé, ou protégé par un autre mot de passe. Pour corriger le problème, supprimez les fichiers **trusted.certs** et **trusted.clientcerts**, puis refaites l'import.

1. Dans le message d'erreur, cliquez sur **OK**, puis sur **Fermer**.
2. Fermez le panneau de configuration Java, ainsi qu'INDIM@J et votre navigateur s'ils sont ouverts.
3. Ouvrez l'**Explorateur de fichiers** de Windows.
4. Dans la barre d'adresse, collez le chemin suivant, puis appuyez sur **Entrée** :

    ```text
    %USERPROFILE%\AppData\LocalLow\Sun\Java\Deployment\security
    ```

    Ce chemin correspond à `C:\Users\<votre_nom>\AppData\LocalLow\Sun\Java\Deployment\security`.

    !!! info "À savoir"
        Le dossier **AppData** est masqué par défaut dans Windows. Coller le chemin dans la barre d'adresse permet d'y accéder sans afficher les éléments masqués.

5. Repérez les fichiers **trusted.certs** et **trusted.clientcerts**, comme sur la capture.

    <figure markdown="span">
      ![Dossier security de Java avec les fichiers trusted.certs et trusted.clientcerts entourés](fichiers-trusted.png){ width="630" }
      <figcaption>Dossier security : fichiers à supprimer, trusted.certs et trusted.clientcerts</figcaption>
    </figure>

6. Sélectionnez les deux fichiers **trusted.certs** et **trusted.clientcerts** (maintenez la touche **Ctrl** enfoncée pour les sélectionner ensemble).
7. Supprimez-les : appuyez sur la touche **Suppr** ou faites un clic droit, puis **Supprimer**.

    !!! warning "Important"
        Ne supprimez **pas** le fichier **exception.sites** : il contient la liste des sites autorisés par Java ([étape 11](../installation/java/index.md#etape-11)).

8. Rouvrez le panneau de configuration Java (voir l'[étape 10](../installation/java/index.md#etape-10)).
9. Recommencez l'importation du certificat (voir l'[étape 12](../installation/java/index.md#etape-12)) : **Sécurité** › **Gérer les certificats**.

!!! info "À savoir"
    Les certificats déjà importés dans Java sont supprimés avec ces fichiers : il faut donc réimporter le certificat. Java recrée automatiquement les fichiers lors du nouvel import.

!!! info "Le problème persiste ?"
    Contactez l'équipe INDIM@J : [equipe_indimaj@tgr.gov.ma](mailto:equipe_indimaj@tgr.gov.ma)
