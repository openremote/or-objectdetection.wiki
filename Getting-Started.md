# Overview
The project is structured in two parts: 
* Frontend which is made in React. 
* Backend which is made in Python with the Flask framework.

## Frontend Installation:
1. Pull the last version from the repo (make sure you have installed git), execute the following command to pull the repository:
`git clone https://github.com/openremote/or-objectdetection.git`.
2. Open the repository in an editor (VS Code), then open a terminal.
3. In the editor make sure you are in the correct folder which is: `or-objectdetection/config-fe` you can do it with the command `cd config-fe`.
4. To install the packages which are required in the config-fe folder use: `npm install`.
5. When everything is installed you can start the application with the following command: `npm start`.

If you want to use dummy data you can access it with the following commands:
1. Make sure you are in the root folder which is `or-objectdetection`.
2. Make also sure you have installed Docker. [https://www.docker.com/products/docker-desktop](Docker Download).
3. Open the terminal in VS Code and type the following command: `docker-compose build`
4. Then execute the following command to activate the backend container: `docker-compose up backend`
5. If you refresh the page you can now see dummy data in the homescreen.

