# Bitwise Asset Management - Presentation to the U.S. Securities and Exchange Commission
It claims 95% of the reported Bitcoin trade volume is fake.

* Full Report of the above topic: https://www.sec.gov/comments/sr-nysearca-2019-01/srnysearca201901-5164833-183434.pdf
* An Interview about the report on Youtube: https://www.youtube.com/watch?v=bPA79Swcz7k&t=364s


# BitExTract: Interactive Visualization for Extracting Bitcoin Exchange Intelligence

April 19, 2019

* Paper Link: http://vis.cse.ust.hk/groups/finvis/paper/bitextract.pdf
* Conference Presentation Video: https://vimeo.com/300472326
* Demo Video: https://www.youtube.com/watch?v=gVgO03qRAlI
* Online demo: not found...

Instead of the Bitcoin transaction log, this paper focuses on the **relationship between Bitcoin exchanges**. Given a time period, it shows

1) the connections between one exchange and another;
2) how the historical ranking of one exchange changes over time;
3) how many bitcoins it sends to and receives from other exchanges.

# Bitcoin Client

You need a Bitcoin client to download Bitcoin blocks or transaction logs and to pay others. Sometimes it is called Bitcoin wallet.

* Full client: [Bitcoin Core](https://bitcoincore.org/). The information of all full blocks is said to be more than **200 GB**, which is not affordable to my poor MacBook 2015.

* Light client: [Bitcoinj](https://bitcoinj.github.io/) seems to be the right one. It's in Java, it's light and it's powerful. It provides examples of block downloading and so on. Perhaps it is more suitable for Bitcoin data analysis purpose.