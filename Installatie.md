## Framework Gatsby
Bij het installeren van Gatsby ging het erg snel. Ik heb via de [site](https://www.gatsbyjs.com/docs/quick-start/) van Gatsby alle stappen gevolgd. Vervolgens heb ik in de terminal de gegeven stappen gedaan. Zo zag dat er uit:

```
PS C:\Users\31639\Documents\GitHub\choices-choices-the-tech-stack> npm init gatsby
Need to install the following packages:
  create-gatsby@3.12.3
Ok to proceed? (y) y
create-gatsby version 3.12.3
                                                                                Welcome to Gatsby!

This command will generate a new Gatsby site for you in C:\Users\31639\Documents\GitHub\choices-choices-the-tech-stack with the setup you select. Let's answer some questions:

What would you like to call your site?
√ · Visual thinking
What would you like to name the folder where your site will be created?
√ choices-choices-the-tech-stack/ visual-thinking
√ Will you be using JavaScript or TypeScript?
· JavaScript
√ Will you be using a CMS?
· Contentful
√ Would you like to install a styling system?
· No (or I'll add it later)
√ Would you like to install additional features with other plugins?No items were selected

Great! A few of the selections you made need to be configured. Please fill in the options for each plugin now:

√ Configure the Contentful plugin.
See https://www.gatsbyjs.com/plugins/gatsby-source-contentful/ for help.
Use arrow keys to move between fields, and enter to finish

Thanks! Here's what we'll now do:

    Create a new Gatsby site in the folder visual-thinking
    Install and configure the plugin for Contentful

√ Shall we do this? (Y/n) · Yes
√ Created site from template
√ Installed Gatsby
√ Installed plugins
√ Created site in visual-thinking
Setting-up plugins...
info Adding gatsby-source-contentful                                                                                                                                             
info Adding gatsby-plugin-image                                                                                                                                                  
info Adding gatsby-plugin-sharp
info Adding gatsby-transformer-sharp
info Installed gatsby-source-contentful in gatsby-config
success Adding gatsby-source-contentful to gatsby-config - 0.392s
info Installed gatsby-plugin-image in gatsby-config
success Adding gatsby-plugin-image to gatsby-config - 0.374s                                                                                                                     
info Installed gatsby-plugin-sharp in gatsby-config
success Adding gatsby-plugin-sharp to gatsby-config - 0.384s                                                                                                                     
info Installed gatsby-transformer-sharp in gatsby-config
success Adding gatsby-transformer-sharp to gatsby-config - 0.388s                                                                                                                
Your new Gatsby site Visual thinking has been successfully created
at C:\Users\31639\Documents\GitHub\choices-choices-the-tech-stack\visual-thinking.
Start by going to the directory with                                                                                                                                             

  cd visual-thinking

Start the local development server with                                                                                                                                          

  npm run develop

See all commands at                                                                                                                                                              

  https://www.gatsbyjs.com/docs/reference/gatsby-cli/
```

## Contentful headless cms
In de bovenstaande code zie je hem al voorbij komen. Ik heb contentful als cms gebruikt. Dit was eenvoudig te installeren via gatsby.


## User eXperience
User experience draait om het creëren van producten en diensten die niet alleen functioneel zijn, maar ook plezierig en zinvol voor gebruikers. Het doel is om te voldoen aan de behoeften en verwachtingen van gebruikers, waardoor ze gemotiveerd worden om het product te blijven gebruiken.

### Wie gebruikt het en wat zijn de randvoorwaarden?
De gebruikers van de website van Visual thinking zijn studenten, docenten en mensen die zich willen verdiepen in het vak visueel denken. De randvoorwaarden zullen zijn dat de website toegankelijk moet zijn, omdat visueel denken misschien ook wordt gebruikt door mensen met bijvoorbeeld een auditieve beperking. 

### Toegankelijkheid 
Visual thinking heeft veel images en video's op de website om mensen wat te leren. Daarom moet er dus goed gekeken worden naar hoe deze data wordt ingeladen en dat het vlot kan gaan.

Gatsby heeft een plugin image. Dit doet drie dingen om images optimale loading performance te geven;

1. Het vertraagt niet-essentieel werk voor afbeeldingen die niet boven de vouw staan om resourcecongestie te vermijden.
2. Het biedt een tijdelijke aanduiding tijdens het ophalen van de afbeelding.
3. Het minimaliseert de bestandsgrootte van de afbeelding om de verzoeksreactietijd te verminderen.


## Developer eXperience
Door een goede developers ervaring werken developers efficiënter en zorgt dit voor tevredenheid. Dit kan leiden tot het sneller en beter bouwen van software. Voor bedrijven die softwareontwikkeling gebruiken om hun producten en diensten te verbeteren en concurrerend te blijven, is dit een belangrijk aandachtspunt.

### Test tech-stack
Ik heb een snelle test gedaan om iets met gatsby te stylen. Hier zie je dat de html en css er anders uit ziet dan wat ik gewend was.

```
import React from "react";

const HelloWorld = () => {
  const pinkText = {
    color: "pink"
  };

  return <p style={pinkText}>Hallo</p>;
};

export default HelloWorld;
```

### Bevindingen
Tijdens het oefenen ben ik erachter gekomen dat er een aantal dingen anders gaan via Gatsby. Het zijn kleine dingetjes die anders gaan, zoals:

* Om een element te stylen kan je geen classes gebruiken, maar schrijf je in de css 'const ...' op. 
* Je kan geen streepje gebruiken, zoals test-test, je gebruikt camelcasing.
* Er moet een komma na elke zin, in plaats van dubbele punt.
* Na het sluitingshaakje moet een dubbele punt.

**Gemak**
Het is even wennen om hier mee om te gaan, maar er is veel informatie online om hierover te leren. 

**Functies**
- Gatsby is bekend om zijn snelle laadtijden, door automatische beeldcompressie, code splitting en het genereren van statische bestanden.
- Hot reloading. Tijdens het werken aan je gatsby website zie je je wijzigingen direct, zonder de pagina opnieuw te moeten laden. Dit werkt erg efficient. 
- Gatsby is gebaseerd op React, wat betekent dat je gebruik kan maken van react-componenten. 
- Gatsby heeft veel plug-ins beschikbaar om zo functionaliteit toe te voegen aan je website. 
- Data sourcing flexibiliteit. Je kan op verschillende manieren data ophalen, waaronder een cms-integratie. Op deze manier werk ik nu dus met contentful.
- Nog veel meer.

## Content Management eXperience
CMX is vooral belangrijk voor bedrijven en organisaties die willen dat hun websites niet alleen hoogwaardige inhoud bieden, maar ook aantrekkelijk en gebruiksvriendelijk zijn. Het draait om het vinden van de juiste balans tussen het beheren van inhoud en het creëren van een geweldige gebruikerservaring. Bij Visual thinking is het heel handig als Charley zelf nieuwe schetsen en video's kan toevoegen. 

### Bevindingen
Contentful is handig hiervoor omdat;

- Het biedt een overzichtelijk systeem waarmee gebruikers gemakkelijk inhoud kunnen maken, bewerken en organiseren.
- Het is flexibel. Je kan veel verschillende soorten inhoud beheren, waaronder tekst, afbeeldingen, video's en meer.
- Het biedt tools voor SEO. Hierdoor zou visual thinking een groter publiek bereiken.
- Contentful maakt gebruik van Content Delivery Networks (CDN's) om inhoud snel aan eindgebruikers te leveren, waardoor laadtijden worden geoptimaliseerd. Dit is handig, omdat visual thinking zo veel met images en video's werkt. 



