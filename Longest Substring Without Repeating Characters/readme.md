🧵 Longest Substring Without Repeating Characters


"Why use one pointer when two will do... eventually?" — Me, avoiding Sliding Window



📌 Problem

Given a string s, find the length of the longest substring without repeating characters.

Example:

Input:  s = "abcabcbb"
Output: 3   ("abc")


🐢 My Approach: Brute Force

Full disclosure — I know Sliding Window is the "optimal" way to solve this. I tried it, and honestly, it didn't click for me yet. Instead of faking my way through code I didn't fully understand, I went with Brute Force, because I wanted a solution I could actually explain, not just copy-paste.

How it works:


For every starting index i, expand a window to the right using a set.
Keep adding characters until we hit a duplicate.
Track the max window size seen so far.
Reset and try the next starting index.


Basically: check every possible substring, the honest way. 💪

pythonclass Solution:
    def lengthOfLongestSubstring(self, s: str) -> int:
        max_length = 0
        for i in range(len(s)):
            seen = set()
            for j in range(i, len(s)):
                if s[j] in seen:
                    break
                seen.add(s[j])
                max_length = max(max_length, j - i + 1)
        return max_length


⏱️ Complexity

ComplexityTimeO(n²) — outer loop restarts the scan for every starting indexSpaceO(min(n, charset size)) — the seen set


🎯 Why Post a Brute-Force Solution?

Because growth isn't linear (unlike the ideal solution 😅). Posting the approach I actually understood and built myself says more about where I am than pasting an O(n) solution I memorized without grasping it.

Next up: Revisiting Sliding Window until it clicks — and updating this repo with an O(n) version once it does. Watch this space. 🚀


🏷️ Tags

#LeetCode #DSA #Python #BruteForce #LearningInPublic