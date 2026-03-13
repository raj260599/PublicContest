                                ## Issue 1

## Title 

Post-Bonding FeeShare Cleanup Failure Due to Faulty `endRewards()` Trigger Condition

## Description

After bonding concludes in the Launchpad protocol, the LaunchToken contract fails to properly deactivate the rewards pool when all fee shares are exhausted.

This is caused by a faulty condition in the `_decreaseFeeShare()` function, which prevents `endRewards()` from being called post-bonding.

As a result, the rewards pool remains silently active, leading to stale state, misaligned accounting, and potential downstream failures.

Flow Overview:

=> Bonding Phase:

Users bond quote tokens to receive LaunchToken.

`increaseFeeShare()` is triggered, tracking bonding shares.

`Distributor.increaseStake()` records stake for rewards.

=> Graduation:

Bonding ends when full supply is sold.

`LaunchToken.unlock()` is called → `unlocked = true`.

200M tokens are transferred to UniswapV2Pair via addLiquidity.

No `increaseFeeShare()` is triggered for the pair (expected).

=> Post-Bonding Transfers:

=> Users transfer their LaunchToken to others.

`decreaseFeeShare()` is triggered.

`Distributor.decreaseStake()` is called.

Bonding shares are reduced → `totalFeeShare == 0`.

=> Expected Behavior:

When `totalFeeShare == 0`, the system should call `_endRewards()` to deactivate the pool.

=> Actual Behavior:

The condition in `LaunchToken._decreaseFeeShare()` is:

```javascript
if (totalFeeShare == 0 && !unlocked) _endRewards();
```

Since `unlocked == true` post-bonding, the condition fails.

`_endRewards()` is never called.

FeeShareConcluded event is never emitted.

## Root Cause

The condition:

```javascript
if (totalFeeShare == 0 && !unlocked) _endRewards();
```

It is logically incorrect. It assumes that rewards should only be ended before bonding unlocks. However, bonding unlocks before liquidity is added and before fee shares are exhausted. This causes the cleanup logic to be permanently skipped.

## Impact

1. Stale Rewards Pool: The pool remains active even when no one is eligible for rewards.

2. Silent Failure: No errors or alerts are triggered, making it hard to detect.

3. Misaligned Accounting: Future reward calculations may be incorrect.

4. Blocked Launches: Residual state may interfere with new launches or staking logic.

5. Security Risk: If future logic depends on endRewards() having been called, it may behave unpredictably

## Recommended Mitigation:

Option 1: Update the condition in `_decreaseFeeShare()`:

```javascript
if (totalFeeShare == 0) _endRewards();
Or explicitly call endRewards() during graduation:

function _graduate(...) internal {
    ...
    LaunchToken(token).endRewards();
}
```

Or introduce a bondingEnded flag:

Set it during graduation

Use it to trigger cleanup when totalFeeShare == 0

## Proof of Concept

Put this runnable code with added imports in `PocLaunchpad.t.sol`, so replace `PocLaunchpad.t.sol` with this:

