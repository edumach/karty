
# Karty


## Příprava

1. Přihlas se **v terminálu** na server TuX a přesuň se do adresáře `~/www`
2. Gitem naklonuj repozitář `https://github.com/edumach/karty`
3. Tím vznikne adresář `~/www/karty/`
    ```
    $ cd www
    $ git clone https://github.com/edumach/karty
    cd karty
    ```
4. Zkontroluj funkčnost webu na URL `https://tux.panska.cz/~10XPrijmeniJ/karty`



## Úkol

Napiš PHP skript, který **zobrazí pět náhodných karet z balíčku 52 karet**. 

- Tlačítkem **Rozdej** se vygeneruje jiných pět karet.
- Karty budou vedle sebe a v nějaké rozumné velikosti a větším rozestupem (pomocí CSS): [https://php.edumach.cz/sample/vlajky.html](https://php.edumach.cz/sample/vlajky.html)
- Obrázky karet jsou v adresáři `img`. Relativní cesta k nim bude

    ```html
    <img src="img/nazev.png">
    ```
    V případě PHP je zápis nutné opravit, protože znak `"` je vždy párový. tento zápis nebude fungovat:
    ```php
    <?php
    echo "<img src="img/53.png">"
    ?>
    ```
    PHP překladač "vidí" dva řetězce: `"<img src="` a `">"`. Mezi ním je `img/53.png`, který překladač vyhodnotí jako chybu - nerozumí tomu. Řešení je snadné - vnořené uvozovky **escapovat** takto:
    ```php
    <?php
    echo "<img src=\"img/53.png\">"
    ?>
    ```
    Zápis `\"` říká, že znak `"` je jen znak, nikoliv řídící (párový) znak.
    Dalším možným řešením je místo vnořených uvozovek použít jednoduché uvozovky (apostrofy):
    ```php
    <?php
    echo "<img src='img/53.png'>"
    ?>
    ```

- Název souboru každého obrázku se skládá ze dvou cifer. Stačí vygenerovat náhodné číslo pro první cifru v rozsahu ... (jakém?) a pak pro druhé v rozsahu ... (jakém?) a pak je jen "slepit" např. takto: `$c1$c2`. Pamatujte, že **PHP generuje HTML kód**. Potřebujete pouze vygenerovat dvě vhodné cifry, např. `$c1 = 5` a `$c2 = 3`, ne hodnotu "padesát tři":

    ```php
    <?php
    echo "<img src=\"img/$c1$c2.png\">"
    ?>
    ```
    Po zpracování vygeneruje PHP překladač toto:
    ```html
    <img src="img/53.png">
    ```

    Jak prosté :) 

💡 Problém: U takto generovaných karet může nastat stav, že budou dvě stejné. V extrémním případě i více než dvě. Zkus vymyslet, jak by to šlo vyřešit?


## Odevzdání
Hotový funkční skript na URL `https://tux.panska.cz/~10XPrijmeniJ/karty`. Zkontroluji si jej přímo tam. 


