## 1. HttpVersion
HTTP版本，分别是HTTP1.0、HTTP1.1、HTTP2
```c++
enum class HttpVersion
{
	HTTP_1_0,
	HTTP_1_1,
	HTTP2
};
```
## 2. Redirect
重定向，分别是从不、总是、常规（除了HTTPS重定向到HTTP)
```c++
enum class Redirect
{
	/* Never redirect */
	NEVER,
	/* Always redirect*/
	ALWAYS,
	/* Always redirect, except from HTTPS URLs to HTTP URLs */
	NORMAL
};
```
## 3. HttpMethod
HTTP请求方法，目前支持4种：GET, POST, PUT, DELETE
```c++
enum class HttpMethod
{
	GET,
	POST,
	PUT,
	DELETE
};
```
## 4. HttpHeader
```c++
//序列化，序列化为字符串
std::string serialize() const;

//反序列化，从字符串反序列化
void deserialize(const std::string &str);

//通过名称获取字段值，name不区分大小写
std::string getField(const std::string &name) const;

//设置字段值，name不区分大小写
void setField(const std::string &name, const std::string &value);
```