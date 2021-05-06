## API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

### USERS
  - POST api/users 
  - GET api/users/user_id  
  - DELETE api/users/user_id 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

### COINS
  - GET api/coins - gets all coins 
  - GET api/coins/coins_id - gets one coin
  - PUT api/coins/coins_id

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

### VAULT
  - GET api/vault/user_id
  - POST happens via user creation

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

### VAULT-COIN
  - GET api/vault-coins/user_id get all coins for user
  - GET api/vault-coins/user_id/coins/coin_id get specific coin for user
  - PUT happens via transactions or transfers
  - POST happens via transactions or transfers

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

### FIAT
  - GET api/fiats - gets all currencies 
  - GET api/fiats/fiat_id - gets one currency

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

### TRANSACTION
  - POST api/transactions
  - GET api/transactions/user_id - gets all user transactions 
  - GET api/transactions/user_id/coins/coin_id - gets all transactions for a coin

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

### TRANSFER
  - POST api/transfers
  - GET api/transfers/user_id - gets all user transfers 
  - GET api/transfers/user_id/coins/coin_id - gets all transfers for a coin

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;



