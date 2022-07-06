# What needs to be monitored
## Simple Bridge
1. bridge invariant - `L1DAI.balanceOf(l1Escrow) ≥ L2DAI.totalSupply()`

   > `L1DAI.balanceOf(escrow) - direct DAI transfers to the escrow ≥ L2DAI.totalSupply() + pending withdrawals + direct DAI burns` - is more accurate but also more complex to implement
## Teleport
1. unbacked teleports - A `Mint` events emitted from the `TeleportJoin` without the corresponding entries in `l2_dai_teleport_gateway.teleports` 
2. debt ceiling utilization - `TeleportJoin`: `debt` / `line` _(already implemented for optimistic teleport)_
3. slow withdrawals - A `Mint` event is emitted from the `TeleportJoin` with other than the `TeleportOracleAuth` contract as the originator _(already implemented for optimistic teleport)_
4. settlement 
   * no settle (on L1) - no `Settle` events emitted from the `TeleportJoin` contract for more than `DAYS_THRESHOLD` day _(already implemented for optimistic teleport)_
   * no flush (on L2) - no `Flushed` events emitted from the `l2_dai_teleport_gateway` contract for more than `DAYS_THRESHOLD` days - difficult to implement 'no settle' check should be enough 

