# <a name='task'></a>Traitement des opérations de synchronisation
## Principe :
Une fois les données de la solution dézippés, l'état de l'API verrouillée et le message mis en queue, le traitement d'une tâche de synchro peut être fait. Ce traitement est fait par un [Worker](worker) qui écoute les messages sur la queue spécifique à cette synchro. Lorqu'un Worker de synchro recoit un message, il le délègue à un [Processor](#processor).

## <a name='processor'></a> Processor
Les [étapes](#etapes) de traitement d'une synchronisation sont communes à tous les types de synchro. Ce traitement est donc défini dans la classe [CommunicationProtocolProcessor](/../blob/master/app/plugins/Processors/CommunicationProtocolProcessor.php), et des classes de Processors spécifiques à chaque type de synchro viennent hériter de cette classe, et implémentent uniquement leurs différences et leurs spécificités.

![Workflow_SyncProcessor](https://github.com/user-attachments/assets/02b3de4b-b505-431c-9381-b26fea3c436a)


## <a name='etapes'></a> Etapes
Le traitement d'une synchronisation standard se divise en 3 étapes :
- Traitement des données envoyées par la solution
- Traduction des instructions de la file d'attente en fichiers d'instructions
- Préparation du package contenant les fichiers d'instructions 

A cela viennent éventuellement s'ajouter les étapes spécifiques au traitement des synchro "spéciales" :
- Tout remplacer depuis le manager
- Tout remplacer depuis la solution

### Traitement des données de la solution
![SyncProcessor___Etape_1](https://github.com/user-attachments/assets/a480d62d-e5fe-4bce-a9eb-ab6acf614f0c)
![SyncProcessor___Etape_1_logs](https://github.com/user-attachments/assets/0f8d7c39-1dbe-49e1-ab52-360690130320)

### Traitement des instructions en file d'attente
![Copy_of_SyncProcessor___Etape_2](https://github.com/user-attachments/assets/da4c202b-81e7-4423-b264-0860db5a712a)

## Fichiers d'instructions
La redescente de données vers la solution se fait par le biais de fichiers d'instructions, contenus dans l'archive téléchargée par la solution en fin de cycle de synchronisation. Ces fichiers contiennent des entités serialisées en CSV ou XML pour les logs et params respectivement.
Le type d'opération à effectuer pour les entités contenues dans un fichier est determiné par le nom du fichier :
- Pour les params : nom_du_xml __-code_operation__.xml. Exemple : Cleanings-i.xml
- Pour les logs : nom_de_la_table __-code_operation__.csv. Exemple : tbCleaning-i.csv
Il y maintenant 4 type d'opérations :
*      -i => Insertion
       -u => Mise à jour
       -d => Suppression
       -r => Remplacement
L'opération de remplacement se déclenche lors d'une demande de reset manager, qui met toutes les entités de la solution en file d'attente avec l'opération -r. Une solution recevant des instruction de remplacement doit remplacer l'ensemble de son fichier XML / table de log par le contenu du fichier d'instruction.  
