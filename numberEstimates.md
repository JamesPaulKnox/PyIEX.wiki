**USAGE:** numberEstimates(symbol, quarter)

**MODULE:** [pyiex_earnings](https://github.com/JamesPaulKnox/PyIEX/wiki/pyiex_earnings)

**DESCRIPTION:** Number of estimates for the period

**EXAMPLE:**
```
import pyiex_earnings

print("Info from the most-recent quarter:")
print(pyiex_earnings.numberEstimates("aapl", 0))

print("Info from the previous 4 quarters")
print(pyiex_earnings.numberEstimates("aapl"))
```

**RETURNS:**
```
Info from the most-recent quarter:
{u'Q3 2018': 10}
Info from the previous 4 quarters
{u'Q4 2017': 10, u'Q2 2018': 10, u'Q1 2018': 9, u'Q3 2018': 10}
```
