

Nep5 QLC holders can through the cross-chain swap function, 1:1 conversion into ERC20 QLC, users can also operate in the reverse direction.

  

# Interface

## hub

- URL:   https://hub-test.qlcchain.online

- API:    https://docs.qlcchain.online/qlc-hub/



as hub use jwt authentication, when call hub interface,  client should put a key-value in request header. key is `authorization`, value is

`eyJhbGciOiJFUzUxMiIsInR5cCI6IkpXVCJ9.eyJhdWQiOiJRTENDaGFpbiBCb3QiLCJqdGkiOiJiZDhiMDM3YS03YzgzLTQxN2UtYTVhMC1kNzc2ODg0MGNlMjIiLCJpYXQiOjE2MDYzOTY5MDgsImlzcyI6IlFMQ0NoYWluIEJvdCIsInN1YiI6InNpZ25lciIsInJvbGVzIjpbInVzZXIiXX0.AHXxllMMeBelYQ8zMLMIZLrlwkxqwGfZ_Zrdzfny7dGHgLOVxUQpIGZjwL5ZTyOTZa5aJ-3sr5lehNWofnM47vOjAV5CpJ3LdGec1DcGX9mN45anluoavcBVePmE1c4maMv4Ale7DEamhSndsYnEGjRJYb2HjNMm0geIVOcs9xW9zQ5z`




## contract

- contract address:   
  - call hub `Info/Ping`  to get eth/neo contract address
  - eth contract: 0xE2484A4178Ce7FfD5cd000030b2a5de08c0Caf8D (rinkeby测试网)
  - neo contract: bfcbb52d61bc6d3ef2c8cf43f595f4bf5cac66c5 (neo测试网)

- eth api:  https://docs.qlcchain.online/eth-staking-contracts/



## state

get detail swap info from rpc, and swap state is:

- 0:`DepositPending`     when deposit, nep5 locked done, but erc20 not minted yet
- 1:`DepositDone`           when deposit, nep5 locked done, and erc20 minted done
- 2:`WithDrawPending`   when withdraw, erc20 burned done, but nep5 not returned yet
- 3:`WithDrawDone`         when withdraw, erc20 burned done, and nep5 returned done





# Flow Chart

## Deposit

<img src="https://www.planttext.com/api/plantuml/svg/ZLF1Rjim3BthAuZaiWKeiWteOO5ZjFLST43GhDk07GN5PcEXjkH9LBViwqV9Hkeqb_eWK7fyVEIpTEL9EGfT2-NFE_cmAUGNxAtN94XJYt1VVhkyoCllnQSFK3ZhFHIDqWOMYp4FVk3lWAR223Zwk5W8eIgo3cRrTTylVwcsHLeMcwypK1w2HoTsDfXQkGFCxiAE2xXdT0bjmavKbWaLQMiypExBRG8CsbEWf0OTXYwXI4qIrS-AC4d0VEkKsQDOhw6rrHCNw2-1x1CQMAz5JBd8uxg2tc6l7CgO8JbIdN_tVinWsHLKF86ih2774WmTXHY5-Utj3N-2up4zoib87oecJMRLEEM9KO07NiMzvEB6gpHTr7hKhiDwAiQPCD_eVKCtRK31sv7Dtkd7Wqn5_Z9ZgXJzZ1PqsX2Wg_Wdll8WbTWZIVPm-yTmrrxlpPk4gmPvqgDZBy1O8HqC7cTPF9Er8fNdvnqEhN07ApXp-wKHnezsSpmIucWoZJPOpMjodwafANMKPHopFR9Hlk4EZELwBix4cDV_SFKvxyCkMyOud_PtUhLUUN7-5mQP4pT2psEZv7T66EUP6iylnnsEqFHMZgoWJwzEUZvd_bsXgVa9_mS0">





