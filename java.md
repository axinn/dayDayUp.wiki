# Java
* `PECS`: Producer-Extends, Consumer-Super. 是生产者还是消费者，这是相对于Collection来说的；Collection是生产者，你可以从中读取item；Collection是消费者，你可以将item存入其中。"For maximum flexibility, **use wildcard types on input parameters** that represent producers or consumers。
* 通配符：`?`, 用来保证类型安全。