```javascript
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

import {LaunchpadTestBase} from "./LaunchpadTestBase.sol";
import {LaunchToken} from "contracts/launchpad/LaunchToken.sol";
import "contracts/launchpad/Launchpad.sol";
import {ILaunchpad} from "contracts/launchpad/interfaces/ILaunchpad.sol";
import {IOperatorPanel} from "contracts/utils/interfaces/IOperatorPanel.sol";
import {SpotOperatorRoles} from "contracts/utils/OperatorPanel.sol";
import {ERC20} from "lib/solady/src/tokens/ERC20.sol";
import {IGTELaunchpadV2Pair} from "contracts/launchpad/uniswap/interfaces/IGTELaunchpadV2Pair.sol";
import {IUniswapV2Router01} from "contracts/launchpad/uniswap/interfaces/IUniswapV2Router01.sol";
import {IUniswapV2Factory} from "lib/gte-univ2/src/core/interfaces/IUniswapV2Factory.sol";
import {ERC20Harness} from "../harnesses/ERC20Harness.sol";
import {Distributor} from "contracts/launchpad/Distributor.sol";
import {LaunchToken} from "contracts/launchpad/LaunchToken.sol";
import "contracts/launchpad/libraries/RewardsTracker.sol";
import "forge-std/Vm.sol";
import "forge-std/console.sol";

contract PoCLaunchpad is LaunchpadTestBase{
    /**
     * PoC can utilize the following variables to access the relevant contracts:
     * - factory: ERC1967Factory.sol 
     * - launchpad: Launchpad.sol
     * - distributor: Distributor.sol
     * - curve: SimpleBondingCurve.sol
     * - launchpadLPVault: LaunchpadLPVault.sol
     * - quoteToken: Quote token used in Launchpad system
     * - uniV2Router: Uniswap V2 Router used in Launchpad system
     */

    function test_submissionValidity() external {}

    function test_endRewardsNotCalledAfterBondingEvenWhenFeeShareZero() external {
        address token = _launchToken();

        // Give user enough quote tokens to complete bonding
        quoteToken.mint(user, 100e18);
        vm.prank(user);
        quoteToken.approve(address(launchpad), type(uint256).max);

        // Buy full bonding supply to trigger graduation
        vm.prank(user);
        launchpad.buy(ILaunchpad.BuyData({
            account: user,
            token: token,
            recipient: user,
            amountOutBase: 800_000_000e18,
            maxAmountInQuote: type(uint256).max
        }));

        // Confirm bonding is over
        assertTrue(LaunchToken(token).unlocked());

        // Record logs to inspect emitted events
        vm.recordLogs();

        // Transfer all LaunchToken from user to sink
        address bob = makeAddr("bob");
        vm.label(bob, "bob");
        uint256 balance = LaunchToken(token).balanceOf(user);
        vm.prank(user);
        LaunchToken(token).transfer(bob, balance);

        // Confirm bondingShare and totalFeeShare are zero
        assertEq(LaunchToken(token).bondingShare(user), 0);
        assertEq(LaunchToken(token).totalFeeShare(), 0);

        // Check logs for FeeShareConcluded event
        Vm.Log[] memory logs = vm.getRecordedLogs();
        bytes32 expectedEventSig = keccak256("FeeShareConcluded(uint256,uint256)");
        bool found = false;
        for (uint256 i = 0; i < logs.length; i++) {
            if (logs[i].topics[0] == expectedEventSig) {
                found = true;
                break;
            }
        }

        // Assert that endRewards was NOT called
        assertFalse(found, "endRewards() was incorrectly triggered post-bonding");
    }
}
```

POC explanation:

Completes bonding and triggers graduation

Transfers all LaunchToken from bonding participants

Confirms totalFeeShare == 0

Confirms LaunchToken.unlocked() == true

Verifies that FeeShareConcluded is not emitted

This proves that _endRewards() is never called, even when it should be.

## Links to affected code

https://github.com/code-423n4/2025-08-gte-perps/blob/main/contracts/launchpad/LaunchToken.sol#L147



                            Issue 2

## Title

Distributor Sends Unstaked LaunchToken to `LaunchToken` Contract Instead of User

Description:

This vulnerability occurs when LaunchToken is used as a reward asset in `Distributor.addRewards()` after bonding has completed.

The system unintentionally triggers an unstaking flow that misroutes reward tokens and causes a hard revert.

=> Flow Breakdown

A user calls `Distributor.addRewards()` with `LaunchToken` as the reward asset.

Internally, this calls `LaunchToken.transferFrom(user, distributor, amount)`.

`LaunchToken._beforeTokenTransfer()` is triggered, which calls `_decreaseFeeShares(user, amount)`.

`_decreaseFeeShares()` reduces the user’s bonding share and calls `Launchpad.decreaseStake(user, amount)`.

`Launchpad.decreaseStake()` calls `Distributor.decreaseStake(msg.sender, user, amount)`  where, `msg.sender == LaunchToken`.

Inside `Distributor.decreaseStake()`, the system calculates pending rewards and calls `_distributeAssets()`.

`_distributeAssets()` sends:

```javascript
base.safeTransfer(msg.sender, baseAmount);
```

→ This attempts to send baseAmount of LaunchToken to the LaunchToken contract itself.

The Distributor does not hold enough LaunchToken to complete this transfer, causing a revert:

InsufficientBalance() → TransferFailed() → TransferFromFailed()

This flow is triggered even though the user is not explicitly unstaking or claiming rewards — they are simply adding LaunchToken as a reward asset.

