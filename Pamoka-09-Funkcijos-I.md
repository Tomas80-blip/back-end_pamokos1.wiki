# Paskaita: Funkcijos ir jų naudojimas
# Įvadas į funkcijas

Funkcijos yra specialiai apibrėžti kodo fragmentai, kurie gali būti iškviečiami pagal pavadinimą bet kurioje programos dalyje. Jos padeda organizuoti ir struktūrizuoti kodą, leidžia išvengti kodo kartojimo, nes funkcijas galima naudoti pakartotinai.

# Funkcijų paskirtis
Funkcijos leidžia sugrupuoti logiką į atskirus blokus, kurie gali būti iškviečiami kelis kartus. Šis pavyzdys parodo, kaip aprašyti funkciją ir kaip ji gali būti naudojama programoje.

<pre><code>
# def (mūsų sugalvotas funkcijos pavadinimas) (): - skliausteliuose, funkcijos priimamasis
def say_hello():
    print("Hello world!!!")
    print("Funkcija atsisveikina")

# Funkcija aprašyta, bet kol kas dar nevykdyta.


say_hello()
# Funkcija iškviečiama.
# Ji išspausdina:
# Hello world!!!
# Funkcija atsisveikina

res = say_hello()
print(res)
# Ji išspausdina:
# Hello world!!!
# Funkcija atsisveikina
# None

# Funkcija vėl iškviečiama, todėl vėl atspausdinami tie patys tekstai.
# BET: kadangi funkcijoje nėra `return`, ji automatiškai grąžina `None`.
# Todėl kintamajam `res` priskiriama reikšmė `None`

Norint, kad funkcija kažką grąžintų (o ne tik spausdintų), galima naudoti return.

def say_hello():
    return "Hello world!!! Funkcija atsisveikina"

res = say_hello()
print(res) # Hello world!!! Funkcija atsisveikina

</code></pre>

**Apibendrinimas:** Funkcijos „say_hello“ pavyzdys demonstruoja, kaip galima išvengti kodo kartojimo, apibrėžiant atskiras funkcijas ir jas iškviečiant, kai reikia.

# Argumentai ir return reikšmės
Funkcijos gali priimti argumentus (duomenis) ir grąžinti reikšmes naudojant return. Tai leidžia atlikti veiksmus su perduotais duomenimis ir gauti rezultatą.

<pre><code>
def give_hello_world():
    return "Hello world!"

res = give_hello_world()
print(res)  # Hello world!

def sudauginti(a, b):
    atsakymas = a * b
    return atsakymas

rezultatas = sudauginti(3, 4)
print(rezultatas)  # Išves: 12

</code></pre>

**Apibendrinimas:** Funkcija give_hello_world parodo, kaip return naudojama grąžinti rezultatą. Tai padeda bendrauti funkcijoms ir pagrindinei programai.

# Funkcijos su keliais argumentais

Funkcijos gali priimti kelis argumentus ir vykdyti veiksmus su kiekvienu iš jų. Tai suteikia galimybę apdoroti daugiau duomenų vienu metu.

<pre><code>
def say_hello_to2(name1, name2):
    hello_string = f"Hello to {name1} and hello to {name2}"
    return hello_string

res = say_hello_to2("Ramūnas", "Adomas")
print(res)
</code></pre>

**Apibendrinimas:** Funkcija say_hello_to2 priima du argumentus ir grąžina pasisveikinimą abiem žmonėms. Funkcijos gali apdoroti kelis duomenis vienu metu, atsižvelgiant į jų paskirtį.

# Numatytosios reikšmės ir keyword argumentai
Šiame fragmente parodoma, kaip funkcijoms galima suteikti numatytąsias argumentų reikšmes ir kaip jas galima perduoti naudojant keyword argumentus.

<pre><code>
def greet(name="Drauge"):
    print(f"Hello, {name}!")

greet()  # Hello, Drauge!
greet("Ramūnas")  # Hello, Ramūnas!
</code></pre>

Dalis argumentų gali būti poziciniai, jie rašomi pirmieji, po to rašomi keyword argumentai su numatytomis(default) reikšmėmis.

