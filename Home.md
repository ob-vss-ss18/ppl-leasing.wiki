Welcome to the ppl-leasing wiki!

# Datenbankschema

<!-- Schema funktioniert so nicht. Klare Rollenverteilung wird benötigt -->

    CREATE TABLE Leasing (
        Leasing_ID SERIAL PRIMARY KEY,
        Datum TIMESTAMP,
        Kunden_ID INT NOT NULL,
        Testwert BOOLEAN NOT NULL,
        Versicherung BOOLEAN NOT NULL,
        Serviceflat BOOLEAN NOT NULL,
        Rabatt INT NOT NULL
    );
    CREATE TABLE Leased_Products (
        Leasing_ID INT references Leasing(Leasing_ID),
        Product_ID INT NOT NULL,
        PRIMARY KEY (Leasing_ID, Product_ID)
    );

[Aktueller Tabelleninhalt (Leasing)](https://dataclips.heroku.com/hjqdzkjgmvirqancsanqrejeailq-Leasing)

[Aktueller Tabelleninhalt (Leased_Products)](https://dataclips.heroku.com/buvtprmtctvfpsjdveeflqkfnwuj-Leased_Products)

| Leasing_ID | Datum | Kunden_ID | Testwert | Versicherung | Serviceflat | Rabatt
|-|-|-|-|-|-|-|
| 1 | 2018-06-12 | 1 | True | False | False | 20 |
| 2 | 2018-06-12 | 2 | False | True | False | 40 |


| Leasing_ID | Product_ID |
|-|-|
| 1 | 1 |
| 2 | 2 |
| 2 | 3 |
