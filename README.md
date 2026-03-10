# portfolio-prax-wifi-password-extractor

### 1. Skript, vypracovaný a rozoberaný na Kurze Pen. Testovanie Linux Kali (Python)
Slúži na zisťenie uložených Wifi sietí a hesiel vo Windows.

```python

# Script pre zistenie ulozenych Wifi sieti a ich hesiel vo Windows.
# !Pouzivat len s opravnenim, alebo vo vlastnej sieti!

# Skript zneuziva systemovy nastroj netsh (Network Shell).
# Zoznam sieti: Prikazom netsh wlan show profiles zisti nazvy vsetkych Wi-Fi sieti, ku ktorym pocitac niekedy pripojil.
# Extrakcia hesiel: Pre kazdu najdenu siet spusti prikaz znova s parametrom key=clear, ktory v sekcii "Key Content" zobrazi heslo v citatelnom texte.


# Import kniznice subprocess, ktora umoznuje Pythonu spustat prikazy priamo v terminali.
import subprocess

# Subprocess.check_output([]), spusta prikaz a ulozi jeho textovy vzstup premennej.
#.decode("utf-8,...), konvertuje binarny vystup na text.
# i[1:-1], odstranuje prebytocne medzery na zaciatku a konci.
if __name__=='__main__':
    print('Wifi Helsa')
    meta_data = subprocess.check_output(["netsh", "wlan", "show", "profiles"])
    print(meta_data)
    data = meta_data.decode("utf-8", errors="backslashreplace")
    print(data)
    data = data.split("\n")
    print(data)

    profiles = []

    for i in data:
        if "All User Profile" in i:
            i = i.split(":")

            i = i[1]

            i = i[1:-1]

            profiles.append(i)
# [b.split(":")[1][1:-1]...], sposob, ako prefiltrovat riadky a vytiahnut len cast, kde sa nachadza heslo.
# print(profiles)
    print("{:<30} | {:<}".format("Wifi Nazov", "Heslo"))
    print("---------------------------------------------")

    for i in profiles:
        try:
            vysledky = subprocess.check_output(["netsh", "wlan", "show", "profiles", i , "key=clear"])
            vysledky = vysledky.decode("utf-8", errors ="backslashreplace")
            vysledky = vysledky.split("\n")
            vysledky = [b.split(":")[1][1:-1] for b in vysledky if "Key Content" in b]

            try:
                print("{:<30} | {:<}".format(i, vysledky[0]))

            except IndexError:
                print("{:<30} | {:<}".format(i, ""))


        except subprocess.CalledProcessError:
            print("Vyskytla sa chyba kodovania...")


```

