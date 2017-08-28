# ESC API
---

## Input values

Input must be provided in json format.
The input for a single transaction should be in a single line (this can be overwritten by startup settings).
Multiple input lines will be interpreted as multiple independend method calls.
The main input is the definition of the requested transaction method. The method is defined using the `run` parameter.

Example: `"run" : "get_me"`

General input data must be provided in hexadecimal format without leading '0x' and with even number of characters (hexadecimal digids)

Example: `"pkey" : "2D1FC97FA56B785E0FDAE5752DE613BAD7FBBB5EBBB46DAEE5DBFA822F976B63"`

Integer values (for example amount of coins) must be provided in decimal format.
Time values must be provided in seconds since the beginnig of current epoch.
Special format are used for node ids, account ids, and transaction ids.

## Return values

In case of success `esc` returns json formated objects. In case of error no objects are returned. Currently there is no support for reproting error codes.

### User account object

## Fees

Fees are expressed in ESC (the main ESC network token).

## Methods

Methods are defined using the `run` input parameter.

name | description
--- | ---
[broadcast](#broadcast) | broadcast a message on the network
[change_account_key](#change_account_key) | change public key of my account
[change_node_key](#change_node_key) | change public key of a node
[create_account](#create_account_key) | create new user account
[create_node](#create_node_key) | create new node
[get_account](#get_account) | get account info by address
[get_blocks](#get_blocks) | download and store block headers
[get_broadcast](#get_broadcast) | download broadcast messages
[get_log](#get_log) | download and store my transaction log
[get_me](#get_me) | get my account info
[get_transaction](#get_transaction) | get info about a single transaction
[get_vipkeys](#get_vipkyes) | get list of public keys of VIP nodes
[retrieve_funds](#retrieve_funds) | retrieve funds from a remote node
[send_again](#send_again) | resend a transaction
[send_one](#send_one) | send payment to one destination
[send_many](#send_many) | send payment to many destinations
[set_account_status](#set_account_status) | set status bits of a user account
[set_node_status](#set_node_status) | set status bits of a node
[unset_account_status](#unset_account_status) | unset status bits of a user account
[unset_node_status](#unset_node_status) | unset status bits of a node

## Methods reference

### broadcast

Broadcast a message on the network.


**Parameters**

* `message` hexadecimal string (without leading '0x', with even number of character)

**Fees**

`fee` = (0x1000+0x10000*(`string_length`))/1000000000

Fee depends on the length of the broadcasted string (string_length).

**Returns**

On success returns the updated local [user account object](#user-account-object).

**Errors**

* time of the transaction (set by the `esc` program) must not be bigger than node's current clock time + 1 second

**Example**

    (echo '{"run":"get_me"}'; echo '{"run":"broadcast","message":"D69BCCF69C2D0F6CED025A05FA7F3BA687D1603AC1C8D9752209AC2BBF2C4D17"}') | ./esc

### change_account_key

Change public key of my account.
The transaction takes as argument the signature of an empty string signed with the new private key.
The signature is used only as the checksum of the new private key.
The signature is only verified by `esc`.
The signature is not verified by `escd`.

**Parameters**

* `pkey` new public key as hexadecimal string
* `signature` signature (as hexadecimal string) of an empty string signed with the new private key

**Fees**

`fee` = 0x1000/1000000000

**Returns**

On success returns the updated local [user account object](#user-account-object).

**Errors**

* in case of signature error `esc` returns "ERROR, bad new KEY empty string signature".

**Example**

    (echo '{"run":"get_me"}'; echo '{"run":"change_account_key","pkey":"2D1FC97FA56B785E0FDAE5752DE613BAD7FBBB5EBBB46DAEE5DBFA822F976B63","signature":"D050CCFC88086A13BC6633BF8267523E2E51607EE01D60AF40A3A1AA12E6F078B6AD9231335D774AE37E7CCF48401B7D9D7D1D68FB3BBB22508685BB31368905"}') | ./esc

### change_node_key

Change public key of the node I manage.
After broadcast of this transaction to the newtwork the node will look for a new matching private key in the key file of the node (`key/key.txt`).
If the key is found, the node will continue signing future messages with the new key. If the key is not found the transaction is rejected.
Node key changes are expensive and complicated procedures that modify core parameters of the network. It is advised to do this rarely.
If the `node` parameter is provided, the transactions attempts to set a new key for a remote double-spend node.
Only the master VIP node has the right to do this and only keys of double-spend nodes can be changed remotely.

**Parameters**

* `pkey` new public key
* `node` node id (4 characters) [optional]

**Fees**

`fee` = 0x10000000/1000000000

**Returns**

On success returns the updated local [user account object](#user-account-object).

**Errors**

No errors specific to this method are returned by `esc`.

**Example**

    (echo '{"run":"get_me"}'; echo '{"run":"change_node_key","pkey":"2D1FC97FA56B785E0FDAE5752DE613BAD7FBBB5EBBB46DAEE5DBFA822F976B63"}') | ./esc
    (echo '{"run":"get_me"}'; echo '{"run":"change_node_key","pkey":"2D1FC97FA56B785E0FDAE5752DE613BAD7FBBB5EBBB46DAEE5DBFA822F976B63","node":"000F"}') | ./esc

### create_account

Create new user account.
If no `node` parameter is provided or `node` is "0000" the node will assume I request a new local account managed by the same node.
If the `node` parameter us not "0000" and not equal to the local node id, the node will assume that I request the creation of an account by a remote node (remote account).
Local account creation requests are cheaper and are processed emidiately by the node (accepted or rejected).
In case of success the node will modify the local account and modify the paired account id.
Remote account creation requests are expensive and the success of the process depends on the responce of the remote node.
The result of the process will be stored in my log kept by my node.
The logs need to be examined to extract the new account id created by the remote node.
In both cases (local and remote) the new account will have the same public key as the original account.

**Parameters**

* `node` node id (4 characters) [optional]

**Fees**

For local accounts the fee is small:

`fee` = 0x1000/1000000000

For remote accounts the fee is much larger:

`fee` = 0x100000/1000000000

In addition to the fees the "minimum account creation balance" (0x10000000/1000000000) is deducted from the sending account and credited to the new account.
In case of failure the balance is returned to the sending account.
In case of remote account creation requests the network will return the "minimum account creation balance" to the sending account if the remote node failes to accept the request within the same block period.

**Returns**

On success returns the updated local [user account object](#user-account-object).
For local account creation the updated local [user account object](#user-account-object) contains the paired account id, that can be used to obtain the id of the newly created account.
For remote account creation future logs must be examined to check for the id of the created account.

**Errors**

No errors specific to this method are returned by `esc`.

**Example**

    (echo '{"run":"get_me"}'; echo '{"run":"create_account"}') | ./esc
    (echo '{"run":"get_me"}'; echo '{"run":"create_account","node":"000F"}') | ./esc

### create_node

Create new node.
Node creation is a process that requires synchronized effort of the network.
The process can fail if there range of available ids is exhausted and there are no available zombie nodes.
The new node id will be recorded in the logs of the sending account after the completion of the block.

**Parameters**

none

**Fees**

`fee` = 0x10000000/1000000000

**Returns**

On success returns the updated local [user account object](#user-account-object).

**Errors**

No errors specific to this method are returned by `esc`.

**Example**

    (echo '{"run":"get_me"}'; echo '{"run":"create_node"}') | ./esc

### get_account

get account info by address.

**Parameters**

* `address` account id in the standard format "NNNN-UUUUUUUU-XXXX" [optional].
"NNNN" indicates the node id (hexadecimal string).
"UUUUUUUU" is the id of the user account (hexadecimal string).
"XXXX" is the account address checksum. If the checksum is not known the string "XXXX" can be used.

If account address is not provided, my account is returned.

**Fees**

This transaction is not sent to the network, so there is no network fee.

**Returns**

On success returns the local and the global [user account object](#user-account-object).
The local version of the object represents the status of the object after commiting all transactions submitted to the node.
The global version of the object represents the status of the object after processing messages avaialble on the network.
Both objects may differ if local transactions submitted from the account are not yet processed by the network or if there are transactions generated by the network (for example remote account creation or dividend payments) that have not yet been fully processed by the local node (local office).

**Errors**

No errors specific to this method are returned by `esc`.

**Example**

    (echo '{"run":"get_me"}'; echo '{"run":"get_account","address":"000F-0000000F-XXXX"}') | ./esc

### get_blocks

Download, process and store a range of block headers in local archive.
While downloading, the blocks signatures are validated.
Changes in the VIP public keys are also validated and recorded.
Block headers are stored in 'blk/'. VIP keys are stored in 'vip/'.
Local block header ('blk/') repository containes only hashes of blocks validated by confirming the correctes of the signing signature sequence.
The repository will grow approximatelly only by 32 bytes with every new block and, due to its small size, should fit on a mobile device.

**Parameters**

* `from` first block time in seconds since epoch as decimal number [optional].
If parameter is missing `esc` will request the download starting after the last localy storred block header.
If local block header repository is empty 0 will be passed to the node and the node will set this parameter to the time of the first block it knows.
* `to` block time of the last block to download, in seconds since epoch as decimal number [optional].
If parameter is missing the node will send all blocks from the starting block untill the last known block on the network.
In a single request the node will only return a range of blocks for which the set of VIP keys did not change.
A second request (transaction call) is needed to download the subsequent range of blocks.

In the most common use case no parameters are provided.

**Fees**

This transaction is not sent to the network, so there is no network fee.

**Returns**

Nothing is returned except errors and debug messages.
Local block and VIP keys repository is updated.

**Errors**

`esc` will report many communication and validation errors specific for the method.

Comminication errors include:
* `ERROR, failed to read VIP keys for first hash`
* `ERROR, failed to read blocks since ...`
* `ERROR, failed to check ... VIP keys for hash ...`
* `ERROR, failed to confirm first header hash, fatal`
* `ERROR, failed to get correct block ..., fatal`
* `ERROR, failed to get signatures for header ...`
* `ERROR, failed to check VIP keys for hash ...`

Validation errors include:
* `ERROR opening vip/....vip, fatal`
* `ERROR failed to match viphash for header ..., fatal`
* `ERROR failed to match oldhash for header ..., fatal`
* `ERROR failed to confirm nowhash for header ..., fatal`
* `ERROR vipkey (...) not found ...` [not fatal]
* `ERROR vipkey (...) failed ...` [not fatal]

In case of error local block archive (block headers) will not be updated.

**Example**

    (echo '{"run":"get_me"}'; echo '{"run":"get_blocks","from":0,"to":0}') | ./esc

### get_broadcast

Display broadcast messages log from a block.
If no block time is provided the last completed block is assumed.
The node does not guaranty the completness, consistancy nor order of broadcast messages stored in the log.
It is expected that different nodes have different order of broadcast messages in log files.
It is possible that broadcast messages are duplicated or copies of them are in different log files on different nodes.
The node guaranties that at least one copy of the broadcast message is in the log file of the block in which the broadcast message is included.
Logs from older blocks are expected to remain unchanged on a node, unless the node will resync these blocks again.

`esc` keeps a local archive of broadcact message log files in the 'bro/' directory. `esc` will automatically request missing log files from the node.
If the downloaded log file is from an incompleted block the log file willl not be saved in local archive.

**Parameters**

* `from` block time in seconds since epoch as decimal number [optional].
If block time is not provided (is equall zero) the node will return the log file from the last commited block.
It is expected that this log file will not change in the future on this node, unless the node will resync the block again.

**Fees**

This transaction is not sent to the network, so there is no network fee.

**Returns**

The method returns info about the log file:
* `log_file` archive|new|pending
  archive: reporting previously reported broadcast log
  new: reporting new broadcast log
  pending: reported broadcast log is not final
* `block_time` time of the block in seconds since epoch
* `block_time_hex` time of the block in seconds since epoch in hexadecimal format, compatible with filename format in 'bro/' archive directory

The method retunrs info about the broadcast transactions in the log file. The transactions are storred in the json `blocktree` array and contain:
* `block_time` block time of the transaction in seconds
* `block_time` block time of the transaction as date string
* `node` node of the sender
* `account` account id of the sender
* `address` account address of the sender
* `account_msid` message id of the sender
* `time` time of the transaction in seconds
* `date` time of the transaction ad date string
* `message` broadcasted message in hexadecimal format
* `data` transaction data string in hexadecimal format
* `signature` transaction signature in hexadecimal format
* `input_hash` transaction input hash used when signing in hexadecimal format
* `public_key` public key of the sender when signing in hexadecimal format
* `verify` failed|passed , result of the verification of the signature
* `node_msid` node message id of the message
* `node_mpos` position of the broadcast transaction in message
* `id` id of the transaction

If the supplied block time is in an unknown, future block the node will return an empty broadcast log file.

**Errors**

No errors specific to this method are returned by `esc`.

**Example**

    (echo '{"run":"get_me"}'; echo '{"run":"get_broadcast","from":1491210824) | ./esc

### get_log

Download and store my transaction log. The log includes incomming and outgoing transactions.
With every `get_log` method call `esc` will read the local log archive of the user to load the time of the latest downloaded log entry.
`esc` will then request from the node log entries not earlier than the time loaded from the archive.
Downloaded entries will be checked for duplicates and appended to the local archive.
After download and store the method will print all entries starting from the time provided in the `from` parameter.

Using default settings the node will purge its the log file of the user frequently keeping at least a 4kB block of latest logs.
However log entries that are younger than 0x800 blocks (MAX_LOG_AGE) will not be deleted.

**Parameters**

* `from` earliest time of the log entry in seconds since epoch as decimal number [optional].
If time is not provided (is equall zero) the full log will be returned.

**Fees**

This transaction is not sent to the network, so there is no network fee.

**Returns**

The transaction log will be returned in the jason array `log`.
Each transaction can have following fields:
* `time` time, the log entry was created by the server, in seconds since epoch
* `date` time as date string
* `type_no` transaction type (method) as integer including status bits. Currently 2 bits are OR'ed to transaction number:
  0x4000 indicating log error (restart of the node with forced resync of older blocks),
  0x8000 indicating transaction originating from the network
* `confirmed` placeholder, always equal 1
* `type` transaction type (method) as string (without status bits)

Depending on the type of transaction entry different additional parameters are provided.
The list below is groupped by types.

The following transactions are incomming transactions initiated by the network:

`node_started` with error 0x4000:
* `account.error` always equal 'logerror'
* `account.newtime` server starting new sync from this time in the past (in seconds)
* `account.newdate` server starting new sync from this time in the past (as date string)
* `account.badtime` server failed at this time (in seconds)
* `account.baddate` server failed at this time (as date string)
* `account.badblock` server failed after this block time (in seconds)

`node_started` without error:
* `node_start_msid` node message id when node started
* `node_start_block` block time when node started (in seconds)
* `dividend` added dividend
Info about my account is returned at node start
* `account.balance` balance 
* `account.local_change` time of last local (outgoing) transaction
* `account.remote_change` time of last remote transaction
* `account.hash_prefix_8` first 8 bytes of account message hash
* `account.public_key_prefix_6` first 6 bytes of public key
* `account.status` status bits as integer
* `account.msid` last local (outgoing) transaction number
* `account.node` node of the account as integer
* `account.id` user id of the account
* `account.address` address of the account

`dividend` record:
* `node_msid` node message id ad dividend block
* `node_block` dividend block time (in seconds)
* `dividend` added dividend

`bank_profit` from a message
* `profit` profit for the node
* `node` node sending the message
* `node_msid` node message id of the message
* `profit_fee` fees on local transactions (if my node's message)
* `profit_div` fees on account maintanance (if my node's message)

`bank_profit` from network transactions and maintanance at block end
* `profit` profit for the node
* `node_block` block time of accounting (in seconds)
* `profit_div` fees on account maintanance
* `profit_usr` fees on remote user account creation
* `profit_get` fees on retrieve_funds transactions
* `fee` bank fee on number of accounts

`account_created` remote account creation request response
* `node` node cerating the account
* `node_block` block time (in seconds)
if successfull
* `account` user id of the new account
* `address` of the new account
* `request` failed|accepted|late
  failed: node did not create the account 
  accepted: node created the account
  late: node created the account in the next block after account creation request transaction
* `amount` amount returned on failure (0 or 0x10000000/1000000000 (USER_MIN_MASS))
* `public_key` public key of the new account (hexadecimal)

`create_node` create node request response
* `node_block` block time (in seconds)
* `node` id of the created node
* `request` accepted|failed
  accepted: node created
  failed: node creation failed
* `amount` amount returned on failure (0 or 0x1000000000/1000000000 (BANK_MIN_TMASS))

The remaining transactions were initiated by users.
The list of returned fields includes those listed below.
For some transaction some fields are not available.

* `node` node id of the sender or receiver (as integer)
* `account` user id of the sender or receiver
* `address` accuont address of the sender or receiver
* `node_block` block time of the transaction
* `node_msid` mode message id of the transaction
* `account_msid` trasaction id of the sender
* `amount` amount transferred
* `sender_fee` fee paid
* `message` message info as 32 byte hexadecimal string 
* `sender_balance` account balance of the sender
* `sender_amount` total cost of the transaction
* `sender_fee` fee of the transaction
* `sender_fee_total` total fee of complete MPT transaction
* `sender_public_key_prefix_5` first 5 bytes of sender public key
* `sender_public_key_prefix_6` first 6 bytes of sender public key
* `sender_status` status bits of the sending account
* `inout` in|out
  in: incomming transaction
  out: outgoing transaction
* `id` id of the transaction

**Errors**

* `ERROR reading log length` failed to comminucate with the node, fatal.
* `ERROR reading log` failed to read the log after reading log length, fatal.
* `No new log entries` is reported if no log entries with time not earlier than provided were downloaded from the node

**Example**

    (echo '{"run":"get_me"}'; echo '{"run":"get_log","from":1491210824) | ./esc

### get_me

Returns the same as [get_account](#get_account) with no account address.
Returns info about my account.

### get_transaction
get info about a single transaction
**Parameters**
none
**Returns**
`Object` , 
**Example**
    ls -l
    echo 1
### get_vipkyes
get list of public keys of VIP nodes
**Parameters**
none

**Fees**

This transaction is not sent to the network, so there is no network fee.

**Returns**
`Object` , 
**Example**
    ls -l
    echo 1
### retrieve_funds
retrieve funds from a remote node
**Parameters**
none

**Fees**

`fee` = 0x100000/1000000000 paid only during initiation of the procedure

**Returns**
`Object` , 
**Example**
    ls -l
    echo 1
### send_again
resend a transaction
**Parameters**
none

**Fees**

The fees of the original transaction apply.
The resubmission process implies that the original transaction was not received or accepted by the network so the total fees remain unchanged.

**Returns**
`Object` , 
**Example**
    ls -l
    echo 1
### send_one
send payment to one destination
**Parameters**
none
**Returns**
`Object` , 
**Example**
    ls -l
    echo 1
### send_many
send payment to many destinations
**Parameters**
none
**Returns**
`Object` , 
**Example**
    ls -l
    echo 1
### set_account_status
set status bits of a user account
**Parameters**
none

**Fees**

`fee` = 0x10000/1000000000

**Returns**
`Object` , 
**Example**
    ls -l
    echo 1
### set_node_status
set status bits of a node
**Parameters**
none

**Fees**

`fee` = 0x10000/1000000000

**Returns**
`Object` , 
**Example**
    ls -l
    echo 1
### unset_account_status
unset status bits of a user account
**Parameters**
none

**Fees**

`fee` = 0x10000/1000000000

**Returns**
`Object` , 
**Example**
    ls -l
    echo 1
### unset_node_status
unset status bits of a node
**Parameters**
none

**Fees**

`fee` = 0x10000/1000000000

**Returns**
`Object` , 
**Example**
    ls -l
    echo 1