## Root Cause

`_distributeAssets()` uses `msg.sender` as the recipient of unstaked tokens.

- In this flow, `msg.sender == LaunchToken`, not the user.

- The Distributor attempts to send tokens to `LaunchToken`, which is not designed to receive them.

The Distributor lacks sufficient balance, causing a revert.

## Impact:

1. Reward flow breaks: Adding LaunchToken as a reward causes revert.

2. Silent stake loss: User’s bonding share is reduced even without claiming.

3. No recovery path: Tokens are not returned, and the revert halts execution.

4. Protocol fragility: Launchpad’s post-bonding state is not accounted for.

5. Loss of trust: Users may lose confidence in staking and reward mechanisms.\

Severity: High

-> This vulnerability breaks core staking and reward logic, causes irreversible stake loss, and blocks reward claiming. It affects any protocol using LaunchToken as a reward asset after bonding ends.

## Recommended Mitigation:

Option 1: Fix recipient in `_distributeAssets()`

Replace:

```javascript
base.safeTransfer(msg.sender, baseAmount);
```

With:

```javascript
base.safeTransfer(buyData.recipient, baseAmount);
```

Where account is the original staker (the user).

Option 2: Add validation in `addRewards()`

Prevent LaunchToken from being used as a reward asset post-bonding unless explicitly supported.

Option 3: Patch `_beforeTokenTransfer()` in `LaunchToken`

Skip fee share logic if:

`msg.sender == distributor && unlocked == true or false`

## Proof of Concept

Update `PocLaunchpad.t.sol` with this

```javascript
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

import {LaunchpadTestBase} from "./LaunchpadTestBase.sol";
import {LaunchToken} from "contracts/launchpad/LaunchToken.sol";
import "contracts/launchpad/Launchpad.sol";
import {ILaunchpad} from "contracts/launchpad/interfaces/ILaunchpad.sol";
import {IOperatorPanel} from "contracts/utils/interfaces/IOperatorPanel.sol";
import {SpotOperatorRoles} from "contracts/utils/OperatorPanel.sol";
import {IERC20} from "lib/openzeppelin-contracts/contracts/token/ERC20/IERC20.sol";
import {IUniswapV2Pair} from "contracts/launchpad/interfaces/IUniswapV2Pair.sol";
import {ERC20Harness} from "../harnesses/ERC20Harness.sol";
import {Distributor} from "contracts/launchpad/Distributor.sol";
import {LaunchToken} from "contracts/launchpad/LaunchToken.sol";
import "contracts/launchpad/libraries/RewardsTracker.sol";
import "forge-std/Vm.sol";
import "forge-std/console.sol";

contract PoCLaunchpad is LaunchpadTestBase{
    /**
     * PoC can utilize the following variables to access the relevant contracts:
     * - factory: ERC1967Factory.sol 
     * - launchpad: Launchpad.sol
     * - distributor: Distributor.sol
     * - curve: SimpleBondingCurve.sol
     * - launchpadLPVault: LaunchpadLPVault.sol
     * - quoteToken: Quote token used in Launchpad system
     * - uniV2Router: Uniswap V2 Router used in Launchpad system
     */

     function test_submissionValidity() external {
    // function test_addRewardsWithLaunchTokenTriggersUnintendedUnstaking() external {
        address token = _launchToken();

        vm.startPrank(user);
        quoteToken.mint(user, 100e18); // give user quoteToken
        quoteToken.approve(address(launchpad), type(uint256).max);

        ILaunchpad.BuyData memory buyData = ILaunchpad.BuyData({
            account: user, 
            token: token,
            recipient: user,
            amountOutBase: 800_000_000e18,
            maxAmountInQuote: type(uint256).max
        });

        launchpad.buy(buyData);

        quoteToken.approve(address(distributor), type(uint256).max);

        // Expect revert due to misdirected transfer and insufficient balance
        vm.expectRevert("TransferFromFailed()");

        IDistributor(distributor).addRewards(
            token,
            address(quoteToken),
            10e18,
            10e18
        );

        vm.stopPrank();
    }
}
```

## Links

https://github.com/code-423n4/2025-08-gte-perps/blob/main/contracts/launchpad/Distributor.sol#L170