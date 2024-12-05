### Install Node using Node Version Manager
1. Run the following command to download and install Node Version Manager (NVM):
```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.3/install.sh | bash
```
This installs the NVM script to your user account.

2. Source your `.bashrc` file to activate NVM:

```bash
source ~/.bashrc
```

3. Check available Node versions:

```bash
nvm list-remote
```

4. Choose Node v18+ and install it:

```bash
nvm install v18.18.1
```

5. Verify the installed Node version:
```bash
node -v
```
or
```bash
nvm list
```

### Install prerequisite Linux packages
1. Install Git:
```bash
sudo apt -y install git
```

2. Clone the repository:

```bash
git clone git@github.com:ArtimusMaximus/nodeunifireact.git
```

### Install Node frontend prerequisites
1. Navigate to the project directory

```bash
cd NUA
```

2. Install frontend Node prerequisites:
```bash
npm install
```

### Install Node server prerequisites
1. Navigate to the server directory:
```bash
cd server
```

2. Install server Node prerequisites:
```bash
npm install
```

### Initiate Prisma DB
1. Run the following command from inside `server` directory:
```bash
npm run db
```

### Build NUA frontend
1. Navigate back to the main project directory:
```bash
cd ../
```
2. Build the NUA frontend:
```bash
npm run build
```

### Optional - Set the port number
If you want to change the default port (4323):
1. Open `<repo>/server/globalSettings.js`:


Now change the `4323` string to your desired port number:

```js
const customPORT = 5000;


module.exports = customPORT;
```

## Start NUA Software
To start NUA, follow these steps:

1. Navigate to the `nodeunifireact/server` directory:
```bash
cd server
```

2. Run the following command to start NUA:
```bash
npm run start
```
This will initiate the NUA software. Make sure to check the console for any logs or messages to ensure that NUA has started successfully.

## How do I run this in the background/autostart?
[Check out this pm2 documentation](https://pm2.keymetrics.io/docs/usage/quick-start/)