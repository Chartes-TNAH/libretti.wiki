# Dépôt Capitains de livrets d'Opéra ou la croisière du Gitanic

## I. Qu’est-ce que CapiTainS

CapiTainS est un ensemble d’outils dont l’objectif est de faciliter la citation de textes. Il s’appuie sur des identifiants de texte (l’Eneide, la Bible, etc.) et des éléments de passages de textes (vers 1, poème 7…). Il s’appuie également sur le standard CTS.

La norme CapiTainS sépare les métadonnées des textes  à proprement parler : les métadonnées sont contenues dans des fichiers __cts__.xml, tandis que les textes encodés se trouvent dans des fichiers .xml dont le nommage est à définir. 
Le principe de CTS reposant sur les concepts de textgroup (auteur) et de work (oeuvre, ici texte encodé), il faut un fichier __cts__.xml pour chaque textgroup (Offenbach, Gounod, Saint-Saëns, Wagner.....) et un fichier __cts__.xml par texte encodé. 

**L’écosphère CapiTainS**

A terme, CapiTainS souhaite développer des logiciels pour faciliter son utilisation. Le système est pyramidal : à la base se trouve la briqueMyCapytain. Il s’agit d’une librairie composée des outils pour utiliser CapiTainS. A partir de cette brique sont développés d’autres outils : Némo, Nautilus. 

L’outil Nautilus, par exemple, permet de générer une API pour partager ses documents. 
L’outil Hook applique l’intégration continue à un corpus de textes, pour tester sa compatibilité avec les guidelines. Les schémas XML ne sont pas assez puissants pour le faire à plusieurs niveaux. Le test Hook est à réaliser par la classe. T. Clérice a déjà configuré Travis : il est possible de créer une pull request pour le modifier. 

NB : n'utiliser que XPath 1 pour que les chemins soient compatibles avec tous les logiciels. 

## II. Encoder le document TEI

La classe a choisi trois niveaux de citation : <div1>, <div2>, <sp>.

```xml

<TEI xmlns="http://www.tei-c.org/ns/1.0">
   <teiHeader>
      <fileDesc>
         <titleStmt>
            <title>Titre du livret d'opéra</title>
            <author> Nom du compositeur </author>
         </titleStmt>
         <publicationStmt>
            <p>Ecole nationale des chartes, projet libretti TNAH, promotion 2019-2020</p>
         </publicationStmt>
         <sourceDesc>
            <p>Lien HTTP vers la ressource</p>
         </sourceDesc>
      </fileDesc>
   </teiHeader>
   <text>
      <front>
         <p>Pour une éventuelle préface, dédicace, etc.</p>
         <set>
            <p>Didascalie générale pour toute la pièce (Optionnel).</p>
         </set>
      </front>
      <body>
         <castList>
            <castItem/>
         </castList>
         <div type="act" n="1">
            <head>Acte premier</head>
            <stage><p>Indications scéniques (Optionnel).</p></stage>
            <div type="scene | part | tableau" n="1">
               <head>Scene première</head>
               <stage>Indications scéniques (Optionnel).</stage> 
               <sp n="1">
                  <speaker/>
                  <stage>Indications scéniques (Optionnel). 
                     <!-- La balise "stage" ne se trouve jamais dans une balise "l" mais entre deux balises "l".-->
                     <!-- Balises "p" optionnelles.-->
                  </stage>
                  <l>Réplique.</l>
               </sp>
            </div>
         </div>
      </body>
   </text>
</TEI>

```

## III. Rendre l'encodage compatible avec la norme CapiTainS

### Le fichier TEI

Pour qu'un fichier TEI soit compatible avec la norme CapiTainS, il doit contenir trois éléments : 
1. Un **identifiant** : il s'agit de l'urn, qu'on place sur la balise <body/> du document

    ```xml

    <body n="urn:cts:libOp:viaf[n°compositeur].viaf[n°oeuvre].TNAH2020-fre1">

    ```


C'est à la classe de définir sa propre norme. Les identifiants peuvent être sémantiques ou aléatoires. L’avantage des identifiants aléatoires est que quelle que soit la modification/orientation du corpus, l’identifiant n’a pas besoin de changer.


2. Un **attribut @lang** qu'on place aussi dans la balise <body/> : 

    ```xml

    <body n="urn:cts:libOp:viaf[n°compositeur].viaf[n°oeuvre].TNAH2020-fre1" xml:lang="fre">

    ```

