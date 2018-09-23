**USAGE:** actualEPS(symbol, quarter)

**MODULE:** [pyiex_earnings](https://github.com/JamesPaulKnox/PyIEX/wiki/pyiex_earnings)

**DESCRPTION:** Actual earnings per share for the period

**EXAMPLE:**
```
import pyiex_earnings

print("Info from the most-recent quarter:")
print(pyiex_earnings.actualEPS("aapl", 0))

print("Info from the previous 4 quarters")
print(pyiex_earnings.actualEPS("aapl"))
```
**RETURNS:**
```
Info from the most-recent quarter:
{u'Q3 2018': 2.34}
Info from the previous 4 quarters
{u'Q4 2017': 2.07, u'Q2 2018': 2.73, u'Q1 2018': 3.89, u'Q3 2018': 2.34}
```
