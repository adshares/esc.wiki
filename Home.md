# ESC API
---

## Input values

Input must be provided in json format.
The main input is the definition of the requested transaction method. The method is defined using the `run` parameter.

Example: `"run" : "get_me"`

General input data must be provided in hexadecimal format without leading '0x' and with even number of characters (hexadecimal digids)

Example: `"pkey" : "2D1FC97FA56B785E0FDAE5752DE613BAD7FBBB5EBBB46DAEE5DBFA822F976B63"`

Integer values must be provided in decimal format.
Time values must be provided in seconds since the beginnig of current epoch.

## Return values

In case of success `esc` returns json formated objects. In case of error no objects are returned. Currently there is no support for reproting error codes.

### User account object

## Methods

Methods are defined using the `run` input parameter.

name | description
--- | ---
[broadcast](#broadcast) | broadcast a message on the network
[change_account_key](#change_account_key) | change public key of my account
[change_node_key](#change_node_key) | change public key of a node
[create_account](#create_account_key) | create new user account
[create_node](#create_node_key) | create new node
[get_account](#get_account) | get account info of any user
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

**Returns**

On success returns the updated local [user account object](#user-account-object).

**Errors**

* in case of signature error `esc` returns "ERROR, bad new KEY empty string signature".

**Example**

    (echo '{"run":"get_me"}'; echo '{"run":"change_account_key","pkey":"2D1FC97FA56B785E0FDAE5752DE613BAD7FBBB5EBBB46DAEE5DBFA822F976B63","signature":"D050CCFC88086A13BC6633BF8267523E2E51607EE01D60AF40A3A1AA12E6F078B6AD9231335D774AE37E7CCF48401B7D9D7D1D68FB3BBB22508685BB31368905"}') | ./esc







### change_node_key

Change public key of the node I manage.
For the transaction to be accepted, I have to be the admin of the node that receives the trasaction.
After broadcast of this transaction to the newtwork the node will look for a new matching private key in `key/key.txt`.
If the key is found, the node will continue signing message with the new key. If the key is not found the node will not sign any new messages.

**Parameters**

* `pkey` new public key

**Returns**

On success returns the updated [user account object](#user-account-object).

**Example**

    (echo '{"run":"get_me"}'; echo '{"run":"change_node_key","pkey":"2D1FC97FA56B785E0FDAE5752DE613BAD7FBBB5EBBB46DAEE5DBFA822F976B63"}') | ./esc

### create_account_key
create new user account
**Parameters**
none
**Returns**
`Object` , 
**Example**
    ls -l
    echo 1
### create_node_key
create new node
**Parameters**
none
**Returns**
`Object` , 
**Example**
    ls -l
    echo 1
### get_account
get account info of any user
**Parameters**
none
**Returns**
`Object` , 
**Example**
    ls -l
    echo 1
### get_blocks
download and store block headers
**Parameters**
none
**Returns**
`Object` , 
**Example**
    ls -l
    echo 1
### get_broadcast
download broadcast messages
**Parameters**
none
**Returns**
`Object` , 
**Example**
    ls -l
    echo 1
### get_log
download and store my transaction log
**Parameters**
none
**Returns**
`Object` , 
**Example**
    ls -l
    echo 1
### get_me
returns user account information for the connecting user
**Parameters**
none
**Returns**
`Object` , 
**Example**
    ls -l
    echo 1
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
**Returns**
`Object` , 
**Example**
    ls -l
    echo 1
### retrieve_funds
retrieve funds from a remote node
**Parameters**
none
**Returns**
`Object` , 
**Example**
    ls -l
    echo 1
### send_again
resend a transaction
**Parameters**
none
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
**Returns**
`Object` , 
**Example**
    ls -l
    echo 1
### set_node_status
set status bits of a node
**Parameters**
none
**Returns**
`Object` , 
**Example**
    ls -l
    echo 1
