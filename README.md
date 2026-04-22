# DAY-123 v   #include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    vector<string> twoEditWords(vector<string>& queries, vector<string>& dictionary) {
        vector<string> result;

        for (string &q : queries) {
            for (string &d : dictionary) {
                int diff = 0;
                for (int i = 0; i < q.size(); i++) {
                    if (q[i] != d[i]) diff++;
                    if (diff > 2) break; // stop early if more than 2 differences
                }
                if (diff <= 2) {
                    result.push_back(q);
                    break; // no need to check other dictionary words
                }
            }
        }

        return result;
    }
};
     and  class Solution {
public:
    vector<int> findMean(vector<int>& arr, vector<vector<int>>& queries) {
        int n = arr.size();
        vector<long long> prefix(n);
        prefix[0] = arr[0];
        for (int i = 1; i < n; i++) {
            prefix[i] = prefix[i-1] + arr[i];
        }

        vector<int> result;
        for (auto &q : queries) {
            int l = q[0], r = q[1];
            long long sum = prefix[r] - (l > 0 ? prefix[l-1] : 0);
            int len = r - l + 1;
            result.push_back(sum / len); // floor division
        }
        return result;
    }
};
