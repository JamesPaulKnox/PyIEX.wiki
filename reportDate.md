**USAGE:** reportDate(symbol, quarter)

**MODULE:** [pyiex_earnings](https://github.com/JamesPaulKnox/PyIEX/wiki/pyiex_earnings)

**DESCRIPTION:** Expected earnings report date YYYY-MM-DD

**EXAMPLE:**
```
import pyiex_earnings

print("Info from the most-recent quarter:")
print(pyiex_earnings.reportDate("aapl", 0))

print("Info from the previous 4 quarters")
print(pyiex_earnings.reportDate("aapl"))
```

**RETURNS:**
```
Info from the most-recent quarter:
{u'Q3 2018': u'2018-07-31'}
Info from the previous 4 quarters:
{u'Q4 2017': u'2017-11-02', u'Q2 2018': u'2018-05-01', u'Q1 2018': u'2018-02-01', u'Q3 2018': u'2018-07-31'}
```