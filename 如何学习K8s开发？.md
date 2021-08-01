# 如何学习K8s开发？

> 20210802 02:11 周一

记录下这2周的学习历程。

先看了第一本书 [《Programming Kubernetes: Developing Cloud-Native Applications》](https://www.oreilly.com/library/view/programming-kubernetes/9781492047094/)，了解下 K8s开发，阅读后发现对k8s CRD等一些概念和源码不熟悉。

所以开始花了些时间阅读 K8s文档，然后也开始阅读K8s源码，边看边给给2个项目提了几个改拼写和格式的小错误。

阅读K8s源码后，发现太复杂，不理解，就开始看 [《Kubernetes源码剖析》](https://weread.qq.com/web/reader/f1e3207071eeeefaf1e138akc81322c012c81e728d9d180)，借助这本书可以对源码快速入门。

简单了解了K8s源码后，阅读大段的代码逻辑还是比较困难，所以又按照作者的建议，开始学习 [《Go Design Patterns》](https://www.oreilly.com/library/view/go-design-patterns/9781786466204/)。

开始学习软件设计模式，设计模式比较抽象，为了快速更好了解，配合阅读[秒懂设计模式](https://weread.qq.com/web/reader/9b13257072562b5c9b1c8d6kc81322c012c81e728d9d180)。

然后花了1周时间，对设计模式有了些了解，感觉受益匪浅。但只是了解些概念，稍后还需要更多阅读和coding实践。


---

20210721 Reading book [《Programming Kubernetes: Developing Cloud-Native Applications》](https://www.oreilly.com/library/view/programming-kubernetes/9781492047094/)

20210722 Read [Kubernetes documentation](https://github.com/able8/able8/blob/main/okr/k8s/k8s-doc-index.md)

Contribute PRs to [kubqernetes/website](https://github.com/kubernetes/website/pull/29031)

- 20210720 First PR [[zh\] Fix some typos](https://github.com/kubernetes/website/pull/29031)
- 20210720 Second PR [[ja\] Fix typos](https://github.com/kubernetes/website/pull/29032)

20210724 Read Kubernetes source code

Contribute PRs to [kubernetes/kubernetes](https://github.com/kubernetes/kubernetes)

- 20210724 First PR [Fix a typo in comment](https://github.com/kubernetes/kubernetes/pull/103872)
- 20210725 [Fix typo in comment](https://github.com/kubernetes/kubernetes/pull/103892)

20210725 Reading book [《Kubernetes源码剖析》](https://weread.qq.com/web/reader/f1e3207071eeeefaf1e138akc81322c012c81e728d9d180)

20210727 Reading book [《Go Design Patterns》](https://www.oreilly.com/library/view/go-design-patterns/9781786466204/)， [秒懂设计模式](https://weread.qq.com/web/reader/9b13257072562b5c9b1c8d6kc81322c012c81e728d9d180)