**USAGE:** consensusEPS(symbol, quarter)

**MODULE:** [pyiex_earnings](https://github.com/JamesPaulKnox/PyIEX/wiki/pyiex_earnings)

**DESCRIPTION:** Consensus EPS estimate trend for the period

**EXAMPLE:**
```
import pyiex_earnings

print("Info from the most-recent quarter:")
print(pyiex_earnings.consensusEPS("aapl", 0))

print("Info from the previous 4 quarters")
print(pyiex_earnings.consensusEPS("aapl"))
```

**RETURNS:**
```
Info from the most-recent quarter:
{u'Q3 2018': 2.17}
Info from the previous 4 quarters
{u'Q4 2017': 1.87, u'Q2 2018': 2.69, u'Q1 2018': 3.82, u'Q3 2018': 2.17}
```
