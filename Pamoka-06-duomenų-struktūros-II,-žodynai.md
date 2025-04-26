# Žodynai Python kalboje
# Žodyno sukūrimas ir duomenų pasiekimas
# Žodynai („dict“) Python kalboje:
* Žodynai yra duomenų struktūros, kuriose duomenys saugomi poromis raktas: reikšmė.
* Kiekvieno elemento reikšmė pasiekiama per unikalų raktą.
* Raktai dažniausiai būna string tipo, tačiau reikšmės gali būti bet kokio tipo.
* Python žodynai gali būti suderinami su JSON formatu, tačiau jie nėra tas pats, kas JSON, bet gali būti konvertuojami į JSON.

**Pavyzdys:**
* Kodu yra sukuriamas žodynas person_info, kuris saugo informaciją apie asmenį. Jame pateikiama:
   * Vardas: Albert,
   * Pavardė: Einstein,
   * Kalbos: [German, Latin, Italian, English],
   * Profesija: Professor Berlyno universitete.

<pre><code>
# žodyno su duomenimis sukūrimas
person_info = {
    "name": "Albert",
    "surname": "Einstein",
    "languages": ["German", "Latin", "Italian", "English"],
    "occupation": {"role": "Professor",
                   "workplace": "Uni of Berlin"
                   }
}

print(person_info)
print(type(person_info))

{'name': 'Albert', 'surname': 'Einstein', 'languages': ['German', 'Latin', 'Italian', 'English'], 'occupation': {'role': 'Professor', 'workplace': 'Uni of Berlin'}}
class 'dict'

</code></pre>

# Reikšmių pasiekimas pagal raktus
Įvairių reikšmių pasiekimas per raktus, pvz., vardas pasiekiamas per raktą "name", pavardė per "surname", profesija per "occupation", o kalbos išrenkamos pagal indeksą sąraše.

<pre><code>
res = person_info["name"]
print(res)   # Albert

print(person_info["surname"])  # Einstein

print(person_info["languages"])  # ['German', 'Latin', 'Italian', 'English']
print(person_info["languages"][1])  # Latin
print(person_info["languages"][2])  # Italian

print(person_info["occupation"])   # {'role': 'Professor', 'workplace': 'Uni of Berlin'}
print(person_info["occupation"]["role"])   # Professor
print(person_info["occupation"]["workplace"])   # Uni of Berlin
</code></pre>

# Iteracija per žodyną
Kaip naudojamas for ciklas iteruoti per žodyną person_info, kad būtų atspausdinti visi raktai ir jų reikšmės.

<pre><code>
# dict for cikle
for key, value in person_info.items():
    print(key, value)
</code></pre>

# Klaida

Paskutiniame kodo fragmente bandoma pasiekti raktą "spouse", kurio nėra žodyne, todėl įvyksta klaida.

<pre><code>
# CRASH, kai raktas neegzistuoja
print(person_info["spouse"])
</code></pre>

# Žodyno užpildymas duomenimis
Pradžioje sukuriamas tuščias žodynas auto, kuris vėliau pildomas duomenimis apie automobilį. Naujų raktų-reikšmių porų pridėjimas ir esamų reikšmių keitimas.

<pre><code>
# pradedam nuo tuščio
auto = {}
print(auto)

# pildom duomenimis
auto["make"] = "Audi"
print(auto)  # {'make': 'Audi'}

auto["make"] = "BMW"
print(auto)  # {'make': 'BMW'} # tas pats raktas "make" perrašomas nauja reikšme "BMW"

auto["model"] = "x5"
print(auto)  # {'make': 'BMW', 'model': 'x5'} # pridedamas naujas raktas "model" su reikšme "x5"

auto["colors"] = ["red", "white", "black"] # dar vienas naujas raktas "colors" su sąrašu kaip reikšme.
print(auto)  # {'make': 'BMW', 'model': 'x5', 'colors': ['red', 'white', 'black']}
</code></pre>

# Žodynų sujungimas naudojant .update()
Toliau žodynas papildomas kitų žodynų informacija, naudojant .update() metodą.

<pre><code>
# keletos žodynų sujungimas
bonus_info = {"engine": 2, "interior": "leather"}
auto.update(bonus_info)
print(auto)  # {'make': 'BMW', 'model': 'x5', 'colors': ['red', 'white', 'black'], 'engine': 2, 'interior': 'leather'}

auto.update({"year": 2000, "eco2000": True})
print(auto)  # {'make': 'BMW', 'model': 'x5', 'colors': ['red', 'white', 'black'], 'engine': 2, 'interior': 'leather', 'year': 2000, 'eco2000': True}
</code></pre>

# Duomenų pašalinimas ir reikšmių keitimas
Pašalinamos nereikalingos poros ir keičiamos reikšmės, įskaitant reikšmių sąrašų keitimą.

<pre><code>
del auto["eco2000"]
print(auto)
# Pašalinamas 'eco2000' raktas.

auto.pop("interior")
print(auto)
# Pašalinamas 'interior' raktas su pop().

auto["gas_engine"] = auto.pop("engine")
print(auto)
# Pervadinamas 'engine' į 'gas_engine' su reikšmės perkėlimu.

auto["year"] = 2001
print(auto)
# Metai atnaujinami į 2001.

auto["year"] += 10
print(auto)
# Metai padidinami +10 → 2011.

auto["colors"].append("yellow")
print(auto)
# Į spalvų sąrašą pridedama "yellow".

print(auto)
{'make': 'BMW', 'model': 'x5', 'colors': ['red', 'white', 'black', 'yellow'], 'year': 2011, 'gas_engine': 2}
</code></pre>