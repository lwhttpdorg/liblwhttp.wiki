## 1. HttpRequestBuilder
HTTP请求构造器
```c++
//构造URL
HttpRequestBuilder::Builder &url(URL &url);

//构造HttpHeader
HttpRequestBuilder::Builder &header(HttpHeader &header);

//构造GET请求
HttpRequestBuilder::Builder &GET();

//构造POST请求
HttpRequestBuilder::Builder &POST(std::shared_ptr<HttpBody> body);

//构造PUT请求
HttpRequestBuilder::Builder &PUT(std::shared_ptr<HttpBody> body);

//构造DELETE请求
HttpRequestBuilder::Builder &DELETE();

//构造版本号，默认是HTTP1.1
HttpRequestBuilder::Builder &version(HttpVersion version);

HttpRequest build();
```
## 2. HttpBody
HttpBody是一个抽象类，实际使用时需要使用HttpBodyImpl
```c++
const char json[] = R"({"id": 123, "value": "this is a string"})";
HttpBody *body = new HttpBodyImpl(json, sizeof(json));
```
## 3. HttpRequest
```c++
URL url("https://www.youtube.com/");
HttpRequest request = HttpRequestBuilder::newBuilder().url(url).GET().build();
```