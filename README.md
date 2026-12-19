# Sonochimie de bulle unique
Calcul de la production d'espèces H(•), O(•), OH(•), HOO(•), H202, dans le cas d'une bulle d'Ar en lévitation dans de l'eau dans un champ acoustique résonant (fréquence: 26.5 kHZ, P_ac: 1.22 bar). Utilisation de l'équation de Gilmore (M < 1) + Tait  + transferts de masse et de chaleur + chimie de combustion (U. Maas, J. Warnatz, Ignition Processes in Hydrogen-Oxygen Mixtures, Combust. Flame 74, 53-69, 1988.). Étude du cas III de B. D. Storey and A. J. Szeri, Water vapour, sonoluminescence and sonochemistry, Proc. of The Royal Soc. London A, 456, pp. 1685-1709, 2000.\
Travail en cours: exploration de l'espace {R_0, P_ac}. Détermination des mécanismes contribuant à l'émission sonoluminescente [SBSL (Single Bubble Sonoluminescence versus MBSL (Multibubble Sonoluminescence)].

**Exécution:** 
```
include("GT_CP_CH_v1.0.jl")  #chargement des fichiers
res = run_GT(n_cyc = 2)  #exécution
```

<hr>
**Obtention de la contribution de toutes les espèces**
```
 pgf_especes_collapse(res, especes = [1,2,4,3,5,6,7,8])

<hr>

 
Dans le REPL:  
`]`  
`add https://github.com/aquarelleX332/ThinkJuliaFR.jl`  
`using ThinkJuliaFR`
dans le REPL Julia

<hr>

**Usages:**  
Cette version permet d'utiliser les paquets Turtle (Chapitre 4), Plots (chapitres 13 et 19), DBM (chapitres 14 et 19) et Printf (chapitres 16 et 17).  

This version allows you to use Turtle, Plots, DBM functions and the "@printf" macro to solve exercises and use the examples from the book.

<hr>

**Création des figures:**
```julia
pgf_R_cycle(res); pgf_R_collapse(res)\
pgf_T_cycle(res); pgf_T_collapse(res)\
pgf_P_cycle(res); pgf_P_collapse(res)\
pgf_N_cycle(res) # N(H2O-t) sur 1 cycle\
pgf_especes_collapse(res) # H, O, OH, etc\
pgf_T_profils_3D(res) # profil spatial de T\
pgf_esp_profils(res, espece = :H2O)\
pgf_esp_profils_3D(res, espece = :H2O)\
pgf_esp_profils(res, espece = :OH)\
pgf_esp_profils_3D(res, espece = :OH)\

```

<hr>


```
