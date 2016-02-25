I'm not maintaining this learning trail actively. Still I'm learning every day about Clojure.

***

### 19-25.02.2015 · Lausanne, Geneva

# Datomic and Datascript

* [Datomic Information Model](http://www.infoq.com/articles/Datomic-Information-Model) _Rich Hickey, InfoQ, 01.02.2013_
* [Datomic Schema](http://docs.datomic.com/schema.html), [Datomic Entities](http://docs.datomic.com/entities.html), [Datomic Glossary](http://docs.datomic.com/glossary.html)
* [A shallow dive into DataScript internals](http://tonsky.me/blog/datascript-internals/) _Nikita Prokopov (@tonsky), 23.02.2015_

### 08.06.2015 · Paris

* Restarted watching [Functional Programming using Java, Clojure and Scala](http://shop.oreilly.com/product/0636920030393.do) by Neal Ford, video 3h46m, O'Reilly Media

### 23-25.04.2015 · Island

* Watched [Clojure Inside Out](http://shop.oreilly.com/product/0636920030409.do) by Stuart Halloway and Neal Ford, video 5h52m, O'Reilly Media

### 11-12.04.2015 · Fragments

* [Traversing, iterating, visiting trees in Clojure](http://stackoverflow.com/questions/14854780/traversing-iterating-visiting-trees-in-clojure): [clojure.zip](http://clojure.github.io/clojure/clojure.zip-api.html), [clojure.walk](http://clojuredocs.org/clojure.walk), [tree-seq](http://clojuredocs.org/clojure.core/tree-seq) and [Tree visitors in Clojure](http://www.ibm.com/developerworks/library/j-treevisit/index.html) (IBM developerWorks, Alex Miller)
* [The Joy of Clojure](http://www.joyofclojure.com) Chapter 17 (pp. 423-436 + 447-454) _Clojure changes the way you think: Thinking in the domain, Testing, Error handling and debugging_

### 08.04.2015 · Schema

* Reread [Prismatic Schema](https://github.com/Prismatic/schema) description and examples in depth

### 23-24.01.2015 · Top-down style testing with Midje

* [Clojure TDD demo (Robozzle)]() _video, 43 min._ Brian Marick demonstrates TDD in Clojure
using a top-down style and greater abstraction, implementing the [Robozzle](http://vimeo.com/8445870) game
* [The idea behind top down development](https://github.com/marick/Midje/wiki/The-idea-behind-top-down-development)
* [Describing one checkable's prerequisites](https://github.com/marick/Midje/wiki/Describing-one-checkable%27s-prerequisites)
* [Metaconstants](https://github.com/marick/Midje/wiki/Metaconstants)
* [Top down testing](https://github.com/marick/Midje/wiki/Top-down-testing)
* [Data prerequisite](https://github.com/marick/Midje/wiki/Data-Prerequisites)
* [Midje – A tutorial introduction](https://github.com/marick/Midje/wiki/A-tutorial-introduction) _the link «Top-down development and the logical structure of programs» at the end leads to the top-down style of testing_

### 21-23.10.2013 · Lambda Next Clojure Training, Geneva

* [Clojure Training](http://lambdanext.eu) with Christophe Grand and Edmund Jackson

### 08.09.2013 · Genève

* Watched [Clojure 1.2 Protocols](https://vimeo.com/11236603) Stuart Halloway, 25.04.2012 (video, 27 min.)

### 05.09.2013 · Neuchâtel

* Struggling with the promise of «dynamic languages»: testing small bits of code in the REPL still requires setting up a data context and requiring all namespaces; I'm using various bits of data frozen in [EDN](https://github.com/edn-format/edn)
* Read articles [Prismatic Schema](https://github.com/prismatic/schema) and [Schema for Clojure(Script) Data Shape Declaration and Validation](http://blog.getprismatic.com/blog/2013/9/4/schema-for-clojurescript-data-shape-declaration-and-validation); Prismatic Schema provides optional validation and descriptive schemas
* Installed [Drip](https://github.com/flatland/drip) for faster JVM startup time; speeds up a bit the `lein do clean, check` and `lein midje` that I run occasionally out of the REPL before committing (as Midje's `(autotest)` can have removed functions still available); maybe Stuart Sierra's [`tools.namespace`](https://github.com/clojure/tools.namespace) and [suggestions](http://thinkrelevance.com/blog/2013/06/04/clojure-workflow-reloaded) might help me

### 04.09.2013

* Pivoting the [Accounting Engine](https://github.com/pmeyer69/lazy_ants/tree/master/accounting)'s design: factoring out high level «operational» functions to build and operate on the journal, provided with the accounting context; «data factory» functions provide the data bricks, in the shape asked, independently of any accounting context. Tried to go as far as possible with these simple bricks; but to factor simple transactions with foreign currencies, exchange difference transactions, and opening balances, access to the chart of account (currencies of accounts) and base currency of the accounting was required; these high-level «data factory» functions will now operate in a separate layer, which is provided with the accounting context.
* [EuroClojure 2013](http://euroclojure.com/2013/programme/)'s program still not online; yet I already bought my airplane ticket to Berlin, impatient to learn more about Clojure and meet experienced practitioners.

### 03.09.2013 · Neuchâtel

* [My Worldflow Reloaded](http://thinkrelevance.com/blog/2013/06/04/clojure-workflow-reloaded) Stuart Sierra, 04.06.2013 _good read_
* [Narcissistic Design](https://github.com/stuarthalloway/presentations/wiki/Narcissistic-Design) Stuart Halloway «10 easy steps to complex code and job security»
* [Clojure Simplicity](https://github.com/stuarthalloway/clojure-presentations/downloads) Stuart Halloway, 140 slides, PDF

### 20.08.2013 · Neuchâtel, studying

* Generating entity unique IDs: [Generating Unique IDs](https://github.com/clojure-cookbook/clojure-cookbook/blob/master/primitive-data/math/uuids/uuids.asciidoc) (Clojure Cookbook), [squuid tradeoffs?](https://groups.google.com/forum/#!topic/datomic/j-mknmVo110) (DAtomic Google Group)

### 05-07.08.2013 · Neuchâtel, studying

* [Programming Clojure Book](http://pragprog.com/book/shcloj2/programming-clojure): read chap. 6 ‹Protocols and Datatypes› and chap. 8 ‹Multimethods›
* Study of [clj-time](https://github.com/clj-time/clj-time), [Clojurewerkz Money](https://github.com/clojurewerkz/money), [Joda Time](http://joda-time.sourceforge.net) and [Joda Money](http://joda-money.sourceforge.net) librairies

### 31.07.2013 · Neuchâtel, looking for a test framework

* [Midje · A tutorial introduction](https://github.com/marick/Midje/wiki/A-tutorial-introduction) _Midje seems widely in use by and has many supporting plugins; less familiar to me; has an_ autotest _feature `lein midje :autotest` as well as a mixed REPL/autotest feature `lein repl; (use 'midje.repl); (autotest)`; nice_
* [Midje · The idea behind top down development](https://github.com/marick/Midje/wiki/The-idea-behind-top-down-development) 
* [Stereotype](https://github.com/josephwilk/stereotype) _a Clojure library for providing a clean way of setting up test data; nice_
* [Speclj · Tutorial](http://speclj.com/tutorial) _RSpec like testing framework, which I am familiar with; has an_ autotest _feature `lein spec -a`_
* [ClojureGiven](https://github.com/ckirkendall/ClojureGiven) _ClojureGiven is a port of Jim Weirich's rspec-given BDD test framework to Clojure (Given/When/Then notation)_
* [Clojure Lazytest](https://github.com/stuartsierra/lazytest) _provides auto-replaying of tests when source files change; not under active development anymore, but feature available to Midje_
* [Leiningen Profiles](https://github.com/technomancy/leiningen/blob/master/doc/PROFILES.md) _how to declare plugins, such as Lein-Midje or Lein-PPrint, in a global user profile `~/.lein/profiles.clj`_

### TODO

* Session Clojurassic
* Toolbox
* Suite lecture

### 08.06.2013 · Geneva, studying Clojure

May was a passionate and busy month, with little room for studying; this saturday afternoon, I sat under an old tree, in the old town, at the terrace of Café du Perron, quietly enjoying the soft wind, falling leaves, warm coffee and reading...

* [Programming Clojure Book](http://pragprog.com/book/shcloj2/programming-clojure): re-read the start of and finished chap. 3 ‹Unifying Data with Sequences›
* [edn · extensible data notation](https://github.com/edn-format/edn) the spec that describes edn, «a superset of which being used by Clojure to represent programs, and being used by Datomic and other applications as a data transfer format [...]»
* [Clojure Set API](http://clojure.github.io/clojure/clojure.set-api.html)
* [Clojure Inside Out](http://vplayer.oreilly.com/?video_product=urn%3Ax-domain%3Aoreilly.com%3Aproduct%3A0636920030423.VIDEO) video by Neil Ford and Stuart Halloway; watched chap. 1 ‹Introduction›

### 27.05 and 03.06.2013 · Clojurassic Group meeting in Geneva

* 03.06, pair programming with Patrick: walking and scraping ImmoStreet.ch website
* 27.05: we started a Flat Hunter project; each of us started scraping a website; Ajax-driven websites defeated some of our efforts; looked for solutions and found PhantomJS to the rescue

### 09.05.2013 · Geneva, studying Clojure

* [Programming Clojure Book](http://pragprog.com/book/shcloj2/programming-clojure): finished chap. 2 ‹Exploring Clojure› and started chap. 3 ‹Unifying Data with Sequences›
* [Did you know about some?](http://kotka.de/blog/2010/09/Did_you_know_VIII.html) article by Meikel Brandmeyer: «Every once in a while someone asks on the Clojure group why (contains? [:a :b :c] :a) returns false. [...] People always suggest to add a linear-search to Clojure. What they miss: linear-search is already there.»
* [Alternatives to contains?](https://groups.google.com/forum/?fromgroups#!msg/clojure/qNLBQkSB6jk/waLMCIx0HU4J) thread on Clojure Google Group: « Sequential lookup is not an important operation. Clojure includes sets and maps, and if you are going to be looking things up you should be using them. [...]» concludes Rich Hickey

### 06.05.2013 · Clojurassic Group meeting in Geneva

* Learning to know each other (Stéphane, Robert, Marc-Elian, Cióran, Chrislain, Jacques, Vincent, Patrick, Olivier)
* Pair programming with Vincent: the absolute minimum of Clojure and a few 4Clojure exercices

### 02.05.2013 · Brown Bag with Patrick · Gōng-fu I/O alone

* [4Clojure](http://www.4clojure.com/problems) Problems 1-23
* [4Clojure](http://www.4clojure.com/problems) Problems 24-27
* Installed [LightTable 0.4.1](http://www.lighttable.com/) _4Clojure problem on the left, within a browser tab, Clojure Instarepl on the right: great!_

### 29.04.2013 · Unimail, Geneva with Patrick

* Generating our project documentation with [Codox](https://github.com/weavejester/codox) and [Marginalia](https://github.com/fogus/marginalia)
* Reading CSV files with [clojure.data.csv](https://github.com/clojure/data.csv)

### 20.04.2013 · A day in Zürich

Drawing, studying Clojure. Nice discussion with Robert in Viadukt Restaurant, under the arches, near Freitag's containers, about creative endeavors and life paths. « One should do its creative work with passion and perfectionism -- today we have the means to reach those who might be interested; even if they are the 0.002% of some reference population » stated Robert. I agreed: « Do anything that is you, you care about, and you're interested in; do it completely; even if it does not reach out many people, it will have meaning, because it is you; and it'll bring you somewhere else, further in the unpexected. » Interestingly enough, the question of earning money was almost left out.

I also learnt about [SixSQ Slip Stream](http://sixsq.com/products/slipstream.html), for automated, on-demand, creation of multi-machine runtime environments, versioning the creation of custom machine images based on certified base images. Robert works indeed with Marc-Elian, who initiated this project. 

* Watched Peepcode's screencast [Functional Programming with Clojure](https://peepcode.com/products/functional-programming-with-clojure) ([direct link](http://bit.ly/ZBrcFO)) video, 65 min.; interesting introduction to references and transactional updates to vars in a simple multiplayer/multithreaded game.

### 11.04.2013 · Gōng-fu I/O with David

Stormy evening in Geneva, solving 4Clojure problems:

* [Problem 126](http://www.4clojure.com/problem/126) «Through the Looking Class (Brain teaser)» [Take One](https://gist.github.com/olange/5369851)
* [Problem 92](http://www.4clojure.com/problem/92) «Read Roman numerals» [Take One](https://gist.github.com/david-demainlalune/5367378), [Take Two](https://gist.github.com/david-demainlalune/5367522), [Take Three](https://gist.github.com/olange/5368003)
* [Problem 62](http://www.4clojure.com/problem/62) «Re-implement Iterate» [Take One + Take Two](https://gist.github.com/david-demainlalune/5366970)
* [Problem 46](http://www.4clojure.com/problem/46) «Flipping out» [Take One](https://gist.github.com/david-demainlalune/5367088)

### 06-08.04.2013 · A week-end in Neuchâtel, exploring Clojure with Patrick

Cloudy weather, clear sky, perfect weather for study.

* [Enlive-HTML Tutorial](https://github.com/swannodette/enlive-tutorial): scraping and templating with Clojure, very similar to XSLT+Cocoon pipelines, nice tutorial
* [Fixed a typo in the HN URI](https://github.com/pmeyer69/enlive-tutorial/commit/28cb646ad1ff1bf9fb1057d26be4f8ae7d230c70) with [Patrick](https://github.com/pmeyer69), committed the fix and added a [pull request to the original tutorial](https://github.com/swannodette/enlive-tutorial/pull/14)
* [Clojure Programming Book](http://www.clojurebook.com/) read Chapters 5 ‹Macros› and 6 ‹Datatypes and Protocols›, just enough to get a grasp of `(defrecord ...), (defmacro ...), (expandmacro ...)`, as well as bits of and Chapter 1 ‹Down the Rabbit Hole / The Reader› and 3 ‹Collections and Data Structures / Metadata›
* Playing with [LightTable](http://www.chris-granger.com/lighttable/) and the REPL
* A few more [Clojure Koans](http://clojurekoans.com/) (8+9+10+11)
* Study of [Enlive' source code](https://github.com/cgrand/enlive/tree/master/src/net/cgrand)
* Further exploration of metadata, `def ^{...} v, def v ^{...}, defn f ^{...}, meta / with-meta / vary-meta / (meta (var f))`