# **Matematiniai Operatoriai**

Python palaiko įvairias matematines operacijas, kurios leidžia atlikti skaičiavimus su skaičiais. Štai keletas pagrindinių matematinių operatorių ir kaip jie veikia:

**Sudėtis ir Atimtis:**

<pre><code>numb1 = 11
numb2 = 2
numb3 = 1.5

# Sudėtis
res = numb1 + numb2
print(res)  # 13

# Atimtis
res = numb1 - numb2
print(res)  # 9</code></pre>

Sudėtis (+) ir atimtis (-) naudojamos skaičių sumavimui ir atimčiai. Šiuo atveju 11 + 2 duoda 13, o 11 - 2 duoda 9.

**Daugyba ir Dalyba:**

<pre><code># Daugyba
print(numb1 * numb2)  # 22

# Dalyba
print(numb1 / numb2)  # 5.5</code></pre>

Daugyba (*) ir dalyba (/) leidžia padauginti ir padalinti skaičius. Pvz., 11 * 2 yra 22, o 11 / 2 yra 5.5.

**Dalyba iki sveiko skaičiaus ir Modulus:**

<pre><code># Dalyba iki sveiko skaičiaus
print(numb1 // numb2)  # 5
print(numb1 // 7)  # 1
print(numb1 // 99)  # 0

# Modulus - dalybos liekana
print(numb1 % 7)  # 4
print(13 % 5)  # 3</code></pre>
Dalyba iki sveiko skaičiaus (//) grąžina tik sveiką dalybos rezultatą, pvz., 11 // 2 yra 5. Modulus (%) grąžina dalybos liekaną, pvz., 11 % 7 yra 4.
***
# Duomenų Tipai



Python turi keletą duomenų tipų, kurie yra svarbūs norint suprasti, kaip Python veikia su skirtingais duomenimis. Duomenų tipus Python nustato ir priskiria automatiškai.



**Pagrindiniai Duomenų Tipai:**

<pre><code>
numb1 = 10
numb2 = 1.5
text = "Hello, world"
 
# Skaičių tipai
print(type(numb1))  # <class 'int'>
print(type(numb2))  # <class 'float'>

# Teksto tipas
print(type(text))  # <class 'str'></code></pre>
Python turi kelis pagrindinius duomenų tipus: int (sveikieji skaičiai), float (skaičiai su kableliu) ir str (tekstai).

*Matematinės Operacijos su Skirtingais Tipais:*

<pre><code>
# Matematinės operacijos tarp skirtingų tipų
res = "100" + 1  # Tai sukels klaidą
</code></pre>
Skirtingų tipų (pvz., str ir int) negalima tiesiogiai naudoti matematinėse operacijose, nes tai sukels klaidą.

# Tekstinė įvestis, duomenų tipo keitimas
**Input funkcija:**

Funkcija input() naudojama norint gauti duomenis iš vartotojo. Tačiau šie duomenys visuomet yra grąžinami kaip str (teksto) tipo duomenys, nepriklausomai nuo to, ar vartotojas įveda tekstą, ar skaičių.

<pre><code>
user_input = input("Įveskite skaičių: ")
input_to_int = float(user_input)
res = input_to_int * 100
print("Daugyba iš 100 yra:", res)
</code></pre>

Šiame kode vartotojo prašoma įvesti skaičių, tada naudojama float() funkcija, kuri konvertuoja tekstinę eilutę į float. Po to atliekama daugybos operacija, kurios rezultatas yra išspausdinamas.

Funkcija float() konvertuoja eilutę į skaičių su kableliu.
Funkcija int() konvertuoja eilutę į sveikąjį skaičių, tačiau veiks tik jei eilutė turi sveikąjį skaičių.
Dažnos klaidos:

Jei vartotojas įveda ne skaičių, o tekstą, naudojant int() arba float() funkcijas bus išmesta klaida. Todėl prieš atliekant konvertavimą būtina užtikrinti, kad įvestas teisingas formatas arba naudoti klaidų tvarkymo mechanizmus (pvz., try-except).

***

# Stringų Indeksavimas

Stringų indeksavimas leidžia pasiekti atskirus simbolius ar jų sekas tekstuose.

Indeksavimas:

Indeksavimas leidžia pasiekti specifinius simbolius stringe pagal jų poziciją. Teigiami indeksai skaičiuojami nuo stringo pradžios, o neigiami - nuo pabaigos.

Štai kaip atrodo stringas "ABCDE" su teigiamais ir neigiamais indeksais:


