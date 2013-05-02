## 02.05.2013 · Brown Bag with Patrick / Gōng-fu I/O with David+Andreas

* [4Clojure](http://www.4clojure.com/problems) Problems 1-23
* [4Clojure](http://www.4clojure.com/problems) Problems 24-27
* Installed [LightTable 0.4.1](http://www.lighttable.com/) _4Clojure problem on the left, within a browser tab, Clojure Instarepl on the right: great!_

## 29.04.2013 · Unimail, Geneva · Reading CSV files in DB and project doc with Patrick

* Generating our project documentation with [Codox](https://github.com/weavejester/codox) and [Marginalia](https://github.com/fogus/marginalia)
* Reading CSV files with [clojure.data.csv](https://github.com/clojure/data.csv)

## 20.04.2013 · A day in Zürich, drawing, studying Clojure and discussing with Robert

Nice discussion with Robert in Viadukt Restaurant, under the arches, near Freitag's containers, about creative endeavors and life paths; "one should do its creative work with passion and perfectionism -- today we have the means to reach those who might be interested; even if its the 0.002% of some reference population" stated Robert. I agreed: "do anything that is you, you care about, and you're interested in; do it completely; even if it does not reach out many people, it will have meaning, because it is you; and it'll bring you somewhere else, further in the unpexected" Interestingly enough, the question of earning money was almost left out.

I also learnt about [SixSQ Slip Stream](http://sixsq.com/products/slipstream.html), for automated, on-demand, creation of multi-machine runtime environments, versioning the creation of custom machine images based on certified base images. Robert works indeed with Marc-Elian, who initiated this project. 

* Watched Peepcode's screencast [Functional Programming with Clojure](https://peepcode.com/products/functional-programming-with-clojure) ([direct link](http://bit.ly/ZBrcFO)) video, 65 min.; interesting introduction to references and transactional updates to vars in a simple multiplayer/multithreaded game.

## 11.04.2013 · Solving 4Clojure problems with David

Stormy evening in Geneva 

* [Problem 126](http://www.4clojure.com/problem/126) «Through the Looking Class (Brain teaser)» [Take One](https://gist.github.com/olange/5369851)
* [Problem 92](http://www.4clojure.com/problem/92) «Read Roman numerals» [Take One](https://gist.github.com/david-demainlalune/5367378), [Take Two](https://gist.github.com/david-demainlalune/5367522), [Take Three](https://gist.github.com/olange/5368003)
* [Problem 62](http://www.4clojure.com/problem/62) «Re-implement Iterate» [Take One + Take Two](https://gist.github.com/david-demainlalune/5366970)
* [Problem 46](http://www.4clojure.com/problem/46) «Flipping out» [Take One](https://gist.github.com/david-demainlalune/5367088)

## 06-08.04.2013 · A week-end in Neuchâtel, exploring Clojure with Patrick

Cloudy weather, clear sky, perfect weather for study

* [Enlive-HTML Tutorial](https://github.com/swannodette/enlive-tutorial): scraping and templating with Clojure, very similar to XSLT+Cocoon pipelines, nice tutorial
* [Fixed a typo in the HN URI](https://github.com/pmeyer69/enlive-tutorial/commit/28cb646ad1ff1bf9fb1057d26be4f8ae7d230c70) with [Patrick](https://github.com/pmeyer69), committed the fix and added a [pull request to the original tutorial](https://github.com/swannodette/enlive-tutorial/pull/14)
* [Programming Clojure Book](http://www.clojurebook.com/) read Chapters 5 ‹Macros› and 6 ‹Datatypes and Protocols›, just enough to get a grasp of `(defrecord ...), (defmacro ...), (expandmacro ...)`, as well as bits of and Chapter 1 ‹Down the Rabbit Hole / The Reader› and 3 ‹Collections and Data Structures / Metadata›
* Playing with [LightTable](http://www.chris-granger.com/lighttable/) and the REPL
* A few more [Clojure Koans](http://clojurekoans.com/) (8+9+10+11)
* Study of [Enlive' source code](https://github.com/cgrand/enlive/tree/master/src/net/cgrand)
* Further exploration of metadata, `def ^{...} v, def v ^{...}, defn f ^{...}, meta / with-meta / vary-meta / (meta (var f))`