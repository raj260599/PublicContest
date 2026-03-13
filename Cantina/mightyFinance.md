## Title

In `setReward()` function `block.timestamp` is used instead of `startTime` at `lastUpdate` Time

## Summary
A short summary of the issue, keep it brief.

In the `setReward()` function, the contract mistakenly sets `lastUpdateTime` to `block.timestamp` instead of `startTime. 
This causes rewards to be distributed for a period during which no rewards were actually scheduled.

## Root Cause

The issue stems from how `setReward()` handles reward scheduling. The contract allows the owner to configure rewards for either the present or a future time.

However, when a reward is scheduled to begin in the future, the system incorrectly sets `rewardData[rewardToken].lastUpdateTime` to the current `block.timestamp` rather than the intended `startTime`.

## Exploit Scenario

For simplicity, time is expressed in hours.

1. At 1 PM, Alice deposits 5e18 tokens into the staking contract.

2. The owner configures a new reward for `rewardToken`, distributing 100e18 tokens between 2 PM and 6 PM (a duration of 4 hours).This sets the `rewardRate` to 25e18 tokens/hour. However, the contract sets lastUpdateTime to 1 PM instead of 2 PM.

3. The reward program is not supposed to begin until 2 PM, so Alice should not earn any rewards before that.

4. Due to the incorrect timestamp, Alice ends up receiving rewards from 1 PM to 2 PM, even though no rewards should be issued during that window.

## Impact

Stakers can unintentionally receive rewards for time periods prior to the official start of a reward schedule. In this case, Alice earns an extra hour’s worth of rewards that were never meant to be distributed.

## Suggested Fix

Update the logic in `setReward()` to assign `lastUpdateTime` as `startTime` when the reward begins in the future, instead of using the current block timestamp.

```diff
function setReward(address rewardToken, uint256 startTime, uint256 endTime,uint256 totalRewards)
public
onlyOwner
nonReentrant
updateReward(address(0))
{
...
startTime = Math.max(block.timestamp, startTime);
rewardData[rewardToken].startTime = startTime;
rewardData[rewardToken].endTime = endTime;
- rewardData[rewardToken].lastUpdateTime = block.timestamp;
+ rewardData[rewardToken].lastUpdateTime = startTime;
}
…