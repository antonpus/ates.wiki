# Initial architecture for aTES

## Services

### Auth Service
Responsibilities:
1. auth by smth
2. verify auth token

### Task Service
Responsibilities:
1. get task/task by id, by assignee, all
2. create task
3. update task
4. re-assign all tasks
5. calculate task

### Accounting Service
Responsibilities:
1. get wallet (daily balance) for user
2. get wallet transactions (daily transactions)
3. credit wallet for task completion
4. debit wallet on task creation

### Analytics Service
Responsibilities:
1. get info on how much earned by company
2. get info on how much earned by dev user
3. get info on how many developers got negative balance today
4. get info about the most expensive task for period (day, week, month)

## Models
### AuthToken
* userId
* token
* role
### User
* name
* role
### UserRole
* Dev/Manager
### Task
* name
* desc
* status: Open/Close
* cost
* assignee: userId
### Wallet
* userId
* balance
* dailyBalance
### WalletTransaction
* walletId
* money
* type: Debit/Credit
* desc

## Services communication
![aTES-v0](https://user-images.githubusercontent.com/13149735/174498211-549739db-4a6e-4fc8-b221-70a17e69ec2c.png)

## Open questions
* In current solution all services should have access to users database, i need to figure out how to share users among services to be able to avoid shared db.









