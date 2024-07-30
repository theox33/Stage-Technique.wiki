### [🔙 retour vers la Roadmap](https://github.com/users/theox33/projects/1)
# Bienvenue sur le Wiki !
## Présentation
Pour ce premier ticket, il m'a fallu comprendre pas mal de choses sur l'entreprise et notamment comment communiquent les différentes apps disponibles sur leur GitLab.

Il n'est pas question ici d'exposer l'architecture complète du logiciel et de ses services. J'en ferai une synthèse dans un répertoire plus spécifique.

Néanmoins, même sans avoir pris connaissance de tous les répertoires gravitant autour du logiciel ePack HYGIENE, il m'a été possible d'effectuer le travail demandé en me focalisant uniquement sur **2 répertoires** d'intérêt : 

* `back-office-manager-v4`
* `ePack-API`

***
Dans de grandes lignes, le `back office manager` est une interface graphique web côté client permettant une consultation et personnalisation avancée à distance de la solution (gestion de paramètres, graphiques de suivi, édition des modules...). Cela accorde au client la possibilité de contrôler sa solution depuis n'importe où et de gagner en sécurité. Il n'est pas nécessaire que les employés ayant accès à la solution physique en cuisine aient accès à tous les droits.

L'`ePack-API` quant à elle, est une interface jouant le rôle "d'intermédiaire" entre la solution et le serveur + bases de données. C'est avec elle que les différentes parties échangent et communiquent des instructions, données...

***
Pour des explications techniques et plus approfondies, veuillez vous référer à leurs Wiki respectifs : 

