# Installation du package

Pour installer le package JDCruncheR il y a actuellement deux solutions. La première est d'utiliser le package devtools en lançant tout simplement la commande suivante : 
```r
# install.packages("devtools")
devtools::install_github("AQLT/JDCruncheR")
```
L'inconvénient de cette méthode est que l'installation peut ne pas marcher en fonction du réseau internet car pour des raisons de sécurité il peut être nécessaire de configurer le proxy. Quelques méthodes pour le configurer sont détaillées dans la page [Configuration du proxy sous RStudio](https://github.com/AQLT/JDCruncheR/wiki/Configuration-du-proxy-sous-RStudio). L'avantage de cette méthode est de s'assurer que l'on a bien installé la dernière version en ligne.

La seconde solution est d'installer le package à partir du **.zip** ou du **.tar.gz** du package qui peuvent être téléchargés à l'adresse  <https://github.com/AQLT/JDCruncheR/releases>. Cette solution ne nécessite pas de configuration de proxy mais l'on n'est pas assuré d'avoir la toute dernière version d'installée.

# Utilisation du package

Pour utiliser le package JDCruncheR il faut avoir téléchargé le cruncher de JDemetra+ (JWSACruncher). La dernière version du cruncher (2.2.0) peut être téléchargée ici <https://github.com/jdemetra/jwsacruncher/releases> (fichier **jwsacruncher-2.2.0.zip**) et les anciennes versions sont téléchargeables sous <https://github.com/jdemetra/jdemetra-core/releases>.
La version 8 de Java (ou toute version supérieure) est nécessaire pour utiliser la version 2.2.0 du cruncher. Si l'on n'a pas cette version de Java (par exemple parce que l'on n'a pas les droits administrateur pour l'installer) on peut utiliser une version portable de Java 8 : il faut alors faire une modification supplémentaire pour rendre le cruncher compatible avec cette version portable (voir partie [Installation et configuration de JDemetra et du cruncher
](https://github.com/AQLT/JDCruncheR/wiki/Installation-et-configuration-de-JDemetra--et-du-cruncher)).

Lorsque le package JDCruncheR est chargé, trois options sont initialisées : `cruncher_bin_directory`, `default_matrix_item` et `default_tsmatrix_series`. La première correspond au chemin vers le répertoire "Bin" du cruncher, la deuxième aux paramètres qui seront par défaut exportés en lançant le cruncher et la troisième les séries temporelles qui seront par défaut exportés en lançant le cruncher. Pour voir leurs valeurs il suffit d'utiliser le code suivant : 
```r
library(JDCruncheR)
getOption("cruncher_bin_directory")
getOption("default_matrix_item")
getOption("default_tsmatrix_series")
```
Pour les modifier il faut utiliser la fonction `options()` : 
```r
options(cruncher_bin_directory = "Adresse vers le dossier bin du cruncher")
```

Une fois l'option `cruncher_bin_directory` modifiée vers la bonne adresse, pour lancer rapidement le cruncher on peut utiliser la fonction `cruncher_and_param()`. Si l'on ne spécifie pas l'adresse du workspace, une fenêtre s'ouvre pour le sélectionner. On peut également spécifier à cette fonction des paramètres supplémentaires sur le format de sortie des données (voir paramètres de la fonction `create_param_file`) :
```r
library(JDCruncheR)
# Configuration du chemin vers le cruncher
options(cruncher_bin_directory = "Adresse vers le dossier bin du cruncher")
# Par exemple pour utiliser "lastoutliers" comme méthode de rafraîchissement :
cruncher_and_param(policy = "lastoutliers")
```