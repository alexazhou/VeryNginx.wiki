VeryNginx 会收到各种各样的Http请求，当我们定义一条规则（Action）的时候，我们可能会需要限定，这条规则只对一部分请求起作用，Matcher 就是匹配器，用来描述哪一部分 Http 是规则的目标。

一个 Matcher 可以包含一个或者多个约束条件，当某一个请求满足 Matcher 中的全部条件时，就认为这个请求匹配上了这个Matcher。如果一个Matcher是空的，即没有包含任何条件，这种情况下这个Matcher会命中所有的请求。

目前支持以下几种约束：

* Client IP
* Domain
* UserAgent
* URI
* Referer
* Request Args

