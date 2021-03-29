



QGas holders can through the cross-chain swap function, 1:1 conversion into ERC20/BEP20 QGas, users can also operate in the reverse direction.

  

# Interface

## hub

- URL:   https://hub-test.qlcchain.online

- API:    https://docs.qlcchain.online/qlc-hub/



as hub use jwt authentication, when call hub interface,  client should put a key-value in request header. key is `authorization`, value is

`xxx`




## contract

- contract address:   
  - call hub `Info/Config`  to get eth/bsc contract address
  - eth contract: 0x1aFFc415416f1D157F4603f37aE1AC9011487111 (rinkeby testnet)
  - bsc contract: 0xF791c6cf47C3650Fb8e65f1Ab0bFaDEfcFD51af5 (testnet)

  
  

## state

get detail swap info from rpc, and swap state is:

- 0:`QGasPledgeInit`             when deposit, qgas locked and erc20/bep20 minted all not done
- 1:`QGasPledgePending`       when deposit, qgas locked done, but erc20/bep20 not minted yet
- 2:`QGasPledgeDone`             when deposit, qgas locked  and erc20/bep20 minted all done
- 3:`QGasWithDrawInit`         when withdraw, erc20/bep20 burned and qgas returned all not done
- 4:`QGasWithDrawPending`   when withdraw, erc20/bep20 burned done, but qgas not returned yet
- 5:`QGasWithDrawDone`         when withdraw, erc20/bep20 burned and qgas returned all done




# Flow Chart

## Deposit

<img src="https://www.planttext.com/api/plantuml/svg/XLHDRzim3BthLn39PGiGkEWnQ88ssReEA30C7R2Z8CkSRSIH78bkcty_IlOSkTaw7sWPZuzy_91lFIb7tQ61xr-Kbvz_F6JRfvtyXAtrDGcggS48BJS31ZjdlOTTfMe3YyNW2KzuxD1e382ZnK88fSawc1LtRPlzL4s3bEqUlyv0UUWyEf7RpXJAdM3sqENCTy_e8bfrkT2M2PfgQppCZesE0B-d05ALvRu7-Hnpri-AC6Q0-JUdJ8bYlOR6wZqSI_PRhqK0bvjWLz0wR9L3oKOT_8UFOa1Pn0fA9DasM9GeFPf2vY4C-unfs0lcZtLPqRRfKF3dSiCgLw0TCZvbHRJFUdEZhI77SHANpMQYpDUbaVJAn4HHwwn6xwSnOyQ_8f6ZAzJxFjA5G8SlofqbCZIG4eMf3siy1puh_BSCKM3QBH66SQWD0JfzVPNbs5vV0TazclDanjxR5uDEXZJ_QtfIw3Z9gT2t0uZY2qMAIxeGsUlWbLe1QDvT-QSPeQBHbN6Otzzl-H5y7WYXEXahOYj392Ob2UAYfYFj5unUmohGEuKc1V5LgN-T98TA-X-HhYtYuX7R83RDn3VKdKOetRM1rTLJgV6UNZJdbZUM_nY_0G00">



client:

step1:  lock qgas token

1. call `/qgasswap/getPledgeSendBlock`  to get contract send block. 
   - params:
     - `fromAddress` : user's qgas address to pledge qgas token
     - `amount` : qgas amount to pledge
     - `tokenMintedToAddress`:  erc20/bep20 address to receiver minted qgas on eth/bsc chain
     - `chainType`: ` eth` or `bsc`
   - returns:
     - `hash`: block hash, use this to sign
     - `root`: block root, use this to calculate work 

2. client sign and calculate work by `getPledgeSendBlock` return values

3. call `qgasswap/processBlock` to process block on qlc chain



step2: mint erc20/bsc20  token：

1. client call hub `qgasswap/swapInfoByTxHash` by qlc hash regularly, wait state to `QGasPledgePending`
2. client call hub `qgasswap/getOwnerSign` to get hub's signature
3. client call eth/bsc contract `mint` to mint erc20/bep20  token
4. client call hub `/qgasswap/pledgeEthTxSent`  

step3: update ui

1. client call hub `qgasswap/swapInfoByTxHash` by neo transaction hash regularly,  if state is QGasPledgeDone, represents the whole process successfully



## Withdraw 

<img src="https://www.planttext.com/api/plantuml/svg/VLF1Rjim3BthAuZaiWK8NFGOD4ONDra711YA3kXHa6NMDkfA3YKtwz-FKfn5Nelf8CX-91_VetJhl28_l7Qm_NKl7_Q5lCFUkjOBt_eEuU6xSikSiMppM411rZae6jKQM2oUMjzKf8xmY8S1ZSQ0a5yiX53QMu9PzQtlioVLTUYpOlzZ1ih1u914QGTJANg7sVrGSZwz8KMq6KgXBITetrhZOCOjHU3GwIc0libAfoF8vyZPlYcFaG7cFqcP6iLw3UL01f3qzLLMOdzz1Tw-e87rMeJ8PHxs5VI4lIAKCL3oKRswBr_742POWMOXKblZYQaOkZ0o333VRdUyGF3Nc16OPQWmLet4d5dX93MfnFfXlc_hnc-w0KKQ6OrZV9dpjW9sh7r-bvml_M-kUK66lk9uoPFr6Dfa2mXzCE5Girci-tEhJb9ZYHgzF8xZbOH7HPKiEwjVn8c7fy5-40QUioFIeHcZcFKl1OV2VBVRy19y7WdWvkQJl3nFPBYsDYTfYGdX6YGjz6GrEZUb_k1HBF8VWpv8IXMV2vvkIT9s6iIDftVfqdhYwRdNITM9YZFoxz3J7-61Y5kMos_s3m00">



client:

step1: burn erc20 token

1. client call eth/bsc contract ` burn` to burn erc20/bep20 token.
2. then, client call hub `qgasswap/withdrawEthTxSent`
   - params:
     - `hash`:  eth/bsc transaction hash
     - `chainType`: ` eth` or `bsc`

step2: return qgas

1. client call hub `qgasswap/swapInfoByTxHash` by eth/bsc hash regularly, wait state to `QGasWithDrawPending`
2. call` /qgasswap/getWithdrawRewardBlock` to get contract reward block. 
3. client sign and calculate work by `getWithdrawRewardBlock` return values
4. call `qgasswap/processBlock` to process block on qlc chain

step3: update ui

1. client call hub `SwapInfoByTxHash` by eth transaction hash regularly. if state is QGasWithdrawDone , represents the whole process successfully