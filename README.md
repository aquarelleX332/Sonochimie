# Sonochimie_bulle_unique
Calcul de la production d'espèces H(•), O(•), OH(•), HOO(•), H202, dans le cas d'une bulle d'Ar en lévitation dans de l'eau dans un champ acoustique résonant (fréquence: 26.5 kHZ, P_ac: 1.22 bar). Utilisation de l'équation de Gilmore (M < 1) + Tait  + transferts de masse et de chaleur + chimie de combustion (U. Maas, J. Warnatz, Ignition Processes in Hydrogen-Oxygen Mixtures, Combust. Flame 74, 53-69, 1988.). Étude du cas III de B. D. Storey and A. J. Szeri, Water vapour, sonoluminescence and sonochemistry, Proc. of The Royal Soc. London A, 456, pp. 1685-1709, 2000.\
Travail en cours: exploration de l'espace {R_0, P_ac}. Détermination des mécanismes contribuant à l'émission sonoluminescente [SBSL (Single Bubble Sonoluminescence versus MBSL (Multibubble Sonoluminescence)].\

<hr>
**## dans le REPL Julia**
```
include("GT_CP_CH_v1.0.jl")  #chargement des fichiers\
res = run_GT(n_cyc = 2)  #exécution
```

<hr>
**## création des figures**
```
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
**## pour obtenir la contribution de toutes les espèces**
```
 pgf_especes_collapse(res, especes = [1,2,4,3,5,6,7,8])

 « Think Julia -- Comment penser comme un informaticien » est la traduction française du livre "[ThinkJulia -- How to Think Like a Computer scientist](https://benlauwens.github.io/ThinkJulia.jl/latest/book.html)" de Ben Lauwens et Allen B. Downey (publié en 2018). Il s'agit d'un livre d'introduction au langage Julia.  
La version PDF (format B5, recto-verso) peut être téléchargée en cliquant sur ce [lien](https://github.com/aquarelleX332/ThinkJuliaFR.jl/blob/master/book/Think_Julia_FR.pdf).  
Le code source LYX peut être téléchargé en cliquant sur le bouton *download* de ce [lien](https://github.com/aquarelleX332/ThinkJuliaFR.jl/blob/master/src/Think_Julia_FR.lyx).

“Think Julia – Comment penser comme un informaticien” is a French translation of the book “ThinkJulia – How to Think Like a Computer scientist” by Ben Lauwens and Allen B. Downey (published in 2018). It is an introductory book to the Julia language.  
The PDF version (B5 format, double-sided) can be downloaded by clicking on this [link](https://github.com/aquarelleX332/ThinkJuliaFR.jl/blob/master/book/Think_Julia_FR.pdf).  
The LYX source code can be downloaded by clicking on the download button of this [link](https://github.com/aquarelleX332/ThinkJuliaFR.jl/blob/master/src/Think_Julia_FR.lyx).

<hr>

**Installation / Install:**  
Dans le REPL:  
`]`  
`add https://github.com/aquarelleX332/ThinkJuliaFR.jl`  
`using ThinkJuliaFR`  

ou  

`using Pkg`  
`Pkg.add(url="https://github.com/aquarelleX332/ThinkJuliaFR.jl")`

<hr>

**Usages:**  
Cette version permet d'utiliser les paquets Turtle (Chapitre 4), Plots (chapitres 13 et 19), DBM (chapitres 14 et 19) et Printf (chapitres 16 et 17).  

This version allows you to use Turtle, Plots, DBM functions and the "@printf" macro to solve exercises and use the examples from the book.

<hr>

**Exemple:**
```julia
# exercice 4.12.5 (page 51)

using ThinkJuliaFR
🐢 = Turtle()

function spiralearchimede(t)
    θ = 0.0                     # angle initial
    n = 2500                    # nombre de segments
    len = 2                     # longueur d'un segment
    for i in 1:n
        forward(t,len)
        Δ = 1/(0.002 + 0.001*θ) # incrément d'angle
        turn(t,-Δ)
        θ = θ + Δ
    end
end

@svg begin
    spiralearchimede(🐢)
end

```

<hr>


**Autres traductions / other translations:**  
[Version espagnole](https://introajulia.org) par Pamela Alejandra Bustamante Faúndez.  
[Version portugaise](https://juliaintro.github.io/JuliaIntroBR.jl/index.html) par Abel Soares Siqueira, Gustavo Sarturi, João Okimoto et Kally Chung.  
Coordination des traductions: [Christian Peel](https://github.com/christianpeel?tab=repositories).

```
