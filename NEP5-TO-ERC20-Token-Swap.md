# NEP5 TO ERC20 Token Swap

## Background 

By pledging the NEP5 QLC into the ERC20 token, increase liquidity of QLC token with ethereum DeFi ecosystem.

- NEP5 and ERC20 Token are mapped 1:1
- NEP5 QLC cannot be redeemed until ERC20 QLC is burned 
- The centralized service QLC Hub (hereinafter referred to as Hub) functions as follows
  - If the Hub goes offline, the user's assets are safe...
  - If user does not complete the claim token process, the assets locked in the smart contract are safe...
  - The Hub cannot take action on the pledged token without user authorization

key points of implementation:

- Cross-chain atomic swaps based on [Hash Time Locker](https://en.bitcoin.it/wiki/Hash_Time_Locked_Contracts)
- Only the user who know the orginal data can transfer the token
- If the Hash Time locker timeout, the user can take the token back
- The timeout of the target chain (t1) must be greater than the timeout of the original chain (t2)

## Deposit

### Deposit sequence

<img src="https://www.planttext.com/api/plantuml/svg/tLRVRzem47xFNt625q0Kkafz64Aeb0QjKjLkT5DV9backP68O6UsqxNxwtTEJ9O4AAoFomEnVNVV_VZE5wwquSfacmJyhv_ObxiPky5KwjXu9ZO9mht_-V9iuYzc5-SmKr9hc4Ky5j3hEJtG-3D34I044I7rUfx70oCLjC9fcWwVU9AW6SxkRbl0DMGQbHT8EWjCB8M6rht_a4i4IcyfCn5ozGgj9yNJ51Kyedf6bIlyAexgrhw9K66soJNGH5xkFNxc1dDVq7vGNApGivkpYVqTGQemvGgPmFIIqOflTATRquYuZZgBxPdpF88L6kOsXJ4FGqMcfKidXFPTl8hCTPAXvuwsoEFn3i1aueNOX72kgIhMXbukqBuj5DFnIlI_2rWm6saVzc6MY6G0xVdycXwFrWuqaC8eqc56iaG6QsOT5W16hb5qkj20kE5g_SYJZHGL66lQsOPXFlI1RuX4qwseB9NaOS0rkNgXObLojPmtjesAszHjH2_EGu7UXoEvLq3pZZk9eD8fTLpyuzNLmePyK6LVC-mgQseRkcO6gr9gLfiUlKfcxJfdrkMslp7A0rA7jk_FwG6FDWwpIcoiTOQCYx2Ws9ODLN1nlgLu3zXqMWMhqtjHqblLESollP2vNeLFcwIZa_8JajIKvO9aElwDeu-JD5kEXtOzQMAzYyR2uUd45FUK0hF6M-dfSUxGL1j3hh_pka6Gy7ZZg5Xq3pVj0Q8paPEQsrkohT49bBgo5AII_b-9vi_85hMZge-Qu1z8ht5ElTqV30R_3_N7FpTP6fASVRkr8xL9SkdxhKbVrkpOK6-sX4ElTiNXKVx6JDjHAhjdl-_Ek-V_-yPnbSrzbv6UAnGX_Stv0m00"/>

- R means the original data, R_Hash means the sha256 hash value of the original data
- The time period of t1 is greater than t2
- `issue_lock_erc20` can only be called by the contract owner
- Before the deposite starts, the client has to check if the Hub is online and get its NEO address
- In the lock phase, Hub save its NEO address to the smart contract, and only that address will be used to unlock the nep5 token when claiming the token

### if Hub crash...

<img src="https://www.planttext.com/api/plantuml/svg/hLHDR-8m4BtxLup21H25tPLwgG1r6r9r9TJkqfLwMSaooPHO97RMTbhwxtSS71JersLpIEB9p9itpy-vj4uOLvS59Bzl-Azbp1TOQIiTSz8L2BV9p_EpURAAlts1s6Xh8Sw5L30SXZom-BT6bIAaEI5DRkerf4RO7BFXa36HEcqWohvNrUH150MwIRpy4O6mK5iqBDKKIvtKoa9qczmrNnHgjjOxYExHF4c2NkXd5G75QfK9ymBHWn5LXGPy0fgcw7aVOgWoeE9ZvCJbQB0kcqnqEMkOoIVXiE41lJiZr0QPNvpD_Vq2AeELCCWLLkUStaHf-uEZZ9pcxA_QM61m0HjqF2psnIBB39KUMeQFq5lAJUwkYXfP2BN8q-ahWFcSPNWA4LgJOhw67e7eo8l8hToeqHy5A-wPZk0jp0CY5K3l-lgABaRl0JJLoXdAuKxpGgTRxXlk0PpUekeFu0HY8SpsNXIbLXqONzflQRYl8n0bRQORT5BMHeii5PPQxKYipgpU3oVB4yNzw9xHBdJOeu_Wazaxe8qR3vlG0hFP3EXGW7Ur3MQK5ZBoeny3Ac4jPZ0UZs4s-zXJpOoFwD8yw31WdsbVgqRnHcUllmVgskXzkUbGoCSNxcI9_V-ayNJQAkcT5PJk-kSZKnysAX3RGn23rncM3W_zb1mUyslzVhfbbtJUwVVr3m00"/>

If the Hub hangs

- If the Hub comes back online before t1 timeout, the user can retry to get the entire process done correctly
- If the t1 timeout, the client can send an unlock request to NEO to retrieve the locked nep5 token
  This operation should make sure that:
  1. Has t1 been timed out?
  2. whether the user who request the unlock is the same user who request the lock transaction

### If user does not claim token

<img src="https://www.planttext.com/api/plantuml/svg/nLPBJzj04BxlhnWbboGA190uD4eY81Yr4e8MAd6fP6ti8RQmTztTDINzzPrThrCdCIL5bUf3l8-PRnxVp3Xdsd1boZo3uEl7yClrFBp4GkhKC9EQ3E4c-7nwC0lkvYT7C5TIQvWdF1Km67WvqFYzH14XH0aXZKgD2cA96eGq0576qnoCV48n63368oCLTEBpeXWzy2n3CvfVV-e0rs0LMIJfB3Af51ewDy6jkn4esKAM8kPg1Pq7nOk2RDoZUaRb17vKHvlQWKbGOPax2JG9SzRJPsxGsOBkhU9YYSnk3cRsTmo5me8h30KMfo6jUAvx_Gs9XEkaTrUVUSjZMA89_QPIvd6iI7Ljqbz2zpfT9kOYAv7venfvCja1cCrOZDiGtZHbnUhGopiwj8aATReKmsy2xaBhwH3QCDU8f03TgwiBUXYjFMWaXL4a4nePPZ9w2gt12i0HsUl35iGbLq_tFCkbQC1OrLxjXZaU0i-9HDDlY2oKv774DPbweMGrOhMSRsstCcv3jnwzU0iL-X3UYBq1wYfkBuBMHgdYqiULpuLr-LMHjcBO5TPKDjI11fktLAmsF7gjcRLhnwoFhRqmrWSa3jqWkA8766qyvWwngAAJevhK5lNpywRw9g4dQqARCgypQblGoJKOj65v0YaY6XW8ocQVxdJw4ySVPaMvc8piUhQDzIxYAeFxKr5r9ZbcbUlR_VtSx5W7njXqIic3WckDyH0MfQd6KSAhaTcOcB120uU7Xp2TiltYtIsTkd8elwtrqU0kHcsKNBdImFWlYyCdsAIvJT7_A8W_i-xczbkyjr3dw3hsT6qIqV8LSLFj4KsK-4RfixUcRIbSAxeysyQqGCrylpvWDrF-JwRgP5Btj_sM_6RYdLDIxjDiBKdV7jACdQ68wL_ABm00"/>


- After t2 timeout, the Hub will automatically request ETH to burn the locked erc20 token
- After t1 timeout, the user can send a unlock request to NEO, which can retrieve the locked nep5 token

## Withdraw

### withdraw sequence

<img src="https://www.planttext.com/api/plantuml/svg/hLPBRzim3BxxLn399GtInmhqi208scOkLg1ejtH3BmC4nUPY8uxiIN9VltwKB3kAwxHTiHmIYI8_FZwIoAdINEfodK7uuolxVZLZTwbEOiaV0ftg3E4w_7QoFmtdi-CZcCbSAPWbF1Km7DQAeF1FYI92Y1B26Ww3W4Swbz2BpuhYy8vd6Uh3sTLb3xY2Kg4CefnaaKvpeQ1t7TxO5u5viCXB4NFv1BqxoOi29ToYl4Tf5HugqRPrg1EKMAwj1kh4Ea_lkKRh2letaeib1kQoFpNVOoWa5bmY8tL61xvMWxqjXOIhP32lPSxl69QecRjOMnx7aYmRX-uD-bVfCj7dMOc14pdWoQHjFfq6CRO1d5_I6SDaieboP19aAbsA4VmIC6ScpX6yZcaBlecHbA0VXXVqWO0kpasK2or9YUcSPNcqOiQCeOoEZqYqGk7dsM2SdVaOncvG1wK_ZO2lYKwzv-iiPCxZY2joz4YGNfo6EwlNbBjANJywn0fjvDAc94LEPjAKcdHL-epZpzEYN4mEpNdQnduNIurlwhdqznEh0g10TsfqzCDBNKMDGuEcqN-bVZSvqazDhpbQTfiKcw3f2VeN5-Vq2UZih1lMB6LrA0ABaveqQ45yuN9roxDrBZoORUAE6-8ybTsycR5jNNTNgmgjkw2THQhcaPWsrlNh-ucl1wfx9xWvimb2bF5qxSf6en-yLVjIsA9R0pCrTc1iVgODK2b_OdRNtXMcglx0BxdYzyZcMoBVv-33zBIsccb1oqhL0FE3WuEE3VAXyTdGtRr_NgUvcxGto6yWtVQSZwfy_FLU5Z71if-NPZvUhCgEzl4McAF0suo6_4N6erMIP_YEDTbc_0LsJU-7jcPhQTRf_zkk_E_Bqf_jpWAVeeZfNyXV"/>

- Before the deposite starts, the client has to check if the Hub is online and get its NEO address
- In the lock phase, Hub save its NEO address to the smart contract, and only that address will be used to unlock the nep5 token when claiming the token
- The Hub should monitor whether there are any transactions being claimed, to prevent users from claiming a token on NEO but not continuing to call the Hub.

### If Hub crash...

<img src="https://www.planttext.com/api/plantuml/svg/hLHDZzem4BtxLup21H0BsvLwA89eQPfgAw7TbbRYQ9babbWRxDIUB6n_VSSXjA58RLKr1ykUl7dpvldZrfDoLEzAIB_SoK_BHAur5RbJUq6QIeJxzEFhgpXT9JVNa3ZhFII5qWQ6mnCGF7wjqMG8MS5Saxjw0vbJli1yE1H2PMGTHFcYgYPhLPP8asJv8GBbeVReH6Ovbf6snaDqdpuqVmnQiR47Y3wZUzPC_SxkJGGSgqskt0j4QwUg2Xq40BecQNyC2JGvSF8vSqe5Egnt3HAfQ8JfPqNOo83UWrDcYo8ihk8mJg5oM2c7ak6I9shd-uCpGC5TzbUd6CEcC9lzH8z28UdrrenW9GCuZaMEPuKxEXWClJHzpny8NhICcJNa62J9oj9cJpAaINJPpJM7dj2mg4kEnQBB4VBwHmaZe5SZK3jsaWPTpCPPbMVASw43KtPq1hiQNElmgKiwj8n7jawJndAQqzk26ElrDvo-YQjwCvk4UVmhjvZFWOyUX9FZsmtN7dBUyw0MAkKzvZ0UZs4-_-s-DOqy8cL5s-tWmky_sLsRnkIEly7uaFeNFlDHr8ylalGE6Vq_lFr7ItyiMbheBKFgsx96qOOw9LlPVEkE-YuH7adoKq6XBN7BDuoVZEy0"/>

If the Hub hangs

- If the Hub comes back online before t1 timeout, the user can retry to get the entire process done correctly
- If the t1 timeout, the client can send an unlock request to NEO to retrieve the locked nep5 token
  This operation should make sure that:
  1. Has t1 been timed out?
  2. whether the user who request the unlock is the same user who request the lock transaction


### If user does not claim token

<img src="https://www.planttext.com/api/plantuml/svg/hLRVJzim47xFNt5gNw0g591uMDLMG1UqIGWscCJB9CjDZYOYiJFR0Rg_VcV72MbfH_OZ3wrZV_VT-RwxQy-quSgKUGRXjq_iwzMStQScYHL_3angCeJhyClfmIoydPySmLn9hM6Uy5J0O503GUEF4aM442N4DIerAeWbQX3IG9JnD0SZ7r4C1a708oCLzEBpeXZTyon3CvfVVUu1rs3jWaZINcHIAJJqhiCRTo9G1WjPYfYh5VJk5IyASd67wWcL0pnNM-lMeKbGOPax19h4EK-Vk47d2letYeib1lRbO6O_nr0eBBX2Hd162vxhlVqrGC9ridTRxtc_OrYYOVx5sV8uLcJPEFHdqBzAbucvo4eC_9OddamspMUp8CPD0k-NC6EOJ5wZ7DeBCfqknH2-2xXbDiuX_9xJ9VmrHW91FmmlwO60NhoRI0gZ2CICP9cC7farOwYYaoFcP6tVi-4uFszpMBkzEYXpF0IUavnclurPACdZY6joz4AKhJYjTWxNfBkwkddnZ1NRq5-RBac5Xw1igWchqvyu_Z0hoiLaPDUpJUvEAZM-gURIXnMh0g10to8q5GErbS7sATMmZPk-QidiqYdMXDq4GaVGlxoye2UWjRTkb70orDeAB4vh8M23uYDNZtSyowLeqQoBSTA8qOBiriAsuiwSLA5qijYQewh5I3nBLfzsrxBkaNVR_6qJJAUK2IYurXWFOL6QoZRXRuOOhD30uU4XJAT1jyhPhJn9_fxcfN1Ylufisz1JjnjljznU6vFcBfl_hh7y2uctg5Gb_TWdVJsTMuHpC-81JPJusjtlDifQ4yRdiacZDUemlDOJ-1y6rXyFg8w5jcr4kT-hzuPKzPoXYEcFm2y0"/>

- After t2 timeout, the Hub will automatically request NEO to take back the locked NEP5 token
- After t1 timeout, the user can send a unlock request to ETH, which can retrieve the locked ECR20 token