<pre><code>
# pacientas - paprastas argumentas
# gydytojas - default, keyword argumentas, jam priskiriama iškarto reikšmė,
# nes gydytojas gyd. Pagalnutylenis, yra pagrindinis ir dažniausiai priima
# pacientus
def priimk_pacienta(pacientas, gydytojas="gyd. Pagalnutylenis"):
    irasas_gyd_zurnale = f"Pacientas {pacientas}, priėmė {gydytojas}"
    return irasas_gyd_zurnale


res = priimk_pacienta("Adomas")
print(res)  # Pacientas Adomas, priėmė gyd. Pagalnutylenis

res = priimk_pacienta("Rolandas")
print(res)  # Pacientas Rolandas, priėmė gyd. Pagalnutylenis

res = priimk_pacienta("Adomas", gydytojas="gyd. Pakeitenis")
print(res)  # Pacientas Adomas, priėmė gyd. Pakeitenis
</code></pre>

**Apibendrinimas:** Naudojant numatytąsias argumentų reikšmes, galima užtikrinti, kad funkcija veiks net ir be pateiktų argumentų. Keyword argumentai leidžia nurodyti reikšmes konkretiems parametrams pagal pavadinimą.

# Loginiai jungikliai funkcijose
Funkcijos gali naudoti loginę struktūrą sprendimams priimti pagal argumentus. Loginiai jungikliai leidžia keisti funkcijos elgesį pagal perduotus duomenis. Loginiams jungikliams naudojami keyword argumentai su numatytomis reikšmėmis True arba False

<pre><code>
# speciali dalybos funkcija vykdanti
# paprastą dalybą ARBA  dalybą iki sveiko skaičiaus (logika keičiasi)
# Jei iki_sveiko_sk=False (numatytasis variantas) → paprasta dalyba su /.
# Jei iki_sveiko_sk=True → sveikojo dalmens dalyba su //
def dalink_spec(sk1, sk2, iki_sveiko_sk=False):
    if not iki_sveiko_sk:
        return sk1 / sk2
    else:
        return sk1 // sk2

print(dalink_spec(10, 3, iki_sveiko_sk=False))  # 10 / 3 = 3.333...
print(dalink_spec(9, 2, iki_sveiko_sk=False))   # 9 / 2 = 4.5
print(dalink_spec(15, 5, iki_sveiko_sk=False))  # 15 / 5 = 3.0

print(dalink_spec(10, 3, iki_sveiko_sk=True))   # 10 // 3 = 3
print(dalink_spec(9, 2, iki_sveiko_sk=True))    # 9 // 2 = 4
print(dalink_spec(15, 5, iki_sveiko_sk=True))   # 15 // 5 = 3
</code></pre>

**Apibendrinimas:** Loginiai jungikliai leidžia funkcijai grąžinti rezultatą pagal tam tikrą sąlygą. Pavyzdžiui, funkcija is_even patikrina, ar skaičius lyginis.

# Docstringai funkcijose
Docstringai naudojami funkcijos aprašymui, siekiant aiškiai nurodyti, ką ji daro, kokius argumentus priima ir ką grąžina. Doctringus galima matyti Pycharm užvedos pelės žymeklį ant funkcijos iškvietimo, tas suteikia patogumą išsiaiškinti ką daro viena ar kita funkcija.

<pre><code>
def say_hello(name):
    """
    Priima vardą ir atspausdina pasisveikinimą.
    :param name: str - vardas žmogaus
    :return: None
    """
    print(f"Hello, {name}")

say_hello("Jonas") # Hello, Jonas
</code></pre>

**Apibendrinimas:** Docstringai pateikia funkcijos dokumentaciją, kuri leidžia programuotojams greitai suprasti funkcijos paskirtį ir kaip ji naudojama.

# Type hints ir anotacijos
Type hints leidžia nurodyti duomenų tipus, kuriuos funkcijos priima arba grąžina. Tai padidina kodo aiškumą ir gali padėti išvengti klaidų, nes anotacijas naudoja automatiniai parašyto kodo tikrintojai.

<pre><code>
def add(x: int, y: int) -> int:
    return x + y

res = add("10", 10)  # bus rodomas įspėjimas
</code></pre>

**Apibendrinimas:** Type hints naudojimas nurodo funkcijos argumentų ir grąžinamų duomenų tipus, padedant programuotojams aiškiau suprasti, kokie duomenys turėtų būti perduodami funkcijoms ir kokio tipo rezultatai bus grąžinami