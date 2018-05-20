# Troubleshooting

## Error: `SQLITE_BUSY: database is locked`
The reason is to save and read data from the database at the same time. The construction of SQLite does not allow other connections during the writing to DB. To prevent this, use two different DB files, one for import (write), the other for Backtest (read). Note: enabled candleWriter in paperTrader or trader mode also saves data in the database and error can occurs. The database used for instance can be defined in the Gekko or BacktestTool configuration file by changing the `dataDirectory` or `version` value in `config.sqlite`.
```
Example: 
config.sqlite = {
  path: 'plugins/sqlite',
  dataDirectory: 'DUPA',
  version: 6.9,
  dependencies: []
}
```
For Binance exchange instance will use database file: `gekko/DUPA/binance_6.9.db`