## Up for grabs

### Fra http://todomvc.com/
* **KnockoutJS** - Stian
* **Ext.js** - Litt usikker på om vi skal ta med denne, ser ut til å være kun en issue i gammel eksempelkode : http://www.cvedetails.com/cve/CVE-2007-2285/


### Fra https://developers.google.com/speed/libraries/devguide
* **Web Font Loader**

### Templating
* **mustache**
* **handlebars**
* **jquery templates**

### Andre:

* **spine**
* **zepto**
* **jQuery plugins**
 * **jQuery.rs**
 * **jQuery.royalslider**
 * **jQuery.thickbox**
 * **jQuery.fittext**
 * **Flere**
* **JSON.js/JSON2.js**
* **jQuery Mobile** 1.0RC1 har mange XSS sårbarheter. Legge inn følgende [sårbarheter](http://osvdb.org/search/search?search%5Bvuln_title%5D=jquery&search%5Btext_type%5D=titles&search%5Bs_date%5D=&search%5Be_date%5D=&search%5Brefid%5D=&search%5Breferencetypes%5D=&search%5Bvendors%5D=&search%5Bcvss_score_from%5D=&search%5Bcvss_score_to%5D=&search%5Bcvss_av%5D=*&search%5Bcvss_ac%5D=*&search%5Bcvss_a%5D=*&search%5Bcvss_ci%5D=*&search%5Bcvss_ii%5D=*&search%5Bcvss_ai%5D=*&kthx=search).

## Ferdig
* **angularjs** - Ståle - Ferdig, men ikke funnet noe (ng-bind-unsafe gir XSS, men API-er slik i 1.0.x/1.1.x [nytt kontekstbasert sikkerhetskonsept](https://github.com/angular/angular.js/commit/bea9422ebfc8e80ee28ad81afc62d2e432c85cbb)  introduseres i versjon 1.2.x)
* **jQuery** - Erlend 
* **jQuery UI** - Erlend
* **Prototypejs** - Erlend 
* **emberjs**  - Erlend 
* **sessvars** - Erlend (tok med denne ettersom den beit Yahoo)
* **Dojo** - Erlend 
* **YUI** - Erlend - (Skeptisk til en del av disse, da de egentlig berører tilhørende flash .swf komponenter - enten må vi se etter flash komponentene, eller nedjustere dem som warnings)
* **backbone** - Erlend
* **Agility.js** - Erlend 
* **Knockback.js** - Erlend
* **CanJS** - Erlend
* **Maria** - Erlend
* **Polymer** - Erlend
* **Sammyjs** - Erlend
* **Stapes** - Erlend
* **MooTools** - Erlend
* **script.aculo.us** - Erlend
* **underscorejs** - Erlend
* **SWFObject** - unconfirmed og finner ikke koden i biblioteket (https://code.google.com/p/swfobject/issues/detail?id=662&q=xss)