Stableswap
<br>[Contest Details](https://cantina.xyz/code/e55ee7b9-6c99-42f8-8338-39f3dd134ef3/overview) 

[H-01] Native ETH removeLiquidity can overdraw stale token amounts through reentrancy

## Finding Description

`removeLiquidity` calculates all withdrawal amounts before transferring assets and before burning LP shares. In native ETH pools, the ETH transfer gives a contract LP a reentry point that can move reserves before later token withdrawals are executed, causing the hook to pay stale, excessive token amounts.

The function first calculates all withdrawal amounts from the current reserves:

uint256[] memory amounts = _calculateRemoveLiquidity(shares);
It then loops over each pool currency and transfers the precomputed amount:

poolManager.burn(address(this), currency.toId(), amounts[i]);
poolManager.take(currency, sender, amounts[i]);

reserves[i] -= amounts[i];
The LP shares are burned only after all currency transfers complete:

_burn(sender, shares);
For pools where the first currency is native ETH, poolManager.take sends ETH to sender. If sender is a contract, its receive() function can run before the rest of the withdrawal loop completes.

During that callback, the attacker can call PoolManager.swap directly. This is possible because the original removeLiquidity execution has already unlocked the PoolManager. Nested poolManager.unlock is blocked, but direct unlocked operations such as swap, take, settle, mint, and burn remain callable.

The reentrant swap can move the hook reserves before the outer removeLiquidity call continues to later currencies. The outer call still pays the stale amounts calculated before the reentrant reserve move.

## Impact
Impact is High because existing LPs can lose reserves. The attacker burns LP shares but receives more of the later currency than those shares represent after the reserve move. The excess value is taken from remaining LPs.

## [M-01] Exact-output descale rounding allows zero-input output drain

`_swapExactOutput` converts the required scaled input amount back to raw token units with floor division. For coarse-decimal input tokens, a positive input requirement can round down to zero, while the hook still transfers nonzero output to the attacker.

Exact-output swaps calculate the new output reserve, solve the StableSwap invariant for the required input reserve, then convert the required scaled input delta back to raw token units:

uint256 rawAmountIn = StableSwapMath.descale(
    newTokenInReserves - _ctx.scaledReserves[_ctx.tokenInIndex],
    _getRate(_ctx.tokenInIndex)
);
StableSwapMath.descale uses integer division:

function descale(uint256 _amount, uint256 _rate) internal pure returns (uint256) {
    return _amount * RATE_PRECISION / _rate;
}
For a 0-decimal input token, getRate returns 1e36. Any scaled input delta below 1e18 raw precision becomes:

scaledDelta * 1e18 / 1e36 == 0
The 0-decimal case is the clearest drain case, but the rounding direction is wrong for any coarse-decimal input token. For a token with d decimals:

rate = 10^(36 - d)
descale(scaledDelta, rate) = scaledDelta / 10^(18 - d)
So any positive scaled input delta below 10^(18 - d) rounds to zero. Exact-output input debt must be rounded up when converted from scaled accounting units to raw token units; rounding down lets the trader underpay. With sufficiently coarse decimals, the underpayment becomes complete nonpayment.

Example:

Pool contains a 0-decimal input token and an 18-decimal output token.
Reserves are 1,000,000 whole input tokens and 1,000,000e18 output tokens.
Attacker requests an exact output of 0.5e18.
The invariant solver calculates a positive scaled input requirement below one whole input token.
descale(..., 1e36) floors the raw input to 0.
The hook burns 0.5e18 output claims and mints 0 input claims.
The attacker receives 0.5e18 output for zero input.


## Recommendation
Use protocol-favorable rounding when converting exact-output input requirements from scaled units back to raw token units.