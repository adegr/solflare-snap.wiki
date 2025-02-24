Welcome to the solflare-snap wiki!
ethereum.request({
  method: 'wallet_invokeSnap',
  params: {
    snapId: 'npm:@solflare-wallet/solana-snap',
    request: {
      method: 'signTransaction',
      params: {
        derivationPath: [`0'`, `0'`],
        message: '...'
      }
   }
  }
});