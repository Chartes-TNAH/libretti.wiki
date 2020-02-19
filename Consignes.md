# Dépôt Capitains de livrets d'Opéra ou la croisière du Gitanic

## I. Qu’est-ce que CapiTainS

CapiTainS est un ensemble d’outils dont l’objectif est de faciliter la citation de textes. Il s’appuie sur des identifiants de texte (l’Eneide, la Bible, etc.) et des éléments de passages de textes (vers 1, poème 7…). Il s’appuie également sur le standard CTS. Des guidelines ont été mises en place pour que les identifiants soient encodés directement dans le fichier TEI et des métadonnées extérieures. 

L’externalisation des métadonnées permet de les modifier une seule fois sans avoir à reprendre chaque fichier. Les guidelines se divisent donc en guidelines des métadonnées et guidelines des citations TEI. 

**- Les guidelines de citations TEI**

CTS est lié aux concepts de namespace,textgroup, work : 

*Namespace* : espace de nom. 
*Textgroup* : l’auteur-e. Sans auteur-e, on peut choisir le sujet qui relie les textes entre eux. 
*Work* : œuvre conceptuelle. 

La classe doit définir sa propre norme. Les identifiants peuvent être sémantiques ou aléatoires. L’avantage des identifiants aléatoires est que quelle que soit la modification/orientation du corpus, l’identifiant n’a pas besoin de changer. 

**- Les guidelines de texte**

On peut penser à une œuvre comme à un arbre : le livre contient des poèmes qui contiennent des vers. La hiérarchie TEI doit donc être stable et contenir un système de citation déclaré à base d’xPath. 

Pour déclarer le système de citation, on ajoute une balise refsDec1 n= « CTS »incluant un cRefPatternpar niveau de citation (livre, groupe de vers, vers) dans le teiHeader. La déclaration est réalisée du niveau le plus particulier au plus général. 

A cela s’ajoutent des guidelines pour la position de l’identifiant, qui change en fonction de l’usage de TEI ou le schéma epidoc : les guidelines en ligne donnent le chemin xpath. 

**- L’écosphère CapiTainS**

A terme, on souhaite développer des logiciels pour faciliter l’utilisation de CapiTainS. Le système est pyramidal : à la base se trouve la briqueMyCapytain. Il s’agit d’une librairie composée des outils pour utiliser CapiTains. A partir de cette brique sont développés d’autres outils : Némo, Nautilus. 

L’outil Nautilus, par exemple, permet de générer une API pour partager ses documents. 
L’outil Hook applique l’intégration continue à un corpus de textes, pour tester sa compatibilité avec les guidelines. Les schémas XML ne sont pas assez puissants pour le faire à plusieurs niveaux. Le test Hook est à réaliser par la classe. T. Clérice a déjà configuré Travis : il est possible de créer une pull request pour le modifier. 

NB : n'utiliser que XPath 1 pour que les chemins soient compatibles avec tous les logiciels. 

## II. L'encodage de nos documents


**Choix de l'URN :** 
        
*urn : cts : libOp : viaf[n°] : viaf[n°]: TNAH2020-fre1 : 1.1.1*

Le premier n° viaf correspond à l'auteur, le deuxième à l'oeuvre.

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
         <div1 type="act" n="1">
            <head>Acte premier</head>
            <stage><p>Indications scéniques (Optionnel).</p></stage>
            <div2 type="scene | part | tableau" n="1">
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
            </div2>
         </div1>
      </body>
   </text>
</TEI>

```

ODD : Maxime, Agathe, Gwenaëlle, Anne Legrand.
XPath : Lucas, JD, Anne Brunet. 
