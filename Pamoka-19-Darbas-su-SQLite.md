# Darbas su SQLite ir Python
# Įvadas
SQLite yra lengvas, integruotas duomenų bazių valdymo mechanizmas, kuris dažnai naudojamas Python projektams. SQLite privalumas yra tas, kad jis nereikalauja atskiro serverio – visa duomenų bazė saugoma viename faile. Šiame dokumente aptariama, kaip Python pagalba prisijungti prie SQLite duomenų bazių, vykdyti SQL užklausas bei atlikti duomenų įterpimo, atnaujinimo ir trynimo operacijas.


***

# Prisijungimas prie Duomenų Bazės

<pre><code>
import sqlite3

# Prisijungimas prie duomenų bazės
conn = sqlite3.connect("pavyzdys.db")
c = conn.cursor()

# Lentelės sukūrimas
c.execute('''CREATE TABLE IF NOT EXISTS studentai (
                vardas TEXT,
                pavarde TEXT,
                klase INTEGER)''')

conn.commit()
conn.close()
</code></pre>

***

# Duomenų Įterpimas (INSERT)

<pre><code>
import sqlite3

# Įterpiamas naujas studentas
with sqlite3.connect("pavyzdys.db") as conn:
    c = conn.cursor()
    c.execute("INSERT INTO studentai (vardas, pavarde, klase) VALUES (?, ?, ?)",
              ("Jonas", "Jonaitis", 10))
</code></pre>

***

# Duomenų Skaitymas (SELECT)

<pre><code>
import sqlite3

# Nuskaitomi visi studentai
with sqlite3.connect("pavyzdys.db") as conn:
    c = conn.cursor()
    for row in c.execute("SELECT * FROM studentai"):
        print(row)
</code></pre>

***

Duomenų Skaitymas (SELECT)

<pre><code>
import sqlite3

# Nuskaitomi visi studentai
with sqlite3.connect("pavyzdys.db") as conn:
    c = conn.cursor()
    for row in c.execute("SELECT * FROM studentai"):
        print(row)
</code></pre>

***

Duomenų Atnaujinimas (UPDATE)

<pre><code>
import sqlite3

# Atnaujinamas studento klasės lygis
with sqlite3.connect("pavyzdys.db") as conn:
    c = conn.cursor()
    c.execute("UPDATE studentai SET klase = 11 WHERE vardas = 'Jonas'")

# Patikriname atnaujinimą
with sqlite3.connect("pavyzdys.db") as conn:
    c = conn.cursor()
    for row in c.execute("SELECT * FROM studentai"):
        print(row)
</code></pre>

***

# Duomenų Ištrynimas (DELETE)

<pre><code>
import sqlite3

# Ištrinamas studentas pagal vardą
with sqlite3.connect("pavyzdys.db") as conn:
    c = conn.cursor()
    c.execute("DELETE FROM studentai WHERE vardas = 'Jonas'")

# Patikriname trynimą
with sqlite3.connect("pavyzdys.db") as conn:
    c = conn.cursor()
    for row in c.execute("SELECT * FROM studentai"):
        print(row)
</code></pre>

***

# Lentelės Sukūrimas

<pre><code>
import sqlite3

# Sukuriama lentelė mokytojams
with sqlite3.connect("pavyzdys.db") as conn:
    c = conn.cursor()
    c.execute('''
        CREATE TABLE IF NOT EXISTS mokytojai (
            vardas TEXT,
            pavarde TEXT,
            dalykas TEXT
        )
    ''')
</code></pre>


***

# Naudojimosi Praktikos
# Parametrizuota Užklausa

<pre><code>
import sqlite3

# Įterpiamas mokytojas su saugia parametrizuota užklausa
with sqlite3.connect("pavyzdys.db") as conn:
    c = conn.cursor()
    c.execute("INSERT INTO mokytojai (vardas, pavarde, dalykas) VALUES (?, ?, ?)",
              ("Tomas", "Tomaitis", "Matematika"))
</code></pre>

Uždarymo Praktika

<pre><code>
# Ryšio uždarymas
conn = sqlite3.connect("pavyzdys.db")
conn.close()
</code></pre>

***

# Apibendrinimas
* Python sqlite3 modulis leidžia lengvai dirbti su SQLite duomenų bazėmis.
* Galima vykdyti pagrindines SQL užklausas – SELECT, INSERT, UPDATE, DELETE.
* Naudojant with bloką užtikrinamas duomenų saugumas ir išvengiama klaidų transakcijų metu.
* Geros praktikos padeda užtikrinti kodų saugumą ir efektyvumą.