

##  Observations sur la soudure et processus suivi

###  Préparation

* Vérification du **BOM** et disposition de chaque composant sur le plan de travail.
* Nettoyage de la zone de soudure et choix du matériel : fer réglé entre **320–350 °C** 

et penser regulierement a nettoyer le fer !! pour enlever l'oxydation!

### 1.Soudure THT (Through-Hole Technology)

Realisation des soudures avec un fer a souder avec une temperature pour souder autour de 320 °C,  dans les faits 1 des fers que j'ai teste avait besoin d'etre plus haut.
Avec un fil d'etain d'un 1mm.

=> Fixation de la board a un support puis
* Début par les composants **les plus bas** (résistances, diodes) pour stabiliser la carte et ne as aoir de problemes par la suite avec un composant plus haut qu generait la soudure du pus bas. 
* Insertion des composants, pliage léger des pattes pour maintenir leur position.
* Chauffe du pad + patte simultanément, puis ajout de l'étain.
* Contrôle visuel systématique après chaque série de composants.

### 2. Soudure SMD (Surface-Mount Device)

Avec un fil d'etain plus petit d'un 0.5mm

Dans ce cas la tout se passe du meme cote, pas de soudure traversante. Tout est plus petit! Travailler avec une loupe est pratique.

* Fixation du composant soit au **fer + flux**, soit avec un **point d’étain** (méthode tack & drag). Mais j'ai prefere la premiere methode, en mettant dabord un peu d'etain sur le fer. J'avais du mal a bien place mon composant avec la 2 eme methode.
=> surtout bien maintenir le composant tant qu'un premier pin n'est pas fixe! Pour eviter la chasse a la led !!

* Application de **flux** pour faciliter l'accroche de l’étain.
* Vérification des ponts éventuels entre pins et retouche à la tresse à dessouder si nécessaire.

### 🔍 4. Vérification générale

* Inspection visuelle sous loupe.
* Recherche de  **ponts**, **pads mal mouillés**.
* Nettoyage final au **dégraissant/isopropanol** pour retirer le flux.

---

##  Difficultés rencontrées & solutions

###  1. SMD 

J'ai globalement eu du mal a avoir de belles soudures

**Problème :** pad, etain difficile a chauffer
**Solution :** au debut je ne restais pas assez lontgtemps=> laisser le fer en place plus longtemps avant de souder

**Problème :** des ponts apparaissaient lors de la soudure de l' ATmega!
**Solution :** ajout généreux de flux + tresse à dessouder → les pins se sont finalement dégagées 

**Problème :** sur les pins de mon ATmega j'avais mis l'etain assez haut mais l'etain etait surle pin mais pas vraiment sur le pad. 
**Solution :** ajout généreux de flux + un mouvement de haut en basavec mon fer pour corriger les soudures

**Problème :** sur une led, la led m'a echappee et les soudures ont pris "a vide". J'avais du mal a chauffer et a bien remettrele composant. Finalement j'ai decide de tout enlever et de recommencer de zero la fixation de cette led.
**Solution :** ajout généreux de flux + tresse à dessouder +station soudage a air chaud → j'ai pu enlever mon etain sur les pads 



