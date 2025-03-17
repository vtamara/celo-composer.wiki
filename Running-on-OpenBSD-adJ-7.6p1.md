`npx @celo/celo-composer@latest create`

worked without choosing template


But after
`yarn dev` as the instructions show, doesnt exist

`yarn react-app:dev` produced
```
 ⚠ Trying to load next-swc for unsupported platforms openbsd/x64                
   Downloading swc package @next/swc-wasm-nodejs... to /home/vtamara/.cache/next-swc                                                                            
 ✓ Ready in 5.8s           
 ○ Compiling / ...         
 ⨯ ../../node_modules/@wagmi/connectors/dist/esm/coinbaseWallet.js              
Attempted import error: 'createConnector' is not exported from '@wagmi/core' (imported as 'createConnector').                                                   
                                        
Import trace for requested module:   
../../node_modules/@wagmi/connectors/dist/esm/coinbaseWallet.js                 
../../node_modules/@wagmi/connectors/dist/esm/exports/index.js                  
../../node_modules/@rainbow-me/rainbowkit/node_modules/wagmi/dist/esm/exports/connectors.js                                                                     
../../node_modules/@rainbow-me/rainbowkit/dist/index.js                         
./providers/AppProvider.tsx
Done in 73.94s.                     
```


npx @celo/celo-composer@latest create

choosing as template miniPay worked but

```
 % yarn react-app:dev
yarn run v1.22.22
$ yarn workspace @celo-composer-minipay-template/react-app dev
error Unknown workspace "@celo-composer-minipay-template/react-app".
info Visit https://yarnpkg.com/en/docs/cli/workspace for documentation about this command.
error Command failed with exit code 1.
info Visit https://yarnpkg.com/en/docs/cli/run for documentation about this command.
```


Following better the instructions with default answers:


npx @celo/celo-composer@latest create

