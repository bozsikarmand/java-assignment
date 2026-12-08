[English](README.md) · **Magyar**

# Java-beadandó: Kő, papír, olló

Konzolos kő–papír–olló játék Java nyelven, egyetemi beadandóként készült 2017 áprilisában, a tárolóba 2017 júliusában került fel. A kurzus neve és az egyetem nem szerepel a tárolóban. A felhasználói felület és az azonosítók magyar nyelvűek.

## Mit csinál

- Bekéri a játékos teljes nevét; ha kettőnél kevesebb tagú, kilép, ha számjeggyel kezdődik, figyelmeztet.
- A játékos a (k)ő, (p)apír vagy (o)lló közül választ, a gép véletlenszerűen.
- Fordulónként kiírja az eredményt, valamint a győzelmek, döntetlenek és vereségek összesített számát.
- A statisztikát a munkakönyvtárban lévő `statisztika.txt` fájlba írja, és minden forduló után visszaolvassa.
- Bármely billentyűre új forduló indul, a `V` kilép.

## Felépítés

| Osztály | Szerep |
| :-- | :-- |
| `com.kpo.Main` | Belépési pont, névbekérés és -ellenőrzés, játékciklus |
| `com.kpo.Jatekter` | A lépések és kimenetelek konstansai |
| `com.kpo.Jatekos` | Emberi játékos, a lépést billentyűzetről olvassa |
| `com.kpo.Ellenfel` | Gépi ellenfél, véletlenszerű lépés |
| `com.kpo.Mechanizmus` | Fordulólogika, statisztika, fájlkezelés |
| `com.kopapirhibakezeles.FelhasznaloiInputHiba` | Saját kivétel hibás bemenetre |

Az osztálydiagram a `doc/Osztalydiagram.pdf` fájlban található.

## Könyvtárszerkezet

```
KoPapirOllo/
├── .idea/                      IntelliJ IDEA projektfájlok
└── <projektmappa>/
    ├── src/                    Java-források
    ├── out/production/         lefordított osztályok (a tárolóban)
    ├── doc/Osztalydiagram.pdf  osztálydiagram
    └── statisztika.txt         minta statisztikafájl
```

## Technológia

- Java, IntelliJ IDEA projekt JDK 1.8 nyelvi szinttel.
- Csak a standard könyvtárat használja.

## Futtatás

Nyissa meg a `KoPapirOllo` mappát IntelliJ IDEA-ban, vagy fordítsa parancssorból:

```sh
cd KoPapirOllo/*_BA_KPO
javac -d out/cli src/com/kpo/*.java src/com/kopapirhibakezeles/*.java
java -cp out/cli com.kpo.Main
```

A források JDK 21-gyel is lefordulnak. A játékot interaktív terminálban futtassa: több `Scanner` objektumot nyit a standard bemenetre, ezért csővezetékes bemenettel nem működik.

## Állapot

Archivált beadandó. Referenciának megőrizve, nem karbantartott.

## Licenc

Licencfájl nincs mellékelve. Minden jog fenntartva.

## Szerző

Bozsik Armand Viktor
