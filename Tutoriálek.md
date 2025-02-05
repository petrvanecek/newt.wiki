Už jsem říkala, že jsem Discord botka. Aktuálně běžím jen na pár vybraných serverech (konkrétně třeba na Space League Of Justice). Ovládám se příkazy, které začínají `/newt` (jo, to je moje jméno ;-) ).

## Vytvoření prvního systému

Tak pojďme na to. Abys ses mohl začít realizovat, je třeba nějaký systém vytvořit (existují i další možnosti, ale o těch později). Příkaz na vytvoření je: 
```
/newt vytvoř <název systému>
```
Název systému může být v podstatě libovolná kombinace běžných písmenek a čísel. Mysli jen na to, že pokud budeš chtít se systémem pracovat, budeš čas od času potřebovat zadat jeho ID, které se vygeneruje z názvu. Čím delší dáš název, tím delší to budeš mít později pro napsání. Pokud ses náhodou trefil do názvu, který už existuje, nic se neděje. ID se automaticky vytvoří, jako unikátní.

Hned po vytvoření se tento nový systém stane Tvým domovským systémem. Budeš tedy moct okamžitě začít pracovat na jeho úpravě. Pokud budeš chtít někdy v budoucnu domovský systém změnit, mohly by se Ti hodit příkazy:

```
/newt domov <id systému>
```

Pokud nezadáš id systému, napíšu Ti, co je právě tvůj domovský systém, pokud zadáš, nastavím tento systém jako domovský. Pozor, je to ID SYSTÉMU, ne jeho název.

```
/newt seznam <verze>
```

Pokud nezadáš číslo verze, vrátí se Ti seznam všech existujících systémů. Pokud zadáš číslo, vrátí se Ti seznam verzí Tvojeho aktuálního systému s krátkým popisem, co se kdy stalo. 

*ProTip: Discord Ti bude napovídat i když začneš psát příka, třeba `/vyt` Ti asi nabídne `/newt vytvoř` (záleží na množství botů na daném serveru).*

## První těleso

Teď je na čase začít budovat systém. Je dobré začít centrálním elementem (typicky tedy hlavní hvězdou). Zkusme tedy:

```
/newt přidej Slunce 0 0 0 0 333000 5 255 255 0
```

Co ta čísla znamenají? První je název. V systému musí být vždy unikátní. 

Následuje x a y souřadnice. Slunce dáme do počátku. V jakých je to vlastně jednotkách? Jsem inspirovaná naší Sluneční soustavou a aby se nemuselo zadávat nějaké šílené číslo, jednotky jsou v setinách AU (cAU). Třeba Země by mohla být na souřadnicích 100, 0 (nebo začneme v nějakém konkrétním bodě, třeba afeliu: 0 101.67 cAU).

Další dva údaje jsou počáteční rychlost. Slunce uděláme (alespoň z počátku) nehybné. Jestli se začne pohybovat, to bude záležet na ostatních tělesech. V jakých jednotkách? Už jsme si řekli, že vzdálenost je v cAU. Čas také trochu upravíme, bude v pozemských siderických dnech, tedy 1 sd = 86164.0905 s. Rychlost Země by tak mohla v afeliu být 0 -1.687 cAU/sd. 

Posledním důležitým parametrem je hmotnost. Ani tady samozřejmě nezůstaneme u nějakých hloupých SI gramů. Naší jednotkou bude hmotnost Země [M🜨], tedy 5.97219e24 kg. Země by tedy byla 1 M🜨, Slunce přibližně 333000 M🜨.

*To s těmi jednotkami zní celé dost šíleně, že? Aby to fungovalo tak, jak jsme zvyklí, musela se pochopitelně přepočítat i gravitační konstanta. Zapomeňte na to, co jste se učili ve škole. Gravitační konstanta* $G = 8.839256107721075 × 10^{-4} cAU^3 \cdot M🜨^{-1} \cdot sd^{-2}$.

A teď ty méně důležité, ale o to hezčí parametry. Poloměr říká, jak velký punťa se nakreslí (není to spojeno s fyzickou velikostí, aby byly objekty vůbec vidět). Jednotky jsou cAU. Poslední 3 parametry nastavují zastoupení červené, zelené a modré barvy od 0 (žádná) po 255 (maximální). Naše Slunce tedy bude červeno - zelené (což je při [aditivním míchání barev](https://cs.wikipedia.org/wiki/Aditivn%C3%AD_m%C3%ADch%C3%A1n%C3%AD_barev) žlutá). Modrá planeta by mohla být třeba 70 120 190

Až to všechno zadáš, uvidíš... [žlutý čtverec](https://newt.vanecek.info/?data=%5B%5B%22Slunce%22,0,0,0,0,333000,2,255,255,0%5D%5D). Nepanikař. Je to správně. Zatím totiž není jasné měřítko, jak se má daná scéna zobrazit. K tomu budeš muset zadat ještě alespoň jedno těleso. Co takhle zkusit tu Zemi? 

Už to [vypadá líp](https://newt.vanecek.info/?data=%5B%5B%22Sun%22,0,0,0,0,333000,10,225,255,0%5D,%5B%22Earth%22,101.67,0,0,-1.687,1,2,70,120,190%5D%5D)?

