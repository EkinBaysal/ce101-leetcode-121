# CE101 - LeetCode 121: Best Time to Buy and Sell Stock

## Problem Description
Given an array `prices` where `prices[i]` is the price of a given stock on the `i`-th day, find the maximum nonnegative profit achievable by choosing a single day to buy one stock and choosing a later day to sell that stock. If no profit can be achieved, return `0`.

- **Problem Link:** https://leetcode.com/problems/best-time-to-buy-and-sell-stock/

## Compilation & Execution (GCC - C99)
Compile and run each implementation using GCC:

```bash
# Original O(n^2) time, O(n) space version
gcc -std=c99 -Wall -Wextra original.c -o original
./original        # Linux/macOS
original.exe      # Windows

# Optimized O(n) time, O(1) space version
gcc -std=c99 -Wall -Wextra optimized_time.c -o optimized_time
./optimized_time  # Linux/macOS
optimized_time.exe # Windows

# Space-optimized version (same optimal single-pass implementation)
gcc -std=c99 -Wall -Wextra optimized_space.c -o optimized_space
./optimized_space  # Linux/macOS
optimized_space.exe # Windows
Tests
Both the starter and optimized versions were tested on the default test cases:

prices1 = {7, 1, 5, 3, 6, 4} -> Expected & Actual Output: 5

prices2 = {7, 6, 4, 3, 1} -> Expected & Actual Output: 0
File Inventory
original.c — Starter O(n^2) time, O(n) auxiliary space implementation.
optimized_time.c — Single-pass O(n) time, O(1) auxiliary space implementation.
optimized_space.c — Same optimal O(n) time, O(1) auxiliary space implementation.
report.pdf — Written report containing answers to Q1–Q5, trace table, complexity comparison, screenshots, and AI usage disclosure.
screenshots/test_original.png — Terminal screenshot showing GCC compilation and execution output for original.c.
README.md — Project overview, build commands, tests, and file inventory.

