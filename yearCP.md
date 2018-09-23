**USAGE:** yearCP(symbol, quarter)

**MODULE:** [pyiex_earnings](https://github.com/JamesPaulKnox/PyIEX/wiki/pyiex_earnings)

**DESCRIPTION:** Represents the percent difference between the quarter a year ago actualEPS and current period actualEPS.

**EXAMPLE:**
```
import pyiex_earnings

print("Info from the most-recent quarter:")
print(pyiex_earnings.yearCP("aapl", 0))

print("Info from the previous 4 quarters")
print(pyiex_earnings.yearCP("aapl"))
```

**RETURNS:**
```
Info from the most-recent quarter:
{u'Q3 2018': 0.40119760479041916}
Info from the previous 4 quarters:
{u'Q4 2017': 0.23952095808383228, u'Q2 2018': 0.29999999999999993, u'Q1 2018': 0.15773809523809532, u'Q3 2018': 0.40119760479041916}
```