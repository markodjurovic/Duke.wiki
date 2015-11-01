# Modes
Besides regular Duke mode which uses Bayeses computation of relations between items' properties, here there two modes more:

* Linear
In linear mode property compare will return value fallowing formula:
`finalResult = result * (high - low) + low`

where result is result of comparator you are using, and high and low are values specified in your Duke configuration file


* Regression