<img src="https://www.planttext.com/api/plantuml/svg/ZLJ1Zjem4BtxAqPmQP5ML2ljeGYYxL9MMmajxRPIZvPnfiGYsAaztfP-VSTE2WbSoY4QyjxCl7bZvpwGyXGFDQo-FSalwwNyY8qBXWGPgX6ULv_lRehLo_Bs7Ioz2m6MbJ8M9fEE1r_nPqIhCG6URYSJ8PGcvs5KVcYQwNTLrqZJvVhJ25I06D2BhOksLFu8ewUuvGB-5Nr6gxWLsd629kDiWD7pQfC1Ysu8hAX2Z_6GKQGgDpMlYZ2tWF76Axj3iLX0xVIU2pHtG6wF5XOBaIWtHNhEeF7OA8yoCIH7wX3UlEqOh8S9IkyPTPAuP51P0JDE_PW4uxNPLVHGHnJyzvIOYabTeTvpGX_WYlJxtxjMntmURJ0xYoL3HI468XFGPlIL1RJbfJBHrkItCz3ilTJECgofBvbH63y-Fl1FSDpHar4obM-zo6vnLedzlDuOl3NpuzWAoD9wpBJ9PFx1M0Bqce_FXVkvn0v9ylOslontJKF-bx7PqVEkpa1NOU1gjgvKf9AdbmfRAQnW1bTkdOKmVhABuouXZIRpQArL_CpkSMecPKNpESTiZwnKg5Y1TLpFfvaO2-OFpjuNJTpEfoak-lg6X_h2Y-ijj6q6RiI6nqR9DvmmpTCtdk-iFvwW_b7hig8PhZvVt2l_xla4yiVZBm00">



client:

step1:  lock nep5 token,  there are two ways to call,  you can choose either.

- way1: client itself sends transactions to the neo node.   client call neo `lock` to lock nep5 token. if transaction is successful, call hub `NeoTransactionConfirmed`  (as chart1)

 - way2: client calls hub to send neo transaction.  first call hub `PackNeoTransaction` to get unsigned transaction,  client sign the transaction by user's account, then call hub `SendNeoTransaction` to send signed transaction to neo chain.   (as chart2)

step2: mint erc20 token：

1. first, client call hub `SwapInfoByTxHash` by neo transaction hash regularly, wait state to DepositPending
2. then, client call hub `GetEthOwnerSign` to get hub's signature
3. then, client call eth contract `mint` to mint erc20 token

step3: update ui

1. client call hub `SwapInfoByTxHash` by neo transaction hash regularly,  if state is DepositDone , represents the whole process successfully. then update ui



## Withdraw 

<img src="https://www.planttext.com/api/plantuml/svg/XLFVQzim47xNNt4aBrkWP0pwi92Ohfv32w7Tkeq-2jc-rMA9v9rEtRA_VYV590ujJ0_cfE-x--wNhm8RuhZRGlNjHd_PbFeJzZvOLcnvYt1NVRwyAAg7ylqxACc706Ldh8FPxD5orvBv3L_nLqJNO4A8PpEbJCEUOD9-xFlvezbkaUVbvdO29a0CIAhsqRM6zZ2vYRNuqpDIHhjOgyQBGyFMkm2Jk-e-0mxzEL1nXuHnbr7aBelQPyEO9M1wJyOzeLgje8xa0AcH2jZ_H0UhbKgSYo9z5z0JzePGPueMq-p2cxS3HK8le94QTECTauW8rEAPs4bQs03JgbhB0IMt8K1AGIVg89Bpa42P8KKlOBaKM_CVtPdG5OLoNiAHVUfOi63_uk93qSTwEKzsCSuWQOwgbsWmtIJ7wsr49TT1mJhBMgRDACAdPscz_R7N1_Kp9FQja8ykgPM4d9hfiByyzJ9xo81UzkcObA0mNQ-lvIYn1_eGxj2O5FFObr5vQV8lqvNN_wNx-ZuSffeTP6jfV-IFDs88zVtsbLcF7zAwgYjqhVm__m00">



client:

step1: burn erc20 token

1. client call eth contract ` burn` to burn erc20 token.

step2: update ui

1. client call hub `SwapInfoByTxHash` by eth transaction hash regularly. if state is WithdrawDone , represents the whole process successfully. then updata ui 





