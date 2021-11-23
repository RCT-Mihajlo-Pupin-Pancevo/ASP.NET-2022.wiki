# ASP.NET WebApi Dapper

Ovde ćete naći uputstva koja će vam pomoći da napravite veb-servis koji se povezuje sa bazom podataka razmenjujepodatke sa njom.
- ASP.NET Core WebApi projekat
- SQL Server ili Azure SQL baza podataka
- Dapper biblioteka za povezivanje sa bazom podataka

Kao prvi korak je potrebno napraviti WebApi projekat. Ovaj projekat se može napraviti pomoću komandne linije sledećom naredbom:
```
 dotnet new webapi
```

Ova naredba će generisati potrebne fajlove u trenutnom folderu. Projekat će biti nazvan kao i folder.

# Paketi

Paketi su biblioteke koje omogućavaju da se uradi nešto što nije moguće u standardnom C# jeziku. Za povezivanje sa bazom podataka se koriste sledeći paketi:
- **Microsoft.Data.SqlClient** je paket koji omogućava da se uspostavi konekcija sa bazom podataka (SQL Server, Azure SQL) i izvrše upiti.
- **Dapper** je paket koji omogućava da se učitaju podaci iz baze podataka i pretvore u C# objekte. 

Ovi paketi se mogu instalirati tako što se unesu sledeće naredbe u komandnoj liniji operativnog sistema:

```
dotnet add package Dapper
dotnet add package Microsoft.Data.SqlClient
```
Kada se izvrše ove naredbe u komandnoj liniji u folderu u kome je generisan projekat, projekat se može povezati sa bazom podataka.

# Baza podataka

## Tabela

Potrebna je baza podataka u kojoj će biti tabele koje sadrže redove koje će vratiti veb servis.
Tabela sa kolonama se može napraviti pomoću sledeće SQL naredbe:

```
CREATE TABLE Product (
	ProductID int IDENTITY PRIMARY KEY,
	Name nvarchar(50) NOT NULL,
	Color nvarchar(15) NULL,
	Size nvarchar(5) NULL,
	Price money NOT NULL,
	Quantity int NULL
)
GO
```
Ova naredba kreira **praznu** tabelu proizvoda koja ima date kolone i u koju treba upisati podatke (redove).

# Projekat

## Objekti za prenos podataka

Potrebno je napraviti klasu koja opisuje objekte koji će biti korišćeni kako bi se podaci iz redova tabela učitavali u aplikaciju. Primer ovakve klase je:

```
    public class Product
    {
        public int ProductID { get; set; }
        public string Name { get; set; }
        public string Color { get; set; }
        public string Size { get; set; }
        public double Price { get; set; }
        public int Quantity { get; set; }
    }
```

Objekti ove klase moraju da imaju polja (`ProductID`, `Name`, `Color`) koja odgovaraju kolonama istoimene tabele u bazi podataka.
Svako polje mora da ima { get; set; } par.

## Konekcija

Potrebno je negde upisati informacije koje će omogućiti web-api servisu da se poveže sa bazom podataka. Ove informacije se nazivaju konekcioni string i obično se upisuju u fajl:

**appsettings.json**
```
"ConnectionStrings": {
    "ProductCatalog": "Server={{server name}},1433;Initial Catalog={database name}};User ID={{username}};Password={{password}};Encrypt=True;TrustServerCertificate=False;Connection Timeout=30;Persist Security Info=False;"
  }
```
Podaci o imenu servera, bazi podataka, korisničkom imenu i lozinci bi trebalo da se unesu u ovaj konekcioni string.

## Startup

```
using Microsoft.Data.SqlClient;
using Microsoft.Extensions.Configuration;

//.................................................

        public Startup(IConfiguration configuration)
        {
            Configuration = configuration;
        }

        public IConfiguration Configuration { get; }

        public void ConfigureServices(IServiceCollection services)
        {
            string ConnString = Configuration["ConnectionStrings:ProductCatalog"];
            services.AddTransient<IDbConnection>(_ => new SqlConnection(ConnString));

            // Posle ovoga se mogu dodati ostale naredbe za konfigurisanje aplikacije
            
            services.AddControllers();
        }
```

## Kontroler

Kontroler je klasa koja sadrži metode koje će biti pozvane preko URI adrese, koje će pročtati podatke iz baze podataka i vratiti ih kao rezultat formatiran kao JSON tekst.

Prvo je potrebno dodati **System.Data** i **Dapper** reference u **using** deo:
```
using System.Data;
using Dapper;
```

Potom je potrebno napraviti polje kontrolera tipa `IDbConnection` i postaviti ga parametrom konstruktora:
```
        IDbConnection connection = null;

        public ProductController(IDbConnection connection)
        {
            this.connection = connection;
        }
```

Kada se završi konfigurisanje, potrebno je dodatimetodu kontrolera koja će preko konekcije poslati SQL upit bazi i kojom se definiše koja klasa objekata će biti korišćena za rezultate:

```
        [HttpGet]
        public IEnumerable<Product> Get()
        {
            var products = connection.Query<Product>(@"select * from Product");
            return products.AsList();
        }
```
Ova funkcija vraća proizvode sa zadatom bojom kada se pošalje zahtev na URI *http://localhost:5000/Product/*
U ovom primeru je **Product** ime kontrolera `ProductController`.

> Bitno je da se polja klase `Product` podudaraju sa imenima tabele `Product` kako bi se kolone ispravno mapirale na istoimena polja objekata klase.

Поред методе која враћа све производе из базе, могу се додати и додатне методе којима се враћа листа производа по боји, типу, идентификатору, и слично.
Пример методе која враћа све производе по задатој боји је приказана у следећем примеру:

```
        [HttpGet("ByColor")]
        public IEnumerable<Product> GetProductsByColor(string color)
        {
            var sql = "SELECT * FROM Product WHERE Color = @Color";
            var products = connection.Query<Product>(sql, new { Color = color} );
            return products.AsList();
        }
```

Ova funkcija vraća proizvode sa zadatom bojom kada se pošalje zahtev na URI *http://localhost:5000/Product/ByColor?color=Silver*
