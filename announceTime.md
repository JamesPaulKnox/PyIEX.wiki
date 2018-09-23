**USAGE:** announceTime(symbol, quarter)

**MODULE:** [pyiex_earnings](https://github.com/JamesPaulKnox/PyIEX/wiki/pyiex_earnings)

**DESCRIPTION:** Time of earnings announcement.
+ BTO (Before open)
+ DMT (During trading)
+ AMC (After close)

**EXAMPLE:**
```
import pyiex_earnings

print("Info from the most-recent quarter:")
print(pyiex_earnings.announceTime("aapl", 0))

print("Info from the previous 4 quarters")
print(pyiex_earnings.announceTime("aapl"))
```

**RETURNS:**
```
Info from the most-recent quarter:
{u'Q3 2018': u'AMC'}
Info from the previous 4 quarters
{u'Q4 2017': u'AMC', u'Q2 2018': u'AMC', u'Q1 2018': u'AMC', u'Q3 2018': u'AMC'}
```