![image](https://github.com/user-attachments/assets/fb803a25-22c5-4927-a249-08002f1ef6b2)

```
cd packages/react-app
yarn install
yarn dev
```

starts but trying to browse to localhost:3000 will start compilation and present an error:
```sh
% yarn react-app:dev                                                                                                                       
yarn run v1.22.22                                                                                                                                               
$ yarn workspace @cwcc-notemplate/react-app dev                                                                                                                 
$ next dev                                                                                                                                                      
   ▲ Next.js 15.2.2                                                                                                                                             
   - Local:        http://localhost:3000                                                                                                                        
   - Network:      http://192.168.0.43:3000                                                                                                                     
   - Environments: .env                                                                                                                                         
                                                                                                                                                                
 ✓ Starting...                                                                                                                                                  
 ⚠ Trying to load next-swc for unsupported platforms openbsd/x64                                                                                                
   Downloading swc package @next/swc-wasm-nodejs... to /home/vtamara/.cache/next-swc                                                                            
 ✓ Ready in 4.9s                        
                                        

 ○ Compiling / ...                      
 ⨯ ../../node_modules/@wagmi/connectors/dist/esm/coinbaseWallet.js
Attempted import error: 'createConnector' is not exported from '@wagmi/core' (imported as 'createConnector').

Import trace for requested module:
../../node_modules/@wagmi/connectors/dist/esm/coinbaseWallet.js
../../node_modules/@wagmi/connectors/dist/esm/exports/index.js
../../node_modules/@rainbow-me/rainbowkit/node_modules/wagmi/dist/esm/exports/connectors.js                                                                     
../../node_modules/@rainbow-me/rainbowkit/dist/index.js                                                                                                         
./providers/AppProvider.tsx                                                                                                                                     
<w> [webpack.cache.PackFileCacheStrategy] Caching failed for pack: RangeError: Array buffer allocation failed                                                   
Done in 1173.53s.         
```

Updating `wagmi` and `@wagmi/connector` helps but after browsing localhost:3000 also fails

On linux on browser screen:

![image](https://github.com/user-attachments/assets/371c10a8-47f7-44d9-bd1a-5fe3b5539b06)


On adJ on terminal with:
```sh
% y dev               
yarn run v1.22.22                                                                                                                                               
$ next dev                                                                                                                                                      
   ▲ Next.js 15.2.2                                                             
   - Local:        http://localhost:3000                          
   - Network:      http://192.168.0.33:3000
   - Environments: .env

 ✓ Starting...
 ⚠ Trying to load next-swc for unsupported platforms openbsd/x64
 ✓ Ready in 2.6s
 ○ Compiling / ...
<w> [webpack.cache.PackFileCacheStrategy] Caching failed for pack: RangeError: Array buffer allocation failed


#
# Fatal error in , line 0
# Fatal process out of memory: Zone
#
#
```
But running first with `ulimit -d 127000000` will produce the same result of Linux.


Starting new wagmi project following the instructions of https://wagmi.sh/react/getting-started doesn't advance much on OpenBSD:

```
✓ Starting...
 ⚠ Trying to load next-swc for unsupported platforms openbsd/x64
 ⨯ Failed to load SWC binary for openbsd/x64, see more info here: https://nextjs.org/docs/messages/failed-loading-swc
```

on Linux starts and browsing localhost:3000

![image](https://github.com/user-attachments/assets/0205cd3a-b2ad-493a-b5e0-b99d7ef9b57e)


CollectWallet didn't work.


On adJ new project worked with newer next: y remove next; y add next


Opera ejemplo de ranbowkit


Se usa para guiar actualizacion:

yarn remove x; yarn add x
* @rainbow-me/rainbowkit
* next
* react react-dom
* viem
*  @types/react @types/react-dom

The file .. was modified analyzing the operation of the rainbow example.


next.js describes itself as a react framework

wagmi are react hooks to work with ethereum based blockchains

rainbowkit are visual components (for react and vue) to work with ethereum wallets.

WE tried by following upgrade instructions of https://www.rainbowkit.com/docs/migration-guide


Part of the problem is that RainbowKit generates an example program that uses Next 12, and the celo-composer uses Next 13.  The change between one and the other is migration from pages (client generated) to app (server generated) as described at: https://nextjs.org/docs/app/building-your-application/upgrading/app-router-migration#step-3-migrating-nexthead

We try to convert the rainbow example from 12 to 13 using that guide.

After we began to add functionality of celo-composer to that working example by renaming directories and adding files and testing after each smal change.

Finally we compared with the celo-composer application and applied the necessary changes.

----

next 15.2.2

```
 % npx create-next-app@latest                                                                                           16:44:23 [193/204]
Need to install the following packages:                                                                                                                         
create-next-app@15.2.2                                                                                                                                          
Ok to proceed? (y) y                                                           

✔ What is your project named? … n15     
✔ Would you like to use TypeScript? … No / Yes                                  
✔ Would you like to use ESLint? … No / Yes                                      
✔ Would you like to use Tailwind CSS? … No / Yes                                
✔ Would you like your code inside a `src/` directory? … No / Yes
✔ Would you like to use App Router? (recommended) … No / Yes
✔ Would you like to use Turbopack for `next dev`? … No / Yes
✔ Would you like to customize the import alias (`@/*` by default)? … No / Yes
Creating a new Next.js app in /home/vtamara/comp/js/n15.
...
y
...
y dev
...
[Error: `turbo.createProject` is not supported by the wasm bindings.]
```

Without turbo...
```
 ⨯ app/layout.tsx                                                                                                                                               
An error occurred in `next/font`.                                                                                                                               
                                                                                                                                                                
Error: Unsupported OS: openbsd, architecture: x64                                                                                                               
    at Object.<anonymous> (/home/vtamara/comp/js/n15-ntp/node_modules/@tailwindcss/oxide/index.js:303:11)

```

Problem with tailwindcss

Without turbopack and withouth tailwindcss works!

Followed https://www.rainbowkit.com/docs/installation to add Rainbowkit:

npm install @rainbow-me/rainbowkit wagmi viem@2.x @tanstack/react-query


```

```


At selah works but not at desarrollo2.  I see difference in node version:
20.18.2
20.17.0

Updating desarrollo2


If useAccount is used in the same file where WagmiProvider is used it produces the error:
```
`useConfig` must be used within `WagmiProvider`.
```
That is why it is necessary to use a differente file, in our case home-page.tsx with useConfig while WagmiProvide is used in page.tsx.

Finally we noted other problem with workspaces and next+wagmi+rainbowkit.   If we move the react-app directory outside and run yarn install; yarn dev it works but inside packages/react-app as workspace will fail with:

WagmiProviderNotFoundError: `useConfig` must be used within `WagmiProvider`.

![image](https://github.com/user-attachments/assets/b7efb11d-b2ed-4463-a1be-9ca848627e07)


A bug should be filed somewhere meanwhile we disable workspaces.

To find where is the problem with workspaces I begin to inject other applications that replace react-app.

A minimal next application is created with: `px create-next-app@latest`  without Turbopack neither tailwindcss.  It is tested in a separate  directory and it works. We move it to replac packages/react-app in a project created with celo-composer and remove node-modules and .next.  Then run `yarn install`  form packages/react-app and then yarn dev. and it works.

So is an specific problem of the combination 

We try just with wagmi with:

npx create-wagmi@latest --template next

It creates a project that uses next 14 that doesnt support OpenBSD, but at least uses app, we udpated to  next 15 with yarn add next@latest

Difficulties:

* Rainbowkit creates new project with next 12 and its directory structure is for that version
* Wagmi crates new projets with next 14 that will not work right away with next 15

We propose the problem in wagmi, using the project:  

------

The branch cc2.0.2 is the default generated with `npx @celo/celo-composer@latest create` and default answers

![image](https://github.com/user-attachments/assets/fb803a25-22c5-4927-a249-08002f1ef6b2)

It is a minimal project with workspaces with the workspace packages/react-app being a a minimal application that uses: next 15, react 18, wagmi 2.12 and Rainbowkit 2.2.  However it doesn't work because:
* It uses old connectors of wagmi and rainbowkit
* Its structure as next>13 project (with routes in the directory `app` has issues with wagmi because `useAccount` has to be used in a separate fil than `WagmiProvider` ---otherwise it produces the error `useConfig must be used within WagmiProvider`.
* There are problems between wagmi and workspaces

The branch worksisolated improves corrected the problems of connectors and structure (we did it by moving packages/react as an independente project and reading the migration guides of wagmi, rainbowkit and next) but will fail with workspaces. We reported prolbem with this one compared to main.

The branch `main` solves temporarely the final problem with workspaces by disabling them.

The branch worksisolated 

mkdir ccfix-r-isolated
cd ccfix-r-isolated 
cp -rf ../ccfix/packages/react-app/* .

We took as an independent project pakcages/react-app and updated the structure better for next > 13, react 19, wagmi 

----

The main repository creates the create script with yarn build in dist/commands/create.js

