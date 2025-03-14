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