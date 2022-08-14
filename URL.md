## 1. 构造
URL可由url字符串直接构造  
```c++
URL(const std::string &str)
```
## 2. 序列化
URL对象可直接序列化为字符串  
```c++
std::string serialize() const;
```
## 3. 方法
* 获取协议类型  
```c++
Scheme getScheme() const;
```
其中协议类型分为HTTP和HTTPS, 定义如下:  
```c++
enum class Scheme
{
	Null,
	Http,
	Https
};
```
* 获取认证信息  
如果URL种含有username:password@host.com, 下面的方法将返回username@password  
```c++
std::string getAuthInfo() const;
```
* 获取域名  
以URL "https://www.google.com/"为例, 下面的方法返回www.google.com  
```c++
std::string getHost() const;
```
* 获取端口号  
如果指定了端口号, 返回指定的端口号; 如果未指定则返回协议默认的端口号(HTTP 80, HTTPS 443)  
```c++
unsigned short getPort() const;
```
* 获取请求路径  
以URL"https://domain.com/api/test?id=1"为例, 此方法返回"/api/test"  
```c++
std::string getPath() const;
```
* 获取query
以URL"https://domain.com/api/test?id=1"为例, 此方法返回"id=1"  
```c++
std::string getQuery() const;
```