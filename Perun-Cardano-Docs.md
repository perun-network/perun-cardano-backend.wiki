# Repositories
[go-perun](https://github.com/hyperledger-labs/go-perun)  

***

[perun-cardano-backend](https://github.com/perun-network/perun-cardano-backend)  
[perun-cardano-contract](https://github.com/perun-network/perun-cardano-contract)  
[perun-cardano-wallet](https://github.com/perun-network/perun-cardano-wallet)  
[cardano-devnet](https://github.com/perun-network/cardano-devnet)  
[cardano-preview-testnet](https://github.com/perun-network/cardano-preview-testnet)

# Documentation

## Contract State Machine
![image](https://user-images.githubusercontent.com/48735321/205861564-8c51b0af-7761-4821-9aed-74357ff28b31.png)

## Relative Time Locks for the Perun Channel Contract

### Preliminaries
#### Terminology
- Script UTXOs: A UTXO consists of 3 fields:
  - **Script Address** (Hash of the compiled script)
  - attached **Value** 
  - attached **Datum**
- In our usecase, we only consider scenarios, where there is at most one Script UTXO as input to the consuming transaction (we call it the **Consumed UTXO**). Also, in out scenario the consuming transaction produces at most one Script UTXO, we call it the **Produced UTXO**.
- In that manner we call the fields of the consumed UTXO **Consumed Script** (the actual script associated with the Script Address of the consumed UTXO), **Consumed Value** and **Consumed Datum**. The fields of the produced UTXO are called **Produced Script** (the actual script associated with the Script Address of the Produced UTXO), **Produced Value** and **Produced Datum** accordingly

#### Scope of a Script upon execution
The Consumed Script can access the following data (relevant for this topic) upon execution:
- Consumed Script Address
- Consumed Value
- Consumed Datum
- Script Context of the consumed transaction, including but not exhaustive:
  - Redeemer: arbitrary data attached to the consuming transaction. In the perun-channel case this is an algebraric value representing the state transition (`Fund`, `Abort`, `Dispute`, `Close`, `ForceClose`) along with necessary parameters such as signatures by the parties on the new channel state.
  - Produced UTXO
    - Produced Script Address
    - Produced Value
    - Produced Datum
  - Valid Range of the Consumed Transaction (`txInfoValidRange`): POSIXTime interval, inside which a transaction is valid. This is authenticated, because it is part of the signed transaction body. The default value is $(-\infty , +\infty)$. The nodes assert that the current slot is inside that interval before executing the transaction. If it is not, the transaction will not appear on-chain in that slot (is invalid for that slot).

Note that the script **can not access the timestamp of the consuming transaction** (as in the point in time when the consuming transcation was included in a block).


### Relative Timelocks
We achieve relative timelocks by attaching to each Produced UTXO (inside the Produced Datum) the approximate timestamp where the Produced transaction appears on-chain. This practice is necassary, because upon execution the script has no access to the validity range or any other time information about the Consumed UTXO.

#### How we assert the authenticity of the timestamp in the Produced Datum
We already established that the consumed script can access the Valid Range of the consuming transaction and that the nodes guarantee that the time associated with the slot where the transaction will appear in is a member of that interval.
The consumed script checks two separate properties, which togther guarantee the authenticity of the timestamp of the consuming transaction:
1. assert that the timestamp contained in the Produced Datum is a member of the Validity Range Interval of the consuming transaction. This ensures that the timestamp in the Produced Datum is choses inside the Validity Range of the consuming transcation.
2. assert that the Validity Range Interval of the consuming transaction is shorter or equal to some constant time length. At the moment our script asserts that is shorter or equal to 10 seconds (see `defaultValidMsRange`). This restriction on the length of the Validity Range of the consuming transaction ensures (together with the first property) that chosen timestamp is accurately reflects the point in time where the consuming transaction appears in a slot (+- 10 seconds).  

In conclusion: upon every `Dispute` on channel, the executed (consumed script) validates the authenticity of the timestamp of the new channel state (i.e. the timestamp in the produced datum). Note that the channel datum already contains a timestamp upon opening, but the "rolling" timestamp and its authenticity only becomes relevant for the relative timelock upon the **first `Dispute` transaction**, as you can only `ForceClose` a state that has been disputed beforehand (i.e. every dispute starts the relative timelock from the beginning).

### How we verify the expiration of a timelock
So far we have established that upon execution of a script, the script has access to authenticated values representing the timestamp of the consumed UTXO and the Validity Range of the Consuming transaction (which is guaranteed to include the time of execution).
Timelocks are only relevant for `ForceClose` transactions. When e.g. a party stops responding, another party can register ("dispute with") the latest channel state, thereby starting the relative timelock giving the other party a time to react, and then, upon expiration of the timelock, issue a `ForceClose` transaction, which closes the channel and distributes the funds according to the balance distribution of the latest state.
The length of the relative timelock is fixed in the datum of the channel contract as the channel parameter `pTimeLock` (its integrity is verified by the script upon each interaction with the channel).
Upon issuing a `ForceClose` transaction, the executed script asserts that the relative timelock has expired iff:
- let `oldTime` be the timestamp of the Consumed UTXO from the Consumed Datum
- let `newValidRange` be the Valid Range interval of the consuming transaction from its SriptContext
- $[$`oldTime` $+$ `pTimeLock` $, +\infty) \subseteq$ `newValidRange`

In summary, one can `ForceClose` a channel *in any state*, iff all the following criteria are met:
- the channel was fully funded (funded bit in the Consumed Datum set)
- the channel was already disputed (disputed bit in the Consumed Datum set). This means the timelock has started
- the timelock has expired (extensively discussed in this document)
- the outputs of the consuming transaction consist of payments to the parties that accurately reflect the balance distribution as recorded in the channel state of the Consumed Datum




