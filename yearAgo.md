**USAGE:** yearAgo(symbol, quarter)

**MODULE:** [pyiex_earnings](https://github.com/JamesPaulKnox/PyIEX/wiki/pyiex_earnings)

**DESCRIPTION:** Represents the EPS of the quarter a year ago

**EXAMPLE:**
```
import pyiex_earnings

print("Info from the most-recent quarter:")
print(pyiex_earnings.yearAgo("aapl", 0))

print("Info from the previous 4 quarters")
print(pyiex_earnings.yearAgo("aapl"))
```

**RETURNS:**
```
Info from the most-recent quarter:
{u'Q3 2018': 1.67}
Info from the previous 4 quarters:
{u'Q4 2017': 1.67, u'Q2 2018': 2.1, u'Q1 2018': 3.36, u'Q3 2018': 1.67}
```

**NOTE: The quarter it outputs is one year ahead of the EPS its paired with. It's the way I get it from
the API and I'd really prefer to maintain as many braincells as possible.**