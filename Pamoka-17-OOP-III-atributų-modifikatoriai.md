# Atributų Modifikatoriai Python'e

# Įvadas

Šiame dokumente aptariami Python programavimo kalbos atributų modifikatoriai, kurie padeda valdyti duomenų prieinamumą, saugumą ir efektyvumą objektinėje programavimo aplinkoje. Bus išsamiai paaiškinta, kaip naudoti apsaugotus ir privačius atributus, taip pat kaip taikyti dekoratorius @property, @staticmethod ir @classmethod.


***

# Apsaugoti ir Privatūs Atributai

# Apsaugoti Atributai (Protected Attributes)

Apsaugoti atributai žymimi vienu pabraukimu (_). Tai yra konvencija, rodanti, kad šie atributai skirti naudoti tik klasės viduje arba paveldėtose klasėse.

<pre><code>
class Darbuotojas:
    def __init__(self, vardas, pavarde, pareigos):
        self.vardas = vardas
        self.pavarde = pavarde
        self.pareigos = pareigos
        self._atlyginimas = None  # Apsaugotas atributas

    def get_atlyginimas(self):
        if self._atlyginimas:
            print(self._atlyginimas)
        else:
            print("Atlyginimas dar nepaskirtas!!!")

    def set_atlyginimas(self, suma):
        if suma > 0:
            self._atlyginimas = suma
        else:
            print("Atlyginimas negali būti <= 0")
</code></pre>

# Naudojimo Privalumai
* **Aiškumas:** Kodo skaitytojui lengviau suprasti, kurie atributai neturėtų būti keičiami tiesiogiai iš išorės.
* **Lankstumas:** Leidžia paveldėtoms klasėms pasiekti atributus, bet vis tiek saugo juos nuo netyčinio pakeitimo.

# Privatūs Atributai (Private Attributes)
Privatūs atributai žymimi dviem pabraukimais (__). Jie visiškai paslepiami nuo klasės išorės ir netgi nuo paveldėtų klasių.

<pre><code>
class Darbuotojas:
    def __init__(self, vardas, pavarde, pareigos):
        self.vardas = vardas
        self.pavarde = pavarde
        self.pareigos = pareigos
        self.__atlyginimas = None  # Privatus atributas

    def get_atlyginimas(self):
        if self.__atlyginimas:
            print(self.__atlyginimas)
        else:
            print("Atlyginimas dar nepaskirtas!!!")

    def set_atlyginimas(self, suma):
        if suma > 0:
            self.__atlyginimas = suma
        else:
            print("Atlyginimas negali būti <= 0")
</code></pre>

# Naudojimo Privalumai
* **Duomenų apsauga:** Užtikrina, kad svarbūs duomenys nebūtų pasiekiami ar keičiami tiesiogiai.
* **Klaidos prevencija:** Apsaugo nuo netyčinio duomenų sugadinimo paveldėtose klasėse.

# @property Dekoratorius
@property leidžia apibrėžti metodus, kurie veikia kaip atributai. Tai sukuria "virtualius" laukus, kuriuos galima skaityti ar nustatyti kaip įprastus atributus.

<pre><code>
class Darbuotojas:
    def __init__(self, vardas, pavarde, pareigos):
        self.vardas = vardas
        self.pavarde = pavarde
        self.pareigos = pareigos
        self.__atlyginimas = None

    @property
    def atlyginimas(self):
        return self.__atlyginimas if self.__atlyginimas else 0

    @atlyginimas.setter
    def atlyginimas(self, suma):
        self.__atlyginimas = suma if suma >= 0 else 1
</code></pre>

# Privalumai
* **Skaitymo ir rašymo kontrolė:** Leidžia apibrėžti, kaip atributai skaitomi ir nustatomi.
* **Duomenų validacija:** Galima įterpti patikrinimus prieš keičiant reikšmę.
* **Švari sintaksė:** Naudojamas kaip atributas (obj.atlyginimas), bet leidžia valdyti jo elgseną.

***

# @staticmethod Dekoratorius

@staticmethod apibrėžia metodus, kurie nepriklauso nuo klasės ar objekto būsenos. Jie veikia kaip įprastos funkcijos, bet yra susietos su klase struktūrizavimo tikslais.

<pre><code>
class Calculator:
    @staticmethod
    def add(num1, num2):
        return num1 + num2

    @staticmethod
    def sub(num1, num2):
        return num1 - num2
</code></pre>

# Privalumai
* **Struktūrizavimas:** Leidžia tvarkingai grupuoti susijusias funkcijas klasėje.
* **Nepriklausomumas:** Funkcijos neveikia su objekto duomenimis, todėl jas galima naudoti be objekto kūrimo.


***

# @classmethod Dekoratorius
@classmethod apibrėžia metodus, kurie veikia su klase kaip argumentu (cls), o ne su konkrečia instancija.

<pre><code>
class Darbuotojas:
    def __init__(self, vardas, pavarde, pareigos):
        self.vardas = vardas
        self.pavarde = pavarde
        self.pareigos = pareigos

    @classmethod
    def sukurk_is_vienos_eilutes(cls, eilute):
        vardas, pavarde, pareigos = eilute.split()
        return cls(vardas, pavarde, pareigos)
</code></pre>

# Privalumai
* **Alternatyvūs konstruktoriai:** Leidžia kurti objektus naudojant kitokius duomenų formatus.
* **Lankstumas:** Veikia su klase, todėl gali būti lengvai pritaikomas paveldėtose klasėse.

# Išvados
* **Apsaugoti ir privatūs atributai** padeda valdyti duomenų prieigą ir apsaugą.
* **@property dekoratorius** suteikia galimybę kurti virtualius atributus su valdomu prieigos lygiu.
* **@staticmethod ir @classmethod** padeda organizuoti kodą ir suteikia papildomų funkcionalumo galimybių.
* Naudojant šiuos modifikatorius, galima sukurti saugesnįankstesnį ir aiškesnį ko, lankstesnį ir aiškesnį kodą.



