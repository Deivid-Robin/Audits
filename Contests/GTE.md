GTE
 <br>[Contest Details](https://code4rena.com/audits/2025-08-gte-perps-and-launchpad)  

 [M-01] Incomplete Fulfillment on Graduation Allows Users to Receive Fewer Tokens Than Requested

 ## Finding Description

 The Launchpad.buy() function guarantees that purchases either respect the user’s maxAmountInQuote or revert if slippage tolerance is exceeded. However, this invariant breaks during the graduation phase when liquidity shifts from the bonding curve into an AMM pool.

Relevant code path:

From function buy

    (amountOutBaseActual, data.active) = _checkGraduation(buyData.token, data, buyData.amountOutBase);

        amountInQuote = data.curve.buy(buyData.token, amountOutBaseActual);

        if (data.active && amountInQuote == 0) revert DustAttackInvalid();
        if (amountInQuote > buyData.maxAmountInQuote) revert SlippageToleranceExceeded();

        buyData.token.safeTransfer(buyData.recipient, amountOutBaseActual);
        address(data.quote).safeTransferFrom(buyData.account, address(this), amountInQuote);

        _emitSwapEvent({
            account: buyData.account,
            token: buyData.token,
            baseAmount: amountOutBaseActual,
            quoteAmount: amountInQuote,
            isBuy: true,
            curve: data.curve
        });

        // If graduated, handle AMM setup and remaining swap
        if (!data.active) {
            (amountOutBaseActual, amountInQuote) = _graduate(buyData, pair, data, amountOutBaseActual, amountInQuote);
        }
    }
Inside _graduate(), the protocol attempts to complete the user’s order with a swap:


        uint256 additionalQuote = _createPairAndSwapRemaining({
            token: buyData.token,
            pair: pair,
            data: data,
            remainingBase: buyData.amountOutBase - amountOutBaseActual,
            remainingQuote: buyData.maxAmountInQuote - amountInQuote,
            recipient: buyData.recipient
        });

        finalAmountInQuote = amountInQuote + additionalQuote;
        finalAmountOutBaseActual = additionalQuote > 0 ? buyData.amountOutBase : amountOutBaseActual;
    }
If _swapRemaining(), _createPairAndSwapRemaining() fails or liquidity is insufficient, finalAmountOutBaseActual falls back to the partial curve fill only. No revert occurs, leaving the user with fewer base tokens than requested.

## Impact:

Users can unintentionally receive less than their amountOutBase target.

Recommended mitigation steps
 
Revert the transaction if the full amountOutBase cannot be delivered.

Example fix:

if (finalAmountOutBaseActual < buyData.amountOutBase) {
    revert SlippageToleranceExceeded();
}

## Proof of Concept

Add this import to the top of the contract:

import {ILaunchpad} from "contracts/launchpad/interfaces/ILaunchpad.sol";

Add this just before the test_submission validity;

address internal alice;
Then paste the following into test/c4-poc/PoCLaunchpad.t.sol

 function test_submissionValidity() public {
 alice = vm.addr(1);
    vm.label(alice, "alice");

    // Give Alice a huge balance of the quote asset
    deal(address(quoteToken), alice, type(uint256).max / 2);

    vm.prank(alice);
    address token = launchpad.launch("BugToken", "BUG", "ipfs://bug");

    vm.startPrank(alice);
    quoteToken.approve(address(launchpad), type(uint256).max);

    // Alice requests slightly more than bonding supply
    uint256 requestedBase = launchpad.BONDING_SUPPLY() + 1e18;
    uint256 maxQuote = 1e27;

    ILaunchpad.BuyData memory b = ILaunchpad.BuyData({
        account: alice,
        token: token,
        recipient: alice,
        amountOutBase: requestedBase,
        maxAmountInQuote: maxQuote
    });

    // Execute buy
    (uint256 receivedBase, uint256 paidQuote) = launchpad.buy(b);
    vm.stopPrank();

    emit log_named_uint("Requested base", requestedBase);
    emit log_named_uint("Received base", receivedBase);
    emit log_named_uint("Paid quote", paidQuote);

    assertLt(receivedBase, requestedBase, "Graduation gave less base than requested");
}
}
The output of the test:


Ran 1 test for test/c4-poc/PoCLaunchpad.t.sol:PoCLaunchpad
```
[PASS] test_submissionValidity() (gas: 4262102)
Logs:
  Requested base: 800000001000000000000000000
  Received base: 800000000000000000000000000
  Paid quote: 40000000000000000000
  ```