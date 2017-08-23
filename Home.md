# ESC API
---

## Methods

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

### get_me

returns user account information for the connecting user

**Parameters**

none

**Returns**

`Object` , 

**Example**

    ls -l
    echo 1

### get_account




