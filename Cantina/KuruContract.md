## Title

Inverted price comparison in `KuruForwarder::executePriceDependent` causes orders to trigger at the wrong market state

## Description

The boolean logic that checks whether a price-dependent request should execute is inverted relative to typical trade semantics.
For `isBelowPrice == true` the code checks `req.price < _currentBidPrice` (i.e. breakpoint < current), which executes when the market is above the user's breakpoint, the opposite of execute if price falls below breakpoint.

Similarly the `isBelowPrice == false` branch is also inverted.

## Root cause

A logic inversion in the require(...) comparison: the code uses < / > with (req.price, _currentBidPrice) in the wrong direction.

The intended semantics should use <= for “below” (current ≤ breakpoint) and >= for “above” (current ≥ breakpoint), and should also consider which market side (bid/ask/mid) is appropriate for the order type.

## Impact

1. Price-dependent orders (stop-loss, stop-entry) will execute at incorrect prices (often immediately or never), breaking user expectations and risk controls.

2. Users may buy at higher prices or sell at lower prices than intended — direct monetary loss.

3. Trading strategies dependent on these conditions will fail and cause loss of trust.

## Proof of Concept

=> Put following test into test file:

```javascript
function test_priceConditionTriggersExecutionCorrectly() public {
        // Setup: simulate a market with a bid price below the threshold
        uint256 fakeBidPrice = 80 * PRICE_PRECISION; // Market price = 80
        vm.mockCall(
            address(orderBook),
            abi.encodeWithSelector(IOrderBook.bestBidAsk.selector),
            abi.encode(fakeBidPrice, 0)
        );

        // User sets a threshold of 90, wants to buy if price is below
        uint256 userThresholdPrice = 90 * PRICE_PRECISION;
        bool isBelowPrice = true;
        uint256 privateKey = 0xA11CE;
        address signer = vm.addr(privateKey);

        KuruForwarder.PriceDependentRequest memory req = KuruForwarder.PriceDependentRequest({
            from: signer,
            market: address(orderBook),
            price: userThresholdPrice,
            value: 1 ether,
            nonce: 1,
            deadline: block.timestamp + 1000,
            isBelowPrice: isBelowPrice,
            selector: OrderBook.addBuyOrder.selector,
            data: abi.encode(userThresholdPrice, uint96(1), false)
        });

        // Sign the request
        bytes32 digest = computeDigest(req);
        (uint8 v, bytes32 r, bytes32 s) = vm.sign(privateKey, digest);
        bytes memory signature = abi.encodePacked(r, s, v);

        // Fund the contract
        vm.deal(address(this), 1 ether);

        // Execute and assert success
        bytes memory result = kuruForwarder.executePriceDependent{value: 1 ether}(req, signature);
        assertGt(result.length, 0, "Expected successful execution with non-empty return");
    }
```

## Recommanded Fix

Fix the predicate to reflect the signed intent:

```javascript
(uint256 _currentBidPrice,) = IOrderBook(req.market).bestBidAsk();
if (req.isBelowPrice) {
    require(_currentBidPrice < req.price, PriceDependentRequestFailed(_currentBidPrice, req.price));
} else {
    require(_currentBidPrice > req.price, PriceDependentRequestFailed(_currentBidPrice, req.price));
}
```
