This module pulls EPS (Earnings Per Share) data from IEX for the previous 4 quarters. All functions take two arguments: symbol and quarter.
+ **Symbol** means the symbol/ticker for the company you would like information about (e.g. "aapl" for Apple Inc.)
+ **Quarter** is _optional_. If you do not specify a quarter, you will receive information for the 4 most recent quarters. If you want only one quarter's information, give it a number from 0 to 3. Entering 0 will return the _most recent_ quarter's information, entering 3 will return the fourth most recent quarter (i.e. Information from this time last year.)

In addition, this module includes a generic function. It's _probably not that useful_ and only exists to reduce the number of lines in the module by an order of magnitude. If you _really_ want to use it, it's easily accessible and only takes one additional argument. Usage and more information is documented below under "general(key, symbol, quarter)".

- [actualEPS(symbol, quarter)](https://github.com/JamesPaulKnox/PyIEX/wiki/actualEPS)
- [consensusEPS(symbol, quarter)](https://github.com/JamesPaulKnox/PyIEX/wiki/consensusEPS)
- [estimatedEPS(symbol, quarter)](https://github.com/JamesPaulKnox/PyIEX/wiki/estimatedEPS)
- [announceTime(symbol, quarter)](https://github.com/JamesPaulKnox/PyIEX/wiki/announceTime)
- [numberEstimates(symbol, quarter)](https://github.com/JamesPaulKnox/PyIEX/wiki/numberEstimates)
- [surpriseEPS(symbol, quarter)](https://github.com/JamesPaulKnox/PyIEX/wiki/surpriseEPS)
- [reportDate(symbol, quarter)](https://github.com/JamesPaulKnox/PyIEX/wiki/reportDate)
- [fiscalEnd(symbol, quarter)](https://github.com/JamesPaulKnox/PyIEX/wiki/fiscalEnd)
- [yearAgo(symbol, quarter)](https://github.com/JamesPaulKnox/PyIEX/wiki/yearAgo)
- [yearCP(symbol, quarter)](https://github.com/JamesPaulKnox/PyIEX/wiki/yearCP)
- [estCP(symbol, quarter)](https://github.com/JamesPaulKnox/PyIEX/wiki/estCP)