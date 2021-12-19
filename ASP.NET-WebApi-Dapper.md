Овде ћете наћи упутства која ће вам помоћи да направите веб-сервис који се повезује са базом података и размењује податке са њом. Компоненте у примеру су:
- ASP.NET WebApi пројекат. Искористите постојећи пројекат који се може [преузети овде](https://github.com/RCT-Mihajlo-Pupin-Pancevo/ASP.NET-2022/tree/web-api).
- SQL Server или Azure SQL база података са табелом коју треба попунити.
- Dapper библиотека за повезивање са базом података. Ово је такозвани .Net пакет који треба инсталирати.

<iframe width="560" height="315" src="https://www.youtube.com/embed/n5vaU3nqx64" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>


Као први корак је потребно направити ASP.NET WebApi пројекат. Овај пројекат се може направити помоћу командне линије следећом наредбом:

```
 dotnet new webapi
```

Ова наредба ће генерисати потребне фајлове у тренутном фолдеру. Пројекат ће бити назван као и фолдер.

Уместо креирања новог WebApi пројекта, можете преузети почетни код [одавде](https://github.com/RCT-Mihajlo-Pupin-Pancevo/ASP.NET-2022/tree/web-api).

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

Потребно је направити базу података са табелом из које ће веб апликација читати податке. У овом примеру се може користити **SQL Server** или **Azure SQL** као база података. Потребно је направити табелу и напунити је подацима.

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

## Упис података у табелу

Наредба `CREATE TABLE` само креира празну табелу. Можете да користите `INSERT` наредбу како бисте напунили ову табелу. Пример кода који пуни ову табелу на **SQL Server** или **Azure SQL** бази података је приказан у листингу:

```
SET IDENTITY_INSERT Product ON
GO

DECLARE @products NVARCHAR(MAX) = 
N'[{"ProductID":15,"Name":"Adjustable Race","Color":"Magenta","Size":"62","Price":100.0000,"Quantity":75},{"ProductID":16,"Name":"Bearing Ball","Color":"Magenta","Size":"62","Price":15.9900,"Quantity":90},{"ProductID":17,"Name":"BB Ball Bearing","Color":"Magenta","Size":"62","Price":28.9900,"Quantity":80},{"ProductID":19,"Name":"Sport-100 Helmet, Red","Color":"Red","Size":"72","Price":41.9900,"Quantity":38},{"ProductID":20,"Name":"Sport-100 Helmet, Black","Color":"Black","Size":"72","Price":31.4900,"Quantity":60},{"ProductID":21,"Name":"Mountain Bike Socks, M","Color":"White","Size":"M","Price":560.9900,"Quantity":30},{"ProductID":22,"Name":"Mountain Bike Socks, L","Color":"White","Size":"L","Price":120.9900,"Quantity":20},{"ProductID":23,"Name":"Long-Sleeve Logo Jersey, XL","Color":"Multi","Size":"XL","Price":44.9900,"Quantity":60},{"ProductID":24,"Name":"Road-650 Black, 52","Color":"Black","Size":"52","Price":704.6900,"Quantity":70},{"ProductID":25,"Name":"Mountain-100 Silver, 38","Color":"Silver","Size":"38","Price":359.9900,"Quantity":45},{"ProductID":26,"Name":"Road-250 Black, 48","Color":"Black","Size":"48","Price":299.0200,"Quantity":25},{"ProductID":27,"Name":"ML Bottom Bracket","Price":101.2400,"Quantity":50},{"ProductID":28,"Name":"HL Bottom Bracket","Price":121.4900,"Quantity":65}]'
INSERT INTO Product (ProductID, Name, Color, Size, Price, Quantity)
SELECT ProductID, Name, Color, Size, Price, Quantity
FROM OPENJSON (@products) WITH(
	ProductID int,
	Name nvarchar(50),
	Color nvarchar(15),
	Size nvarchar(5),
	Price money,
	Quantity int
)
GO

SET IDENTITY_INSERT Product OFF
GO
```
Извршите овај скрипт после наредбе и требало би да добијете табелу са подацима.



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
Потом је потребно направити поље контролера типа `IDbConnection` и поставити га параметром конструктора:

```
        IDbConnection connection = null;

        public ProductController(IDbConnection connection)
        {
            this.connection = connection;
        }
```

Када се заврши конфигурисање, потребно је додати методу контролера која ће преко конекције послати SQL упит ка бази података и којом се дефинише која класа објеката ће бити коришћена за резултате:

```
        [HttpGet]
        public IEnumerable<Product> Get()
        {
            var products = connection.Query<Product>(@"select * from Product");
            return products.AsList();
        }
```
Ова функција враћа производе са задатом бојом када се пошаље захтев на URI *http://localhost:5000/Product/*.
У овом примеру URI потање је **Product** име контролера `ProductController`.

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

Ова функција швраћа производе са задатом бојом када се пошаље захтев на URI *http://localhost:5000/Product/ByColor?color=Silver*

Програмски код којим је имплементиран овај пример можете да нађете на овој [GitHub локацији](https://github.com/RCT-Mihajlo-Pupin-Pancevo/ASP.NET-2022/tree/dapper-sql-web-api). Обратите пажњу да се пример налази на `dapper-sql-web-api` грани. Можете да преузмете овај пример помоћу опције *Download* и промените конекциони стринг у **appsetings.json** фајлу тако да референцира базу са којом желите да повежете веб апликацију.