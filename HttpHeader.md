## 1. HttpVersion
```c++
enum class HttpVersion
{
	HTTP_1_0,
	HTTP_1_1,
	HTTP2
};
```
## 2. Redirect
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
```c++
enum class HttpMethod
{
	GET,
	POST,
	PUT,
	DELETE
};
```