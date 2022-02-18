### 使用指南

示例： [查询广告效果数据](https://open-ad.vivo.com.cn/doc/index?id=209)

<img src="https://user-images.githubusercontent.com/52439644/154653235-84ef9689-9c88-4e03-afef-4d8b3e90bed2.png" alt="image-20220218171317012" style="zoom:20%;" />

接口类别：数据洞察 (data query)   接口路径：/adstatement/summary/query

#### 执行请求

- 请求类名：`(接口类别)`Request
- 请求参数：链式函数添加请求参数  .`{请求参数字段名}`(`{自定义请求参数}`)
- 请求执行：vivoSdkService.get`{接口类别}`Api().`{接口路径}`().execute(request, "access_token");

```java
public class VivoApiTest {
  @Resource
  private VivoSdkService vivoSdkService;

  public VivoResponse<AdstatementSummaryQueryResponseData> adstatementSummaryQuery() throws ApiException {
    AdstatementSummaryQueryRequest request = new AdstatementSummaryQueryRequest()
      .advertiserId("your_advertiserId").summaryType("Hour").startDate("20220214").endDate("20220214").pageSize(100);
    //参数your_access_token可省略，从token缓存中获取
    return vivoSdkService.getDataQueryApi().adstatementSummaryQuery().execute(request, "your_access_token");
  }
}
```

#### 解析响应

```java
VivoResponse<AdstatementSummaryQueryResponseData> response = adstatementSummaryQuery();
Long code = response.getCode();
String message = response.getMessage();
AdstatementSummaryQueryResponseData data = response.getData();
```
