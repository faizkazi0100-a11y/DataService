# ADO.NET Data Service with Caching

## Run
1. Run `Database/schema.sql` in SQL Server / LocalDB.
2. Adjust `ConnectionStrings:Default` in `appsettings.json`.
3. `dotnet run`, then open `/swagger`.

## Where each requirement lives
| Requirement | File |
|---|---|
| Connected CRUD, parameterized | `Data/ProductRepository.cs` |
| SqlDataAdapter + DataSet | `Data/CatalogReportRepository.cs` |
| Multi-table transaction | `Data/OrderRepository.cs` |
| REST endpoints (JSON) | `Controllers/*.cs` |
| Memory cache, configurable TTL | `Services/CatalogService.cs`, `appsettings.json` (`Cache`) |

## Endpoints
- `GET/POST /api/products`, `GET/PUT/DELETE /api/products/{id}`
- `GET /api/catalog/summary` (DataSet, cached)
- `POST /api/orders` (transaction; 409 if stock is insufficient)

## Design notes
- Cache-aside with absolute expiration; every write invalidates affected keys.
- Orders use an atomic `UPDATE ... WHERE Stock >= @qty` so concurrent orders cannot oversell.
- No string concatenation of user input into SQL; every value is a typed `SqlParameter`.
