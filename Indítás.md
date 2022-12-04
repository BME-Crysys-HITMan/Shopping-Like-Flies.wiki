# Natív komponens

Itt van róla információ: [Build.md](https://github.com/BME-Crysys-HITMan/ShoppingLikeFiles-NativeComponent/blob/main/docs/Build.md).

# Frontend

[WebApp](https://github.com/BME-Crysys-HITMan/Shopping-Like-Flies/tree/main/ShoppingLikeFiles-WebApp) mappól cmd-t nytiva:
- `npm install`
- `npm run build:sdk`
- `ng serve`

# Backend

Szükséges egy telepített MSSQL adatbázis.
Szükséges telepítet dotnet.
A `ConnectionString`-ek az `appsettings.Development.json` file-ban található.

Az [Api](https://github.com/BME-Crysys-HITMan/Shopping-Like-Flies/tree/main/ShoppingLikeFlies) mappól cmd-t nytiva:
- `dotnet run .`