3. Un **modèle de citation**, encapsulé dans la balise <encodingDesc/> :
    
    On peut penser à une œuvre comme à un arbre : le livre contient des poèmes qui contiennent des vers. La hiérarchie TEI doit donc être stable et contenir un système de citation déclaré à base d’Xpath. 
    

    Puisque nous avons choisit le même encodage, cette partie est la même pour tous :

     

    ```xml
`<encodingDesc> `
         `<refsDecl n="CTS">`
         `<cRefPattern `
            `n="speech"`
            `matchPattern="(\w+).(\w+).(\w+)"  `
            `replacementPattern="#xpath(/tei:TEI/tei:text/tei:body/tei:div[@type='act'][@n='']/tei:div[@type='scene'][@n='']/tei:sp[@n=''])"> `
            `<p>Ce pointeur extrait les niveaux de citation 1, 2 et 3, soit acte, scène et tour de parole.</p>      `
         `</cRefPattern>   `
         `<cRefPattern `
            `n="scene"     `
            `matchPattern="(\w+).(\w+)"     `
            `replacementPattern="#xpath(/tei:TEI/tei:text/tei:body/tei:div[@type='act'][@n='']/tei:div[@type='scene'][@n=''])">      `
            `<p>Ce poiteur extrait les niveaux de citation 1 et 2, soit les actes et scènes.</p>          `
         `</cRefPattern>    `
         `<cRefPattern         `
            `n="act"         `
            `matchPattern="(\w+)"    `
            `replacementPattern="#xpath(/tei:TEI/tei:text/tei:body/tei:div[@type='act'][@n=''])">        `
            `<p>Ce pointeur extrait le premier niveau de citation du texte, soit les actes.</p>         `
         `</cRefPattern>`
      `</refsDecl>`
      `</encodingDesc>`

    ```


### Les métadonnées

**Les métadonnées liées à l'auteur**
Le fichier __cts__.xml lié à l'auteur contient l'encodage suivant : 
```xml
<ti:textgroup xmlns:ti="http://chs.harvard.edu/xmlns/cts" urn="urn:cts:libOp:viaf[n°auteur]">
    <ti:groupname xml:lang="fre">Prénom Nom</ti:groupname>
</ti:textgroup>
```
où ti: est le nom de domaine défini par la norme CapiTainS pour les fichiers de métadonnées.

**Les métadonnées liées au texte encodé**
Le fichier __cts__.xml lié à une oeuvre contient l'encodage suivant : 
```xml
<ti:work xmlns:ti="http://chs.harvard.edu/xmlns/cts"
    groupUrn="urn:cts:libOp:viaf[n°auteur]"
    urn="urn:cts:libOp:viaf[n°auteur].viaf[n°oeuvre]"
    xml:lang="fre"
    >
    <ti:title xml:lang="fre">titre de l'opéra</ti:title>
    <ti:edition 
        workUrn="urn:cts:libOp:viaf[n°auteur].viaf[n°oeuvre]" 
        urn="urn:cts:libOp:viaf[n°auteur].viaf[n°oeuvre].TNAH2020-fre1"
        >
        <ti:label xml:lang="fre">Titre de l'édition</ti:label>
        <ti:description xml:lang="fre">
            description du fichier
        </ti:description>
    </ti:edition>
</ti:work>
```
où la balise label pourrait contenir par exemple : Nom_opéra, Auteur (TNAH2020)
et la balise description : Balisage sémantique de Nom_opéra  par la promo TNAH 2020.


**NB** : pour vérifier la compatibilité des fichiers avec la norme, le site CapiTainS.org propose une interface de test à l'adresse suivante : https://capitains-validator.herokuapp.com/analysis

**L'organisation et le nommage des fichiers**


Les dossiers doivent être nommés selon le bout d'URN correspondant: ainsi le dossier d'auteur prendra comme nom viaf[n°auteur], même principe pour le work et le nommage du fichier final: voir la doc Capitains sur la structure des dossiers :http://capitains.org/pages/guidelines#directory-structure 
Exemple sur offenbach pour la belle hélène, depuis la racine du dépôt Git:
 
 data                                                                                                           Niveau du namespace
    viaf10034167                                                                                         Niveau du textgroup (auteurs)

    __cts__.xml                                                                                          cts avec le ti:textgroup

    viaf175375341                                                                                      Niveau du work(idée d'oeuvre, un libretto)

    __cts__.xml                                                                                      cts avec le ti:work

    viaf10034167.viaf175375341.TNAH2020-fre1.xml                        Niveau de la version(notre encodage)

README.md
odd

    out

    odd.rng

    odd.xml

    odd.html

xsl

    xsl.xsl


Pour un autre exemple d'une autre promo (sur un seul auteur par contre), voir https://github.com/Chartes-TNAH/dect ou https://github.com/Chartes-TNAH/geste.

L'organisation des fichiers dans les guidelines CapiTainS est la suivante : 
Si on prend l'exemple d'Offenbach : 
dossier_offenbach/ (un dossier pour l'auteur)

    |__cts__.xml (fichier des métadonnées concernant Offenbach)

    |data/ (un sous-dossier contenant tous les textes encodés d'Offenbach)

    |sous_dossier_1/ (un sous-dossier par texte encodé)

    |texte_encodé.xml (fichier xml contenant le livret encodé)

    |__cts__.xml (fichier des métadonnées concernant le livret encodé)

    |sous_dossier_2/

    ......


Quant au nommage des fichiers, on pourrait essayer la norme suivante : 
    NOM_AUTEUR/   --> OFFENBACH

    |__cts__.xml 

    |data/

    |NOM_AUTEUR-NOM_OPERA/   -->OFFENBACH-LA_BELLE_HELENE

    |nom_auteur-nom-opera.xml   -->offenbach-la_belle_helene.xml

    |-__cts__.xml

    |NOM_AUTEUR-NOM_OPERA/

    .....



