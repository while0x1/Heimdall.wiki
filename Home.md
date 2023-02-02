Welcome to the Heimdall wiki!
```from eopsin.prelude import *

@dataclass
class winner(PlutusData) :
     winnerhash: bytes
     lovelace: int

@dataclass
class winnerList(PlutusData):
     winners: List[winner]
     
#@dataclass
#class winner:
#     winnerhash: bytes
#     lovelace: int

#@dataclass
#class winnerList:
#     winners: List[winner]
     

#winnerDetails = winnerList([winner(b"abc",1000000),winner(b"def",2000000)])
#assert asdict(winnerDetails) == {[{'winnerhash': b"abc", 'lovelace': 1000000},{'winnerhash': b"def", 'lovelace': 2000000}]}
#for n in winnerDetails.winners:
#    print(n.lovelace)

ENTRY-POLICY=b"\x11\x22\x33"
WIN-POLICY=b"\x44\x55\x66"

#TODO- make sure the entry-policy token is being sent to the contract address i.e) cannot be used twice

def validator(datum: None, redeemer: None, context: ScriptContext) -> None:
    tx_inputs = context.tx_info.inputs
    entry_present = entry_policy_present(tx_inputs)
    win_present = win_policy_present(tx_inputs)
    winningDatum = getWinnersDatum(tx_inputs)
    allowSpend = check_winners(winningDatum,context)
    assert entry_present and winpresent and allowSpend, "No Entry Policy, No Winners Defined or Incorrect Prize Claimed"
	

def own_spent_utxo(txins: List[TxInInfo], p: Spending) -> TxOut:
    # obtain the resolved txout that is going to be spent from this contract address
    for txi in txins:
        if txi.out_ref == p.tx_out_ref:
            own_txout = txi.resolved
    # This throws a name error if the txout was not found
    return own_txout
	
def entry_policy_present(txins: List[TxInInfo]) -> Bool:
    res = False
    for txi in txins:
        if txi.resolved.value.get(token.policy_id, {b"": 0}) == ENTRY-POLICY:
            res = True
    return res
	
def win_policy_present(txins: List[TxInInfo]) -> Bool:
    res = False
    for txi in txins:
        if txi.resolved.value.get(token.policy_id) == WIN-POLICY:
            res = True
    return res

def getWinnersDatum(txins: List[TxInInfo]) -> WinnerList:
    res = {}
    for txi in txins:
        if txi.resolved.value.get(token.policy_id) == WIN-POLICY:
            res = txi.datum
    return res
	
def check_winners(win: WinnerList, ctx: ScriptContext) -> Bool:
    res = False
    txouts = ctx.tx_info.outputs
    purpose = ctx.purpose
    allow_spend = 0
    own_utxo = own_spent_utxo(ctx.tx_info.inputs, purpose)

    for i in win.winners:
        if i.winnerhash in ctx.tx_info.signatories
            allow_spend = i.lovelace
    spendingvalue = own_utxo.value.get(b"", {b"":0}).get(b"",0)
    res = spendingvalue == allow_spend
    return res```
