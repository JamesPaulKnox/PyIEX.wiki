**USAGE:** fiscalEnd(symbol, quarter)

**MODULE:** [pyiex_earnings](https://github.com/JamesPaulKnox/PyIEX/wiki/pyiex_earnings)

**DESCRIPTION:** Date representing the company fiscal quarter end YYYY-MM-DD

**EXAMPLE:**
```
import pyiex_earnings

print("Info from the most-recent quarter:")
print(pyiex_earnings.fiscalEnd("aapl", 0))

print("Info from the previous 4 quarters")
print(pyiex_earnings.fiscalEnd("aapl"))
```

**RETURNS:**
```
Info from the most-recent quarter:
{u'Q3 2018': u'2018-06-30'}
Info from the previous 4 quarters:
{u'Q4 2017': u'2017-09-30', u'Q2 2018': u'2018-03-31', u'Q1 2018': u'2017-12-31', u'Q3 2018': u'2018-06-30'}
```