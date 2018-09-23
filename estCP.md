**USAGE:** estCP(symbol, quarter)

**MODULE:** [pyiex_earnings](https://github.com/JamesPaulKnox/PyIEX/wiki/pyiex_earnings)

**DESCRIPTION:** Represents the percent difference between the quarter a _year ago_ **actualEPS** and _current period_ **estimatedEPS**.

**EXAMPLE:**
```
import pyiex_earnings

print("Info from the most-recent quarter:")
print(pyiex_earnings.estCP("aapl", 0))

print("Info from the previous 4 quarters")
print(pyiex_earnings.estCP("aapl"))
```

**RETURNS:**
```
Info from the most-recent quarter:
{u'Q3 2018': 0.29940119760479045}
Info from the previous 4 quarters:
{u'Q4 2017': 0.11976047904191628, u'Q2 2018': 0.2809523809523809, u'Q1 2018': 0.1369047619047619, u'Q3 2018': 0.29940119760479045}
```