```shell
import time
import pyvsystems as pv
from pyvsystems import Account
from pyvsystems import Contract
from pyvsystems.data_entry import *


def wait_time_with_process_bar(s):
    print('=' * 2*s)
    print("wait for %d seconds to get status" % (s))
    print('-' * 2*s)
    for i in range(s):
        time.sleep(1)
        print('=>', end='')
    print('')


def test_register_contract(contract_builder, address):
    ts_address = address
    init_data = init_data_stack_gen(1000000000000, 1000000, '')
    contract = contract_builder.contract_permitted(split=False)
    info = contract_builder.register_contract(ts_address, contract, init_data, description='')
    return [info['id'], info['contractId']] # info


def test_execute_contract_supersede(account, contract_id, contract_executer):
    function_id = 0
    new_issuer = 'AUELBbb6vPqfRq8hQqEPhKi9RbkXmCc9hD1'
    supersede_data = supersede_data_stack_gen(new_issuer)
    info = contract_executer.execute_contract(account, contract_id, function_id, supersede_data)
    return [info['id'], info['contractId']] # info


def test_execute_contract_issue(account, contract_id, contract_executer):
    function_id = 1
    issue_data = issue_data_stack_gen(1000000)
    info = contract_executer.execute_contract(account, contract_id, function_id, issue_data)
    return [info['id'], info['contractId']]


def test_execute_contract_send(account, contract_id, contract_executer):
    function_id = 3
    amount = 100000
    recipient = 'AU655ktGm8C6Kjh5fRHq6TLzmhMnjcuwUg6'
    send_data = send_data_stack_gen(recipient, amount)
    info = contract_executer.execute_contract(account, contract_id, function_id, send_data)
    return [info['id'], info['contractId']]


def test_execute_contract_transfer(account, contract_id, contract_executer):
    function_id = 4
    sender = 'AUELBbb6vPqfRq8hQqEPhKi9RbkXmCc9hD1'
    recipient = 'AU655ktGm8C6Kjh5fRHq6TLzmhMnjcuwUg6'
    amount = 100000
    transfer_data = transfer_data_stack_gen(sender, recipient, amount)
    info = contract_executer.execute_contract(account, contract_id, function_id, transfer_data)
    return [info['id'], info['contractId']]


def test_execute_contract_destroy(account, contract_id, contract_executer):
    function_id = 2
    amount = 100000
    destroy_data = destroy_data_stack_gen(amount)
    info = contract_executer.execute_contract(account, contract_id, function_id, destroy_data)
    return [info['id'], info['contractId']]


def test_execute_contract_deposit(account, contract_id, contract_executer):
    function_id = 5
    sender = 'AUELBbb6vPqfRq8hQqEPhKi9RbkXmCc9hD1'
    smart_contract = contract_id
    amount = 100000
    deposit_data = deposit_data_stack_gen(sender, smart_contract, amount)
    info = contract_executer.execute_contract(account, contract_id, function_id, deposit_data)
    return [info['id'], info['contractId']]


def test_execute_contract_withdraw(account, contract_id, contract_executer):
    function_id = 6
    recipient = 'AUELBbb6vPqfRq8hQqEPhKi9RbkXmCc9hD1'
    smart_contract = contract_id
    amount = 100000
    withdraw_data = withdraw_data_stack_gen(smart_contract, recipient, amount)
    info = contract_executer.execute_contract(account, contract_id, function_id, withdraw_data)
    return [info['id'], info['contractId']]


def test_execute_contract_total_supply(account, contract_id, contract_executer):
    function_id = 7
    total_supply_data = total_supply_data_stack_gen()
    info = contract_executer.execute_contract(account, contract_id, function_id, total_supply_data)
    return [info['id'], info['contractId']]


def test_execute_contract_max_supply(account, contract_id, contract_executer):
    function_id = 8
    max_supply_data = max_supply_data_stack_gen()
    info = contract_executer.execute_contract(account, contract_id, function_id, max_supply_data)
    return [info['id'], info['contractId']]


def test_execute_contract_balance_of(account, contract_id, contract_executer):
    function_id = 9
    holder = 'AUELBbb6vPqfRq8hQqEPhKi9RbkXmCc9hD1'
    balance_of_data = balance_of_data_stack_gen(holder)
    info = contract_executer.execute_contract(account, contract_id, function_id, balance_of_data)
    return [info['id'], info['contractId']]


def test_execute_contract_get_issuer(account, contract_id, contract_executer):
    function_id = 10
    get_issuer_data = get_issuer_data_stack_gen()
    info = contract_executer.execute_contract(account, contract_id, function_id, get_issuer_data)
    return [info['id'], info['contractId']]

if __name__ == "__main__":
    custom_wrapper = pv.create_api_wrapper('XXXXXX', api_key='')
    ts_chain = pv.Chain(chain_name='devnet', chain_id='T', address_version=5, api_wrapper=custom_wrapper)
    test_address = Account(chain=ts_chain, seed='XXXXXX')

    contract = Contract()

    [transaction_id, contract_id] = test_register_contract(contract, test_address)
    print("transaction_id: ", transaction_id)
    print("contract_id: ", contract_id)
    wait_time_with_process_bar(30)
    register_contract_status = ts_chain.tx(transaction_id)['status']
    print("register contract status: ", register_contract_status)
    print("register contract height: ", test_address.get_tx_height(transaction_id))

    if register_contract_status == 'Success':
        print("get contract info: ")
        print("=" * 20)
        print(contract.get_contract_info(custom_wrapper, contract_id))
        print("-" * 20)

        print("get contract content: ")
        print("=" * 20)
        print(contract.get_contract_content(custom_wrapper, contract_id))
        print("-" * 20)

        print("show register contract function:")
        print("="*20)
        contract.show_contract_function(contract_id=contract_id, wrapper=custom_wrapper)
        print("-" * 20)
    else:
        msg = 'Register contract has not on the blockchain or has error!'
        pv.throw_error(msg, InvalidStatus)

    if register_contract_status == 'Success':
        print('\n' + '*' * 20)
        print("test execute contract function - 'issue':")
        issue_info = test_execute_contract_issue(test_address, contract_id, contract)
        print("contract_id: ", contract_id)
        print("issue_transaction_id: ", issue_info[0])
        print('*' * 20)

        print('\n' + '*' * 20)
        print("test execute contract function - 'supersede':")
        supersede_info = test_execute_contract_supersede(test_address, contract_id, contract)
        print("contract_id: ", contract_id)
        print("supersede_transaction_id: ", supersede_info[0])
        print('*' * 20)

        print('\n' + '*' * 20)
        print("test execute contract function - 'send':")
        send_info = test_execute_contract_send(test_address, contract_id, contract)
        print("contract_id: ", contract_id)
        print("send_transaction_id: ", send_info[0])
        print('*' * 20)

        print('\n' + '*' * 20)
        print("test execute contract function - 'transfer':")
        transfer_info = test_execute_contract_transfer(test_address, contract_id, contract)
        print("contract_id: ", contract_id)
        print("transfer_transaction_id: ", transfer_info[0])
        print('*' * 20)

        print('\n' + '*' * 20)
        print("test execute contract function - 'destroy':")
        destroy_info = test_execute_contract_destroy(test_address, contract_id, contract)
        print("contract_id: ", contract_id)
        print("destroy_transaction_id: ", destroy_info[0])
        print('*' * 20)

        print('\n' + '*' * 20)
        print("test execute contract function - 'deposit':")
        deposit_info = test_execute_contract_deposit(test_address, contract_id, contract)
        print("contract_id: ", contract_id)
        print("deposit_transaction_id: ", deposit_info[0])
        print('*' * 20)

        print('\n' + '*' * 20)
        print("test execute contract function - 'withdraw':")
        withdraw_info = test_execute_contract_withdraw(test_address, contract_id, contract)
        print("contract_id: ", contract_id)
        print("withdraw_transaction_id: ", withdraw_info[0])
        print('*' * 20)

        print('\n' + '*' * 20)
        print("test execute contract function - 'totalSupply':")
        total_supply_info = test_execute_contract_total_supply(test_address, contract_id, contract)
        print("contract_id: ", contract_id)
        print("total_supply_transaction_id: ", total_supply_info[0])
        print('*' * 20)

        print('\n' + '*' * 20)
        print("test execute contract function - 'maxSupply':")
        max_supply_info = test_execute_contract_max_supply(test_address, contract_id, contract)
        print("contract_id: ", contract_id)
        print("max_supply_transaction_id: ", max_supply_info[0])
        print('*' * 20)

        print('\n' + '*' * 20)
        print("test execute contract function - 'balanceOf':")
        balance_of_info = test_execute_contract_balance_of(test_address, contract_id, contract)
        print("contract_id: ", contract_id)
        print("balance_of_transaction_id: ", balance_of_info[0])
        print('*' * 20)

        print('\n' + '*' * 20)
        print("test execute contract function - 'getIssuer':")
        get_issuer_info = test_execute_contract_get_issuer(test_address, contract_id, contract)
        print("contract_id: ", contract_id)
        print("get_issuer_transaction_id: ", get_issuer_info[0])
        print('*' * 20)

        print('\n' + '*' * 20)
        print("show status of all execute contract functions:")
        wait_time_with_process_bar(30)
        print("execute contract height - 'issue': ", test_address.get_tx_height(issue_info[0]))
        print("execute contract status - 'issue': ", test_address.get_tx_status(issue_info[0]))
        print("execute contract height - 'supersede': ", test_address.get_tx_height(supersede_info[0]))
        print("execute contract status - 'supersede': ", test_address.get_tx_status(supersede_info[0]))
        print("execute contract height - 'send': ", test_address.get_tx_height(send_info[0]))
        print("execute contract status - 'send': ", test_address.get_tx_status(send_info[0]))
        print("execute contract height - 'transfer': ", test_address.get_tx_height(transfer_info[0]))
        print("execute contract status - 'transfer': ", test_address.get_tx_status(transfer_info[0]))
        print("execute contract height - 'destroy': ", test_address.get_tx_height(destroy_info[0]))
        print("execute contract status - 'destroy': ", test_address.get_tx_status(destroy_info[0]))
        print("execute contract height - 'deposit': ", test_address.get_tx_height(deposit_info[0]))
        print("execute contract status - 'deposit': ", test_address.get_tx_status(deposit_info[0]))
        print("execute contract height - 'withdraw': ", test_address.get_tx_height(withdraw_info[0]))
        print("execute contract status - 'withdraw': ", test_address.get_tx_status(withdraw_info[0]))
        print("execute contract height - 'total_supply': ", test_address.get_tx_height(total_supply_info[0]))
        print("execute contract status - 'total_supply': ", test_address.get_tx_status(total_supply_info[0]))
        print("execute contract height - 'max_supply': ", test_address.get_tx_height(max_supply_info[0]))
        print("execute contract status - 'max_supply': ", test_address.get_tx_status(max_supply_info[0]))
        print("execute contract height - 'balance_of': ", test_address.get_tx_height(balance_of_info[0]))
        print("execute contract status - 'balance_of': ", test_address.get_tx_status(balance_of_info[0]))
        print("execute contract height - 'get_issuer': ", test_address.get_tx_height(get_issuer_info[0]))
        print("execute contract status - 'get_issuer': ", test_address.get_tx_status(get_issuer_info[0]))
        print('*' * 20)

    else:
        msg = 'Register contract has not on the blockchain or has error!'
        pv.throw_error(msg, InvalidStatus)

    if register_contract_status == 'Success':
        address = 'AUELBbb6vPqfRq8hQqEPhKi9RbkXmCc9hD1'
        print("get token balance: ")
        print("=" * 20)
        token_id = contract.token_id_from_bytes(contract_id, 0)
        print("token_id: ", token_id)
        print(address + ": " + str(contract.get_token_balance(custom_wrapper, address, token_id)))
        print("-" * 20)

        print("get token info: ")
        print("=" * 20)
        print(contract.get_token_info(custom_wrapper, token_id))
        print("-" * 20)
    else:
        msg = 'Register contract has not on the blockchain or has error!'
        pv.throw_error(msg, InvalidStatus)
```