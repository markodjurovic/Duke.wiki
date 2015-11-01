# Modes
Besides regular Duke mode which uses Bayeses computation of relations between items' properties, here there two modes more:

* Linear
In linear mode property compare will return value fallowing formula:
`finalResult = result * (high - low) + low`

where result is result of comparator you are using, and high and low are values specified in your Duke configuration file.
Final similarity result of two items is sum of property comparison results, normalized to range [0..1].


* Regression

In regression mode property compare result is value of formula:
`finalResult = result * high`

where parameters are same as above.
Final similarity result is sum of each property compare result + intercept value.
This is useful when you get your coefficients by linear regression of some training data.
Intercept value is specified in duke configuration file by e.g.:
`<property intercept="true">
            <name>interceptValue</name>
            <comparator>co.ray.recommpoc.similarity.Duke.ActorComparator</comparator>
            <low>0.0</low>
            <high>0.46</high>	    
</property>`

where intercept value in formula is represented with high node value of property configuration. Default intercept value is 0.