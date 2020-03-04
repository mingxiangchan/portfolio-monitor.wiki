![architecture](https://user-images.githubusercontent.com/14155919/75840875-47c38780-5e07-11ea-8381-25df76e0230f.jpg)

### On Server Boot

- create `LiveSupervisor`
    - get list of accounts from DB
    - for valid accounts, spawn a WS worker for each one
- create `Supervisor`
    - spawn two workers, one for `LiveNet`, one for `TestNet`.

### GeneralExchangeInfoWorker

WS worker that subscribes to trades from an exchange. Will maintain state of instrument prices of trades previously received.

On receiving updates, will broadcast to the frontend.
Can be informed to record a snapshot of the current instrument prices in DB

### BitmexAccWorker

WS worker that subscribes to `position` and `margin` for a Bitmex account. Will maintain state for `avgEntryPrice`, `walletBalance`, and `marginBalance` that was previously received.

**Note: Not all fields are present in every update**
**Note: The initial 'partial' update broadcasted by Bitmex on WS subscription is important to get snapshot of current acc status

On receiving updates, will broadcast to the frontend.
Can be informed to record a snapshot of the current account status in DB.