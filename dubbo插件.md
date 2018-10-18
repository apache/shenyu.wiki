* dubbo插件，是soul支持dubbo框架的插件。dubbo插件开启，并且当请求头的rpcType字段为dubbo的时候，会走这个插件。

* dubbo的选择器列图：
    ![](https://yu199195.github.io/images/soul/dubbo-selector.png)

   * 当插件开启时候，并且请求头的module字段值是order时候，会被匹配上。之后会去匹配规则。
   
   * 规则图：
            ![](https://yu199195.github.io/images/soul/dubbo-rule.png)

       * 上图代表当你在上一步选择器匹配之后，如果请求头中的method字段值是findById，那么该规则就会被匹配。
       
       * Hystrix ： 进行dubbo泛化调用时候熔断器的参数。

       * dubbo配置：这就是dubbo的配置，注册地址请填写zookeeper的地址。其他的我不说，我相信你们也懂。。