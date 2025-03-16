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


Following better the instructions:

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

We tried to move We find that getDefaultConfig() must be called from client with this error message:


I transformed the RainboKit application from Next 12 to Next 13 and after I began to convert it to the celo-composer app by rename directory and adding files and testing after each smal change.



