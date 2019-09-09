# 热点限流(Sentinel)
```java
@Override
public Mono<Void> filter(ServerWebExchange exchange, WebFilterChain chain) {
    ServerHttpRequest request = exchange.getRequest();
    HttpHeaders headers = request.getHeaders();
    String openId = headers.get("openid").get(0);
    String path = request.getPath().toString();
    try (Entry entry = SphU.entry("openIdLimit", EntryType.IN, 1, openId, path)) {
        return chain.filter(exchange);
    } catch (BlockException e) {
        // 从Filter直接返回不经过后面的过滤器
        ServerHttpResponse response = exchange.getResponse();
        response.setStatusCode(HttpStatus.OK);
        response.getHeaders().setContentType(MediaType.APPLICATION_JSON);
        return response.writeWith(Mono.just(response.bufferFactory().wrap("{\"errCode\":\"1\",\"errMsg\":\"服务器繁忙\"}".getBytes())));
    }
}

@PostConstruct
private static void initFlowRules() {
    // 定义热点限流的规则:每个openId对每个请求路径 1QPS
    ParamFlowRule rule = new ParamFlowRule("openIdLimit")
            .setParamIdx(0)
            .setCount(1)
            .setParamIdx(1)
            .setCount(1)
            .setGrade(RuleConstant.FLOW_GRADE_QPS);
    ParamFlowRuleManager.loadRules(Collections.singletonList(rule));
}
```