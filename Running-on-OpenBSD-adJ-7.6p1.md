 npx @celo/celo-composer@latest create

worked


But after
yarn dev dosnt exist

yarn react-app:dev

produced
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