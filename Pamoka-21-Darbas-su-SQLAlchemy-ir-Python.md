# Darbas su SQLAlchemy ir Python
# Įvadas

SQLAlchemy yra galinga Python biblioteka, kuri leidžia dirbti su duomenų bazėmis naudojant ORM (Object Relational Mapping) principą. ORM suteikia galimybę manipuliuoti duomenimis naudojant Python klases vietoje tiesioginių SQL užklausų, todėl duomenų valdymas tampa lankstesnis ir suprantamesnis.

Šiame dokumente aptariami pagrindiniai SQLAlchemy naudojimo principai, įskaitant duomenų bazės kūrimą, duomenų įterpimą, skaitymą, atnaujinimą, trynimą, paiešką bei skaičiavimus su pavyzdžiais.

***

# Duomenų bazės sukūrimas ir modelio aprašymas

Prieš pradedant darbą su duomenimis, reikia aprašyti jų struktūrą. SQLAlchemy leidžia tai padaryti naudojant klases, kurios atitinka duomenų bazės lenteles.

<pre><code>
from sqlalchemy import Column, create_engine, Integer, String, Float
from sqlalchemy.orm import declarative_base

# Sukuriama arba prisijungiama prie SQLite duomenų bazės
engine = create_engine("sqlite:///projektai.db")
Base = declarative_base()

# Lentelės aprašymas
class Projektas(Base):
    __tablename__ = "projektai"
    id = Column(Integer, primary_key=True)
    pavadinimas = Column(String)
    kaina = Column(Float)

# Sukuriamos lentelės
Base.metadata.create_all(engine)
</code></pre>

Šiame pavyzdyje sukuriama projektai lentelė su trimis laukais:

* id – unikalus projekto identifikatorius.
* pavadinimas – projekto pavadinimas.
* kaina – projekto kaina.

***

# Duomenų įterpimas

Kai turime lentelę, galime į ją įterpti duomenis. SQLAlchemy leidžia tai padaryti naudojant session.add() ir session.commit() metodus.

<pre><code>
from sqlalchemy.orm import sessionmaker

Session = sessionmaker(bind=engine)
session = Session()

# Naujo projekto sukūrimas
naujas_projektas = Projektas(pavadinimas="Tiltas", kaina=500000)
session.add(naujas_projektas)
session.commit()
</code></pre>

Naudojant session.add(), sukuriamas naujas įrašas duomenų bazėje, o session.commit() išsaugo pakeitimus.

***

# Duomenų skaitymas

Norėdami matyti duomenis, galime atlikti užklausas ir gauti visus arba tam tikrus įrašus.

<pre><code>
# Visų projektų atvaizdavimas
visi_projektai = session.query(Projektas).all()
for projektas in visi_projektai:
    print(projektas.id, projektas.pavadinimas, projektas.kaina)
</code></pre>

Funkcija query().all() grąžina visus lentelėje esančius įrašus, kuriuos galima iteruoti.

***

# Duomenų atnaujinimas
Kartais reikia pakeisti duomenis – tai galima padaryti ieškant konkretaus įrašo ir pakeičiant jo reikšmes.

<pre><code>
# Projekto paieška pagal ID ir atnaujinimas
projektas = session.get(Projektas, 1)
projektas.kaina = 600000
session.commit()
</code></pre>

Šis kodas atnaujina projekto kainą, ieškant jo pagal ID. session.commit() užtikrina, kad pakeitimai išsaugomi duomenų bazėje.

***

# Duomenų trynimas
Jei projektas nebereikalingas, jį galima pašalinti iš duomenų bazės.

<pre><code>
# Projekto pašalinimas pagal ID
projektas = session.get(Projektas, 2)
session.delete(projektas)
session.commit()
</code></pre>

Naudojant session.delete(), galima pašalinti konkretų įrašą, o session.commit() išsaugo pakeitimus.

***

# Paieška ir filtravimas
Dažnai reikia rasti tam tikrus įrašus pagal jų savybes. SQLAlchemy leidžia lengvai atlikti paiešką ir filtravimą.

<pre><code>
# Filtravimas pagal kainą
brangus_projektai = session.query(Projektas).filter_by(kaina=1000000).all()
for projektas in brangus_projektai:
    print(projektas.pavadinimas, projektas.kaina)
</code></pre>

Jei reikia lankstesnių paieškų, galima naudoti filter() metodą su sąlygomis.

<pre><code>
# Paieška pagal dalinį pavadinimo atitikimą
projektai = session.query(Projektas).filter(Projektas.pavadinimas.ilike("%Tiltas%"))
for projektas in projektai:
    print(projektas.pavadinimas, projektas.kaina)
</code></pre>

***

# Rikiavimas ir skaičiavimai
SQLAlchemy leidžia ne tik rūšiuoti duomenis, bet ir atlikti įvairius skaičiavimus.

<pre><code>
# Projektų rikiavimas pagal kainą
projektai = session.query(Projektas).order_by(Projektas.kaina).all()
for projektas in projektai:
    print(projektas.pavadinimas, projektas.kaina)
</code></pre>

Taip pat galima atlikti sumavimus ir vidurkių skaičiavimus.

<pre><code>
from sqlalchemy import func

# Projekto kainų suma
suma = session.query(func.sum(Projektas.kaina)).scalar()
print("Visų projektų suma:", suma)

# Vidutinė kaina
vidurkis = session.query(func.avg(Projektas.kaina)).scalar()
print("Vidutinė kaina:", round(vidurkis))
</code></pre>

***

# Išvados
* **SQLAlchemy suteikia lankstų būdą valdyti duomenų bazes naudojant Python klases.**
* **ORM leidžia dirbti su duomenimis be tiesioginių SQL užklausų, palengvindamas duomenų tvarkymą.**
* **Galima atlikti visus pagrindinius duomenų bazės veiksmus: įterpimą, skaitymą, atnaujinimą ir trynimą, naudojant intuityvius metodus.**
* **Paieškos, rikiavimo ir skaičiavimų funkcijos leidžia efektyviai manipuliuoti duomenimis ir atlikti analizes.**

SQLAlchemy yra naudingas įrankis tiek mažiems, tiek dideliems projektams, suteikiantis lengvą būdą dirbti su duomenų bazėmis Python aplinkoje.