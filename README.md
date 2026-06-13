Bear and Steady Gene
Problem Statement

A gene string consists of the characters A, C, G, and T. A gene is called steady if each character appears exactly n/4 times, where n is the length of the string.

You can replace one substring with another string of the same length. Find the minimum length substring that must be replaced to make the gene steady.

Approach
Count the frequency of each character.
Identify characters occurring more than n/4 times.
Use a Sliding Window (Two Pointers) to find the smallest substring containing all excess characters.
Continuously shrink the window whenever the remaining characters outside the window satisfy the steady condition.
Algorithm
Calculate the target frequency: target = n / 4.
Move the right pointer and decrease the count of characters inside the window.
When all character counts outside the window are less than or equal to target, try shrinking the window from the left.
Store the minimum valid window length.
Complexity
Time Complexity: O(n)
Space Complexity: O(1)
Example

Input

8
GAAATAAA

Output

5
Key Concept

The minimum substring to replace is the smallest window that covers all extra occurrences of characters exceeding their required frequency. Using a sliding window allows this to be found efficiently in linear time.
