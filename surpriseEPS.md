**USAGE:** surpriseEPS(symbol, quarter)

**MODULE:** [pyiex_earnings](https://github.com/JamesPaulKnox/PyIEX/wiki/pyiex_earnings)

**DESCRIPTION:** Dollar amount of EPS surprise for the period

**EXAMPLE:**
```
import pyiex_earnings

print("Info from the most-recent quarter:")
print(pyiex_earnings.surpriseEPS("aapl", 0))

print("Info from the previous 4 quarters")
print(pyiex_earnings.surpriseEPS("aapl"))
```

**RETURNS:**
```
Info from the most-recent quarter:
{u'Q3 2018': 0.17}
Info from the previous 4 quarters:
{u'Q4 2017': 0.2, u'Q2 2018': 0.04, u'Q1 2018': 0.07, u'Q3 2018': 0.17}
```