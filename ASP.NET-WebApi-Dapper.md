Овде ћете наћи упутства која ће вам помоћи да направите веб-сервис који се повезује са базом података и размењује податке са њом. Компоненте у примеру су:
- ASP.NET WebApi пројекат
- SQL Server или Azure SQL база података
- Dapper библиотека за повезивање са базом података

Као први корак је потребно направити ASP.NET WebApi пројекат. Овај пројекат се може направити помоћу командне линије следећом наредбом:

```
 dotnet new webapi
```

Ова наредба ће генерисати потребне фајлове у тренутном фолдеру. Пројекат ће бити назван као и фолдер.

# Пакети

Пакети су библиотеке које омогућавају да се уради нешто што није могуће у Ц# језику. За повезивање са базом података се користе следећи пакети:
- **Microsoft.Data.SqlClient** је пакет који омогућава да се успостави конекција са базом података (SQL Сerver, Azure SQL) и изврше упити.
- **Dapper** је пакет који омогућава да се учитају подаци из базе података и претворе у C# објекте. 

Ови пакети се могу инсталирати тако што се унесу следеће наредбе у командној линији оперативног система:

```
dotnet add package Dapper
dotnet add package Microsoft.Data.SqlClient
```
Када се изврше ове наредбе у командној линији у фолдеру у коме је генерисан пројекат, пројекат се може повезати са базом података.

# База података

## Табела

Потребна је база података у којој ће бити табеле које садрже редове које ће вратити веб сервис.
Табела са колонама се може направити помоћу следеће SQL наредбе:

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

Ова наредба креира **празну** табелу производа која има дате колоне и у коју треба уписати податке (редове).

# Пројекат

Пројекат који је генерисан треба променити тако да садржи ког којим се дохватају подаци из базе података и враћају као резултат.

## Објекти за пренос података

Потребно је направити класу која описује објекте који ће бити коришћени како би се подаци из редова табела учитавали у апликацију. Пример овакве класе је:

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
Објекти ове класе морају да имају поља (`ProductID`, `Name`, `Color`) која одговарају колонама истоимене табеле у бази података.
Свако поље мора да има `{ get; set; }` пар.

## Конекција

Потребно је негде уписати информације које ће омогућити њеб-апи сервису да се повеже са базом података. Ове информације се називају конекциони стринг и обично се уписују у фајл:

**appsettings.json**
```
"ConnectionStrings": {
    "ProductCatalog": "Server={{server name}},1433;Initial Catalog={database name}};User ID={{username}};Password={{password}};Encrypt=True;TrustServerCertificate=False;Connection Timeout=30;Persist Security Info=False;"
  }
```
Подаци о имену сервера, бази података, корисничком имену и лозинци би требало да се унесу у овај конекциони стринг. Обратите пажњу на путању **ConnectionStrings>ProdutCatalog** која ће бити битна касније када се иницијализује конекција.

## Startup

Класа Startup је место где се чита конекциони стринг и конфигурише конекција коју ће користити остатак кода. Потребно је додати следеће инструкције на почетку овог фајла како би се референцирале потребне библиотеке:

```
using Microsoft.Data.SqlClient;
using Microsoft.Extensions.Configuration;
```

Потом се у тело класе поставља следећи код:

```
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
Објектом `Configuration` се читају вредности из конфигурационог фајла **appsettings.json**. У овом случају се чита вредност конекционог стринга који је уписан на путањи **ConnectionStrings>ProdutCatalog**. Потом се креира нова транзијентна конекција за тај конекциони стринг која ће бити послата сервисима. 

## Контролер

Контролер је класа која садржи методе које ће бити позване преко URI адресе, које ће прочитати податке из базе података и вратити их као резултат форматиран као JSON текст. Контролер је класа са суфиксом `Controller` (у овом случају `ProductController`) која ће вратити одговор на све захтеве који почињу следећим са *http://localhost/Product/...*.

Прво је потребно додати **System.Data** и **Dapper** референце у **using** део фајла **ProductController.cs**:

```
using System.Data;
using Dapper;
```
Потом је потребно направити поље контролера типа `ИДбЦоннецтион` и поставити га параметром конструктора:

```
        IDbConnection connection = null;

        public ProductController(IDbConnection connection)
        {
            this.connection = connection;
        }
```

Када се заврши конфигурисање, потребно је додати методу контролера која ће преко конекције послати SQL упит бази и којом се дефинише која класа објеката ће бити коришћена за резултате:

```
        [HttpGet]
        public IEnumerable<Product> Get()
        {
            var products = connection.Query<Product>(@"select * from Product");
            return products.AsList();
        }
```
Ова функција враћа производе са задатом бојом када се пошаље захтев на URI *http://localhost:5000/Product/*.
У овом примеру је **Product** име контролера `ProductController`.

> Битно је да се поља класе `Product` подударају са именима табеле `Product` како би се колоне исправно мапирале на истоимена поља објеката класе.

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

Ова функција враћа производе са задатом бојом када се пошаље захтев на URI *http://localhost:5000/Product/ByColor?color=Silver*
