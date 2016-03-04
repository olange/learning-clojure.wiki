## Discovering the language

* [Clojure Cheatsheet](http://clojure.org/cheatsheet)
* [Introduction to Clojure](http://clojure-doc.org/articles/tutorials/introduction.html) (Clojure Doc)
* [Leiningen Tutorial](https://github.com/technomancy/leiningen/blob/stable/doc/TUTORIAL.md)
* [4 Clojure](http://4clojure.org/), [Clojure Koans](http://clojurekoans.com/), [Euler Clojure](http://clojure-euler.wikispaces.com)
* [Clojure resources](https://gist.github.com/teropa/5346635) Extensive collection of articles, talks, books, vidéos
* [Learn Clojure](http://learn-clojure.com/clojure_videos.html) Curated collection of videos, books, tutorials and community resources
* [19-parts free Clojure programming course](https://www.udemy.com/draft/27593/)
* [Clojure Style Guide](https://github.com/bbatsov/clojure-style-guide)
* [Relevance's Labrepl](https://github.com/relevance/labrepl) « _an environment for exploring the Clojure language, that includes: a web application that presents a set of lab exercises with step-by-step instructions; an interactive repl for working with the lab exercises; solutions with passing tests; up-to-date versions of Clojure, contrib, incanter, compojure and a bunch of other libraries to explore_ »

## Minimal toolset

* [Leiningen](http://leiningen.org/) Build tool
* [Codox](https://github.com/weavejester/codox) and [Marginalia](https://github.com/fogus/marginalia) to generate the documentation of a project
* [Drip · Fast JVM launching](https://github.com/flatland/drip)
* [Light Table](http://www.lighttable.com/)

## A few resources to build an application

* [Pedestal Tutorial App](https://github.com/pedestal/app-tutorial/wiki) see also ThinkRelevance Podcasts 027 and 037
* [Compojure + Ring](http://clojure-doc.org/articles/tutorials/basic_web_development.html) Web framework
* [Korma](http://sqlkorma.com/) a DSL to work with RDBMs 
* [ClojureScript](https://github.com/clojure/clojurescript/wiki) a subset of Clojure that translates to JavaScript
* [Enlive](https://github.com/cgrand/enlive) a selector-based (à la CSS) templating library
* [Prismatic Schema](https://github.com/Prismatic/schema) and [Prismatic Graph](https://github.com/Prismatic/plumbing)

## A few good articles on fundamentals

* [Clojure Libs and Namespaces](http://blog.8thlight.com/colin-jones/2010/12/05/clojure-libs-and-namespaces-require-use-import-and-ns.html) (require, use, import, and ns)
* [Notes on Clojure Sequence Implementations](http://bpeirce.me/clojure-sequence-implementations.html)
* [Clojure: Destructuring](http://blog.jayfields.com/2010/07/clojure-destructuring.html)
* [The Traditional RDBMS Wisdom is All Wrong](http://blog.jooq.org/2013/08/24/mit-prof-michael-stonebraker-the-traditional-rdbms-wisdom-is-all-wrong/) _MIT Prof. Michael Stonebraker_

## The exciting enterprise technologies

* [Datomic](http://www.datomic.com/)
* [The Datomic Information Model](http://www.infoq.com/articles/Datomic-Information-Model) Rich Hickey, 01.02.2013
* [Storm](http://www.infoq.com/presentations/Storm-Distributed-and-Fault-tolerant-Real-time-Computation) Nathan Marz, 04.01.2013
* [How Cognician uses Onyx](http://www.stuttaford.me/2016/01/15/how-cognician-uses-onyx/) Robert Stuttaford, 15.01.2016
* [Avout IO](http://avout.io) _distributed implementation of Clojure's Multiversion Concurrency Control (MVCC) STM along with distributable, durable, and extendable versions of Clojure's Atom and Ref concurrency primitives; uses ZooKeeper to coordinate the updates_ 

## Reference books

* [Clojure Programming](http://www.clojurebook.com/) _Emerick, Carper, Grand_, O'Reilly
* [Programming Clojure](http://pragprog.com/book/shcloj2/programming-clojure) _Stuart Halloway_, Pragmatic Programmers -- up to Clojure 1.3 only
* [Clojure Cookbook](http://www.gettingclojure.com/cookbook:clojure-cookbook) online community resource
* [The Joy of Clojure](http://www.joyofclojure.com/) _Fogus, Chouser_, Manning
* [LISP in small pieces](http://en.wikipedia.org/wiki/Lisp_in_Small_Pieces) first edition / [Principes d'implémentation de Scheme et LISP](http://paracamplus.com/?CGIRunMode=book&urn=Cours/LiSP/4) second edition, in french only!

## Exploration paths

* [Midje](https://github.com/marick/Midje/wiki) / [SpeCLJ](http://speclj.com/) TDD/BDD frameworks
* [Compojure](https://github.com/weavejester/compojure/wiki) / [Ring](https://github.com/ring-clojure/ring)
* [clj-record](https://github.com/duelinmarkers/clj-record) / [ClojureQL](http://clojureql.org/) / [Korma](http://sqlkorma.com/) 
* [Enlive](https://github.com/cgrand/enlive)
* [ClojureScript](https://github.com/clojure/clojurescript/wiki)
* [Javelin](https://github.com/tailrecursion/javelin) Spreadsheet-like Functional Reactive Programming (FRP) in ClojureScript 
* [Building a Database-Backed Clojure Web Application](https://devcenter.heroku.com/articles/clojure-web-application)
* [Logs as Data](http://www.youtube.com/watch?v=rpmc-wHFUBs) _Mark McGranaghan, vidéo, 24 min._
* [Clojure/core.typed](https://github.com/clojure/core.typed) _an optional type system for Clojure_
* [james-henderson/nomad](https://github.com/james-henderson/nomad) _A Clojure library designed to allow Clojure configuration to travel between hosts_
* [Criterium](https://github.com/hugoduncan/criterium) _benchmarking expression evaluation in Clojure_
* [Logstash](http://logstash.net) _collect logs in an ElasticSearch engine and search them_
* [Elastisch](http://clojureelasticsearch.info) _Clojure client for ElasticSearch_
* [JOOQ](http://www.jooq.org) _the best way to write SQL in Java_