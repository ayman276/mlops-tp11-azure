# Bilan du TP11 : MLOps dans le cloud Azure

## Parcours suivi
- Parcours : A puis B (bascule)
- Region utilisee (A) : switzerlandnorth (imposee par la strategie "Allowed resource deployment regions" :
  denmarkeast, switzerlandnorth, italynorth, austriaeast, polandcentral ; francecentral et westeurope non autorisees)
- Quota DSv2 dans la region : 4 vCPU (Total Regional : 6) -> deploiements prevus en Standard_DS2_v2
- Etapes faites dans Azure : A1 a A4 (workspace mlw-tp, cluster-cpu, donnees transactions:1, environnement sklearn-tp:1,
  image construite avec succes)
- Etape basculee en parcours B : A5 (job d'entrainement), erreur ContainerRegistryNotAvailable (HTTP 503)
  "Service unavailable while trying to connect to the container registry", deux essais (16:26 et 17:11)

## Partie commune
| Mesure                         | Valeur |
|--------------------------------|--------|
| F1 en local (modele v1)        | 0.8636 |
| Mme Benali en local (v1)       | 0.8899 |
| verifier_yaml.py : fichiers OK | 8 / 8  |

## Deploiement
| Mesure                                  | Valeur   |
|-----------------------------------------|----------|
| Mme Benali via le point de terminaison  | 0.8899   |
| Mme Benali via le deploiement vert (v2) | 0.8917   |
| 200 appels a 90 / 10 : bleu / vert      | 177 / 23 |
| Latence mediane vue du client           | 45 ms    |

## Couts (parcours A) ou equivalent (parcours B)
- Estimation couts.py pour la seance : 1.36 USD (prix westeurope ; region reelle switzerlandnorth)
- Cout releve dans Cost Management (A, quand il apparait) : ... USD
- Ressources supprimees (A) : az group list ne montre plus rg-tp-mlops : oui
- Services arretes (B) : MLflow, bleu, vert, routeur : oui

## Difficultes rencontrees et solutions
- Commandes lancees dans cmd.exe au lieu de PowerShell : Activate.ps1 sans effet -> passage a PowerShell.
- Dossier mlops-workspace sur le Bureau (et non Documents) : chemin entre guillemets doubles
  (espaces et apostrophe typographique).
- Dossier du TP02 nomme TP2 et hors de mlops-workspace : donnees.py copie dans tp2-mlflow.
- Region imposee par une strategie Azure : switzerlandnorth.
- Quota DSv2 limite a 4 vCPU : deploiements passes en Standard_DS2_v2 (bleu seul possible, pas bleu + vert).
- Job Azure en echec (503 ContainerRegistryNotAvailable) a deux reprises : groupe de ressources supprime,
  suite du TP au parcours B.
- Indentation YAML perdue au copier-coller depuis le PDF : fichiers recrees dans VS Code, verifies par verifier_yaml.py.