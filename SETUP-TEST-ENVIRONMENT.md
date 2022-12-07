# Setup Test Environment

### 1. Install node and npm

### 2. Install json-server npm dependency (use sudo if needed):
> `npm i -g json-server`

### 3. Download the following files
> [testData.zip](https://github.com/StarWarsProject/StarWars-Android/files/10179282/testData.zip)

### 4. Open a terminal and navigate to testData folder and write:
> `json-server --watch db.json --routes routes.json`

If you are using an Android Emulator change the base URL for:
> `http://10.0.2.2:3000/`