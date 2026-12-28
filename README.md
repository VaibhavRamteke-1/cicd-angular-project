# CicdAngularProject

1) Install Node.js on Jenkins

    #sudo apt update
    
    #sudo apt install -y curl git ca-certificates
    
    #curl -fsSL https://deb.nodesource.com/setup_24.x | sudo -E bash -
    
    #sudo apt install -y nodejs
   
  Verify:
    
    #node -v
    
    #npm -v
    
    #git --version

Note: Check the package.json file for the Angular version and accordingly install the Node.js version.

2) You do not need to install the dependencies below manually because package.json will be installed automatically when we run the pipeline.

     Package							Installation
    Angular CLI						npm ci
    Angular Core					npm ci
    TypeScript						npm ci
    RxJS							    npm ci
    Angular Build					npm ci
    Vitest							  npm ci
    Express						  	npm ci

3) Install dependencies:

     #npm ci

4) Testing:

    #npm test -- --watch=false
    
5)  Build the application:

    #npm run build

 6. Start the Angular application:

    #node dist/server/server.mjs

Note: To access the application from the browser, we need to allow in the angular.json file in the section below.

"security": {
  "allowedHosts": [
  "localhost"
]
},

7) To access the application from browser:

    #http://localhost:4000
