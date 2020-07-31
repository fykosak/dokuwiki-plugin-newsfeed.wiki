====== FKSnewsfeed plugin ======
[[https://www.dokuwiki.org/plugin:fksnewsfeed|Oficialna dokumentácia bude pribúdať tu.]]

[[spolecne:dokuwiki:pluginy:fksnewsfeed:prechod|prechod medzi verziami]]

[[spolecne:dokuwiki:pluginy:fksnewsfeed:old|Stará doc]]

[[spolecne:dokuwiki:pluginy:fksnewsfeed:nove_poradie|Usecase a diskusia o novom poradí noviniek]]

===== Ako pracovať s novými aktualitami =====


==== Pridanie novinky ====
  * ostáva (skoro) ako u súčasného systému

  - Org prejde na stránku kde sa zobrazuje kanál, do ktorého chce pridať novinku
  - Org klikne na tlačitko //Vytvoriť novinku// 
  - Systém vytvrí prázdne editovacie pole novinky
  - Org vyplní polia nasledovane:
    * //Nadpis// -- je názov aktuality, má byť krátky a výstižný
    * //E-mail// -- je predvyplnený systémom, je to mail na autora novinky
    * //Autor// -- meno (prezývka) ORGa čo vytvára novinku, opäť je to predvyplnené  
    * //Datum// -- je dátum uverejnenia, **je to prarameter podľa ktorého sa novinky zoradujú**  
    * //Obrázek// -- cesta k obrázku v dokuwiki. 
    * //Kategorie// -- je kategória novinky, podľa kategre novinky sa určuje jej vzhľad
    * //text// -- reprezentovaný textareaov je obsah novinky, ako jediný sa píše v dokuwiki syntaxi.
  - Org po vyplnení klikne na tlačítko //uložiť// 
  - Systém novinku uloží
  - Systém novinku pridá do streamu,
  - Systém pridá novinku do všetkych oddených streamov
  - Systém presmeruje Orga na stránku, kde klikol na tlačítko vytvoriť novinku.

==== Zmena poradia ====
  * **obdobná zmena poradia ako u šúčasného systému nieje možná.**

==== Pridanie/editácia priority novinky ====
  * pridanie priority je pre každý stream nezávyslé.

  - **Org prejde na stránku, kde sa zobrazuje stream, kde chce pridať prioritu novinke.**
  - **Org vyhľada novinku, ktorej chce zmeniť prioritu**
  - **org klikne na //[Pridať|Upraviť] prioritu// pri danej novinke**
  - **Systém zobrazi (vysúvaciu lištu) s editáciou prioruty**
  - **Org vyplní polia nasledovne:**
    * //Priorita// -- **číslo (int), ktoré určuje ako moc sa snaží má byť novinka v predu**
    * //Priorita od// -- **dátum od kedy má platiť priorita novinky**
    * //Priorita do// -- **dátum do kedy má platiť priorita novinky**
  - **Org následne klikne na tlačítko uložiť**
  - **Systém uloží prioritu**
  - **Systém zobrazí pôvodnú stránku**


==== Pridanie novinky do streamu ====
  * **Org prejde na stranku kde sa zobrazuje stream**
  * **Org klikne na** //pridat novinku do kanalu// 
  * **System zobrazi vsetky novinky( ktore sa daju pridat do streamu) **
  * **System ku kazdej novinke prida tlacitko ** // pridat do kanalu//
  * **Klikne na tlacitko ** // pridat do streamu// ** u novinky ktoru chce pridat do streamu ** 

==== Editácia novinky ====
  * ostáva rovnaká ako u pôvodného systému

  - Org prejde na stránku kde sa zobrazuje kanál, do ktorého chce pridať novinku
  - Org nájde noviniku, ktorú chce editovať a klikne na tlačitko //Upraviť novinku//
  - Následne vyplní formulár podľa UseCase **Pridanie priority novinky**



===== Čo sú a ako fungujú vlákna? =====
==== Čo sú to vlákna? ====

Vlákna (v kode streamy) sú samostatné na sebe defaltne nezávysle novinky na webe.
Do každého vlákna sa dajú pridávať novinky, a s každým z týchto vlákien sa dá pracovať samostatne.

==== Prečo sú vlakna potrebné? ====
Systém vlákien reaguje to na požiadavky lepšieho informovania ľudí o akciách a aktualitách súvisiacich nielen s akciami.
Vďaka možnosti nastaviť závyslosti, je návšetvník vždy informovaný o aktualiatách týkajucich sa len danej problematiky.

==== Ako to bude na FYKOSe? ====
Každá akcia má (bude mať) vytvorený samostatný stream, do ktorého sa budú dať pridávať aktuality bude zobrazený, vždy pri danej akcíi ako je napr. už teraz u [[http://fykos.cz/akce/dsef|DSEFu]].
Budú existovať samostatné streamy na DSEF TSAF fyzikláni VAF a seminár (úlohy poradí etc...)
a ich obrazy v angličtine.

==== Ako fungujú vlákna ====
Po pridaní novinky do tohoto rodičovského (matky) sa automaticky pridá aj do streamu dietata (dcera), 
Teda aktualitu netreba zvlášť pridávať na 2 miesta.
Celé by to malo prispieť lepšiemu informovaniu a zjednodušeniu práce.





