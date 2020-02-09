Welcome to the react-nba wiki!

### To run a client in an alternate port
Update the `package.json` file
``` json
"scripts": {
  "start": "PORT=3008 react-scripts start",
  "build": "react-scripts build",
  "test": "react-scripts test",
  "eject": "react-scripts eject"
},
```

### To start the JSON server on an alternate port
```
$ json-server --watch db.json --port 3024
```