# Design Twitter

Question Link: https://neetcode.io/problems/design-twitter-feed/question
Solution Link: https://neetcode.io/solutions/design-twitter

## Pattern
Heap / K-Way Merge

## Core Idea
Treat each user’s tweets as a recency-ordered list, then use a heap to merge the latest tweets from the user and their followees until 10 tweets are collected.

## When To Use This Pattern
Use this when multiple individually ordered lists need to be merged, but you only need a small number of the most recent results.

## Algorithm
1. Store each user’s tweets with a timestamp and keep follow relationships in a hash set.
2. On `postTweet`, append `(time, tweetId)` to that user’s list.
3. On `getNewsFeed`, ensure the user is included in their own follow set.
4. Push the most recent tweet from each relevant user into a min-heap using the timestamp ordering NeetCode uses.
5. Repeatedly pop the most recent tweet, add its `tweetId` to the answer, and push the next older tweet from the same user if it exists.
6. Stop after 10 tweets or when the heap is empty.

## Why This Works
Each tweet list is already ordered by recency for a single user. The heap always exposes the most recent front item across all active lists, so repeated pop-and-push performs the same merge as sorting everything, but only for the tweets actually needed.

## Other Approaches
- Sorting: Gather all tweets from the user and every followee, sort them by timestamp, and return the first 10. This works but does unnecessary work when the tweet pool is large.

## Complexity
Time: O(f + 10 log f) for each `getNewsFeed()` call, where `f` is the number of followed users included in the merge
Space: O(T + F)

## Mistakes / Edge Cases
- The news feed must include the user’s own tweets, not just tweets from followees.
- Be careful with heap direction. In NeetCode’s heap solution, the timestamp ordering is set up so the most recent tweet is popped first.
- Do not allow explicit self-follow in `follow()`, even though feed-building may add the user internally.

