Given a string s consisting of only lowercase alphabets, for each index i in the string (0 ≤ i < n), find the first non-repeating character in the prefix s[0..i]. If no such character exists, use '#'.

Examples:
```
Input: s = "aabc"
Output: a#bb
Explanation: 
At i=0 ("a"): First non-repeating character is 'a'.
At i=1 ("aa"): No non-repeating character, so '#'.
At i=2 ("aab"): First non-repeating character is 'b'.
At i=3 ("aabc"): Non-repeating characters are 'b' and 'c'; 'b' appeared first, so 'b'.
```
```
Input: s = "bb" 
Output: "b#" 
Explanation: 
At i=0 ("b"): First non-repeating character is 'b'.
At i=1 ("bb"): No non-repeating character, so '#'.
```
Constraints:
1 ≤ s.size() ≤ 105

```cpp

class Solution {
  public:
    string firstNonRepeating(string &s) {
      int n = s.length();
        string unique = "";
        vector<int> cnt(26, 0);
        string ans;
        int nri = 0;
        
        for(int i = 0; i < n; i++) 
        {
            cnt[s[i] - 'a']++;
            
            if(cnt[s[i] - 'a'] == 1) {
                unique += s[i];
            }
            else
            {
                while(cnt[unique[nri] - 'a'] > 1 && nri < unique.length()) {
                    nri++;
                }
            }
            
            if(nri >= unique.length()) ans.push_back('#');
            else ans.push_back(unique[nri]);
            
        }
        
        return ans;
        
    }
};

```
