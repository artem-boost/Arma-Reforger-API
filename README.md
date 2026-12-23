## About

This is a backend for Arma Reforger written in GO and using a SQLite database.

## Get started
1. [Download Last Release](https://github.com/artem-boost/Arma-Reforger-api/releases/latest)
2. Create a new folder
3. Extract the archive into a folder
4. Move client files from the [Tools](Tools/Client) folder to the game folder
5. Move server files from the [Tools](Tools/Server) folder to the Dedicated Server folder (optional)
6. Execute program
7. Enjoy the game

## Change API address

The fix reads the API address from `ArmaClientFix.txt`, which must be placed next to the fix. The file contains only the URL:
```
http://127.0.0.1:6122
```
Change this URL in the [client configuration file](Tools/Client/ArmaClientFix.txt) and in the [server configuration file](Tools/Server/ArmaClientFix.txt) if the API runs on a different address.
