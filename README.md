Develops an algorithm for searching over Random Utility Representations with different levels of 'experimentation'.
Random Utility (Preference) Models over stochastic choice datasets of n alternatives have a maximum support of n!.
Often a random utility representation doesn't exist. So, suppose that one of the preference rankings within the maximum support is allowed to pick not only their
maximal alternative from the menu, but rather one of the top 'b' most preferred. 

This increases the flexibility over which the RUM with experimentation can fit the data. 

Algorithm:
1) Look for standard RUM representation (b = 1)
2) If fail, select at random a ranking preference over the set of alternatives and allow for (b=2) on that preference.
3) If fail, cycle through all preferences one at a time allowing b=2.
4) If fail, repeat with b=3
5) Continue

A representation is guaranteed to exist as b=n implies any choice for that ranking preference is permissible. The representation can therefore degenerately place full
support on this preference.
