## Prerequisites
### required
You should have these installed before anything else
- [Deno](https://deno.land/#installation)
- [Node](https://nodejs.org/en/download/)
- [Yarn](https://classic.yarnpkg.com/en/docs/install/)
- [Typescript](https://www.typescriptlang.org/download)
### optional
You don't need it to run or to develop the project
- [Git](https://git-scm.com/downloads) (if you want to contribute to this repository)
- [MySQL](https://dev.mysql.com/downloads/) (only used in the rank system)

## Setup
- Clone (or download) the project
`git clone https://github.com/tiny-devs/tiny-dungeon-online.git`
- On the terminal, go to the root folder, then go to _"client"_  
(_"tiny-dungeon-online/client"_) and run
`yarn install`

## Running
If you're using VS Code, also install the [Deno Extension](https://github.com/denoland/vscode_deno)  
Since the server is Deno based (Typescript default) and client uses webpack bundling, you'll need two workspaces.  
I personally open 2 VS Code windows, one of them I open the root folder (for server development), on the other I open the _"client"_ folder (for client development), like so:

![workspace](https://user-images.githubusercontent.com/31022286/96666342-4bbbff80-132d-11eb-8975-a5a15add2137.gif)
![image](https://user-images.githubusercontent.com/31022286/96666562-c4bb5700-132d-11eb-98f9-b0026ea3491c.png)

On the **client** run  
`yarn start`  
this will update the file _tiny-dungeon-online/client/public/**bundle.js**_ each time a file is edited and saved

On the **server** run  
`deno run --allow-net --allow-read --allow-env main.ts`  
then you should be able to access _localhost:3000_ on your browser!

Each new save on the client requires a reload on the page, in order for the Deno server to serve you the updated _bundle.js_ file
Each new save or modification on the server, requires a full stop and rerun the command _"deno run ..."_.

## That's it!
After these steps you should be ready to code for the project.  
But if you wanna know more in depth details of how to contribute, keep reading this wiki!

## Next steps
Now that you can run the project, how about an overview on [how it all works](https://github.com/tiny-devs/tiny-dungeon-online/wiki/How-it-works)?