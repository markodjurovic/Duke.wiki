Until (if ever) these features becomes part od Duke deuplication engine, you can use them from this fork.

Added features:

1. Ability to use linear properties values compare (if set in config) by using formula:
```
sim * (high - low) + low;
```
Also if this feature is turned on overrall similarity is calculated by formula:

```
retVal = prob / sumOfHighPropertyProbability;
```
where prob is sum of all similaritu values for each property, and sumOfHighPropertyProbability is sum of all high values for each property.

2. Ability to set in config possibility to avoid calculation item2 -> item1 if item1 -> item2 is already calculated (Instead n^2 calculations , to have (n * (n-1)) / 2 (binomial of n and 2) calculations

3. Different behaviour for properties which lookup value is set to "required'. So if in config there is:
```
<treatRequiredPropertiesAsFilter on="true" />
```
candidates found by properties which lookup cvalue is true, will be filtered and will only remain those candidates which required properties has same value as requirde properties of original item.


Configuration changes.
To turn on these new features in configuration is neccesary to set these flags:

```
<reverseOptimization on="true" />
<linearMode on="true" />
<treatRequiredPropertiesAsFilter on="true" />
```

In config file these flags should be set at begining.
