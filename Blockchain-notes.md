# Papers and reports

## Bitwise Asset Management - Presentation to the U.S. Securities and Exchange Commission
It claims 95% of the reported Bitcoin trade volume is fake.

* Full Report of the above topic: https://www.sec.gov/comments/sr-nysearca-2019-01/srnysearca201901-5164833-183434.pdf
* An Interview about the report on Youtube: https://www.youtube.com/watch?v=bPA79Swcz7k&t=364s


## BitExTract: Interactive Visualization for Extracting Bitcoin Exchange Intelligence

April 19, 2019

* Paper Link: http://vis.cse.ust.hk/groups/finvis/paper/bitextract.pdf
* Conference Presentation Video: https://vimeo.com/300472326
* Demo Video: https://www.youtube.com/watch?v=gVgO03qRAlI
* Online demo: not found...

Instead of the Bitcoin transaction log, this paper focuses on the **relationship between Bitcoin exchanges**. Given a time period, it shows

1) the connections between one exchange and another;
2) how the historical ranking of one exchange changes over time;
3) how many bitcoins it sends to and receives from other exchanges.

## Visualizing Dynamic Bitcoin Transaction Patterns
Paper link: https://www.liebertpub.com/doi/pdf/10.1089/big.2015.0056

Demo link: https://imperialcollegelondon.app.box.com/v/bitcoinVis

Summarized by Rui Guo on Feb 21, 2019

This paper focuses on Bitcoin transaction viz. Each transaction is presented in a few nodes (input account, output account) and edges (transaction). They use SigmaJS for the web-based UI part and ForceAtlas2 (reference: ForceAtlas2, a Continuous Graph Layout Algorithm for Handy Network Visualization Designed for the Gephi Software) as the layout algorithm. Per our previous discussion, we would like to adopt the same technical tools to develop our system.

Pros of this paper:

Very straight forward visualization, and provides pretty convincing examples that show the effectiveness of the system (e.g. transaction rate attack by sending the small amount of money between a few accounts over and over again);

Well-organized: it introduces how Bitcoin works, how the visualization system is built and shares a few examples, and then try to persuade the reader the effectiveness of the system by giving the feedback from the visitors to their group (unlike the traditional domains of database, we cannot compare two visualization systems by benchmarks and experiments).

Future works of the paper:

It focuses on one block of transactions, and maybe it can be extended to across multiple blocks to track the transactions on the same account.

# To-read list
## An Analysis of Anonymity in the Bitcoin System

Paper Link: https://link.springer.com/chapter/10.1007/978-1-4614-4139-7_10

## BitConduite: Visualizing and Analyzing Activity on the Bitcoin Network

Paper Link: https://hal.inria.fr/hal-01528605/

## Bitconeview: visualization of flows in the bitcoin transaction graph

Paper Link: https://ieeexplore.ieee.org/abstract/document/7312773

## BitIodine: Extracting Intelligence from the Bitcoin Network

https://link.springer.com/chapter/10.1007/978-3-662-45472-5_29

## Detecting artificial behaviours in the Bitcoin users graph

https://www.sciencedirect.com/science/article/pii/S2468696417300836

## Analyzing the Bitcoin Network: The First Four Years

https://www.mdpi.com/1999-5903/8/1/7/htm

# ToDo List

* Check the trades of the top 100 rich accounts at https://bitinfocharts.com/top-100-richest-bitcoin-addresses.html

# Other notes
## Data collection
### Bitcoin Client

You need a Bitcoin client to download Bitcoin blocks or transaction logs and to pay others. Sometimes it is called Bitcoin wallet.

* Full client: [Bitcoin Core](https://bitcoincore.org/). The information of all full blocks is said to be more than **200 GB**, which is not affordable to my poor MacBook 2015.

* Light client: [Bitcoinj](https://bitcoinj.github.io/) seems to be the right one. It's in Java, it's light and it's powerful. It provides examples of block downloading and so on. Perhaps it is more suitable for Bitcoin data analysis purpose.

### Exchange address lookup

[WalletExplorer.com](https://walletexplorer.com/)
