Megapot
<br>[Contest Details](https://code4rena.com/audits/2025-11-megapot)  

[M-01] `emergencyRefundTickets` uses mutable `referralFee` instead of snapshotted value, allowing incorrect refunds after fee changes

 ## Finding Description

emergencyRefundTickets() computes refund amounts using the current global referralFee value rather than the referralFee that was in effect when the ticket was purchased. The contract does not snapshot the fee per ticket or per drawing. This allows the owner (or admin) to change referralFee after purchases and before emergency refunds, causing refund amounts for already-purchased tickets to be recalculated under new terms.

emergencyRefundTickets (refund calculation):

```
uint256 refundAmount = ticketInfo.referralScheme == bytes32(0)
    ? drawingState[ticketInfo.drawingId].ticketPrice 
    : drawingState[ticketInfo.drawingId].ticketPrice * (PRECISE_UNIT - referralFee) / PRECISE_UNIT;
```

buyTickets (purchase path and what is recorded at buy time):

```
DrawingState storage currentDrawingState = drawingState[currentDrawingId];
uint256 ticketsValue = numTicketsBought * currentDrawingState.ticketPrice;
(uint256 referralFeeTotal, bytes32 referralSchemeId) = _validateAndTrackReferrals(_referrers, _referralSplit, ticketsValue);
usdc.safeTransferFrom(msg.sender, address(this), ticketsValue);
ticketIds = _validateAndStoreTickets(currentDrawingState, _tickets, _recipient, referralSchemeId, _source);
currentDrawingState.lpEarnings += ticketsValue - referralFeeTotal;
```

_validateAndTrackReferrals uses global referralFee at purchase time to compute per-referrer allocations:

```
referralFeeTotal = _ticketsValue * referralFee / PRECISE_UNIT;
uint256 referrerFee = referralFeeTotal * _referralSplit[i] / PRECISE_UNIT;
referralFees[_referrers[i]] += referrerFee;
```

mintTicket (ticket storage — no referralFee snapshot):

```
tickets[_ticketId] = TrackedTicket({
    drawingId: _drawingId,
    packedTicket: _packedTicket,
    referralScheme: _referralScheme
});
```

At purchase time the contract credits referralFees[referrer] according to the then-current referralFee. However, the refund path recomputes the buyer’s refund later using the current referralFee. Because the buy-time referrer credits are stored independently and not tied to the refund calculation, changing referralFee later yields inconsistent outcomes

## Impact

User loss: Owner increases referralFee after purchases. Refunded buyers receive smaller refunds than they reasonably expect (they paid under earlier terms), resulting in direct funds loss to users.