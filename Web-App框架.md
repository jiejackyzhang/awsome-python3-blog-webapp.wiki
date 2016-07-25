采用基于asyncio的aiohttp，这是基于协程的异步模型。
具体过程如下：
 1. app.py中注册所有处理函数、初始化jinja2、添加静态文件路径
 2. 创建服务器监听线程
 3. 监听线程收到一个request请求
 4. 经过几个**拦截器**(middlewares)的处理(app.py中的app = web.Application..这条语句指定)
 5. 调用RequestHandler实例中的<code>\__call\__</code>方法；再调用<code>\__call\__</code>方法中的post或者get方法
 5. 调用响应的URL处理函数，并返回结果
 6. response_factory在拿到经URL处理函数返回过来的对象，经过一系列类型判断后，构造出正确web.Response对象，返回给客户端

```python
async def init(loop):
	# create a global database connection pool
	await orm.create_pool(loop=loop, **configs.db)
	# create an Application instance
	app = web.Application(loop=loop, middlewares=[logger_factory, auth_factory, response_factory])
	# init jinja2
	init_jinja2(app, filters=dict(datetime=datetime_filter))
	# add url handler func, 'handlers' is the module name
	add_routes(app, 'handlers')
	# add path of static files
	add_static(app)
	# start server
	srv_host = '127.0.0.1'
	srv_port = 9000
	srv = await loop.create_server(app.make_handler(), host=srv_host, port=srv_port)
	logging.info('server started at http://%s:%d ........' % (srv_host, srv_port)) 
	return srv

loop = asyncio.get_event_loop()
loop.run_until_complete(init(loop))
loop.run_forever()
```

## @get和@post
Web框架的设计是完全从使用者出发，目的是让使用者编写尽可能少的代码。通常，采用aiohttp编写一个URL的处理函数需要这么几步：
1. 编写一个用<code>async</code>(<code>@asyncio.coroutine</code>)装饰的函数
2. 从<code>request</code>中获取传入的参数
3. 构造返回的<code>Response</code>对象

这些重复的工作可以由框架完成。例如，处理带参数的URL/blog/{id}可以这么写：
```python
@get('/blog/{id}')
async def get_blog(id):
	blog = await Blog.find(id)
	comments = await Comment.findAll('blog_id=?', [id], orderBy='created_at desc')
	comm_num = await Comment.findNumber('id', 'blog_id=?', [id])
	for c in comments:
		c.html_content = text2html(c.content)
	blog.html_content = markdown2.markdown(blog.content)
	return {
		'__template__': 'blog.html',
		'blog': blog,
		'comments': comments,
		'comm_num': comm_num
	}
```

要把一个函数映射为一个URL处理函数，我们先定义@get():
```python
def get(path):
	'''
	define decorator @get('/path')
	'''
	def decorator(func):
		@functools.wraps(func)
		def wrapper(*args, **kw):
			return func(*args, **kw)
		wrapper.__method__ = 'GET'
		wrapper.__route__ = path
		return wrapper
	return decorator
```
这样，一个函数通过@get()的装饰就附带了URL信息。

@post与@get定义类似。

## RequestHandler
URL处理函数不一定是一个<code>coroutine</code>，因此我们用<code>RequestHandler()</code>来封装一个URL处理函数。<code>RequestHandler</code>是一个类，由于定义了<code>\__call\__()</code>方法，因此可以将其实例视为函数。
<code>RequestHandler</code>目的就是从URL函数中分析其需要接收的参数，从<code>request</code>中获取必要的参数，调用URL函数，然后把结果转换为<code>web.Response</code>对象，这样，就完全符合aiohttp框架的要求：

```python
class RequestHandler(object):
	
	def __init__(self, app, fn):
		self._app = app
		self._func = fn
		self._has_request_arg = has_request_arg(fn)
		self._has_var_kw_arg = has_var_kw_arg(fn)
		self._has_named_kw_args = has_named_kw_args(fn)
		self._named_kw_args = get_named_kw_args(fn)
		self._required_kw_args = get_required_kw_args(fn)
		
	async def __call__(self, request):
		kw = ... 获取参数
		try:
			r = await self._func(**kw)
			return r
		except APIError as e:
			return dict(error=e.error, data=e.data, message=e.message)
```
再编写一个<code>add_route</code>函数，用来注册一个URL处理函数：
```python
def add_route(app, fn):
	method = getattr(fn, '__method__', None)
	path = getattr(fn, '__route__', None)
	if method is None or path is None:
		raise ValueError('@get or @post not defined in %s.' % str(fn))
	if not asyncio.iscoroutinefunction(fn) and not inspect.isgeneratorfunction(fn):
		#用asyncio.coroutine装饰函数fn
		fn = asyncio.coroutine(fn)
	logging.info('add route %s %s => %s(%s)' % (method, path, fn.__name__, ', '.join(inspect.signature(fn).parameters.keys())))
	# url handler: RequestHandler.__call__
	app.router.add_route(method, path, RequestHandler(app, fn))
```

最后一步，把很多次<code>add_route()</code>注册的调用变成自动扫描：
```python
def add_routes(app, module_name):
	# module_name format: 'handlers.index'
	n = module_name.rfind('.')
	if n == (-1):
		'''
		__import__ 作用同import语句，但__import__是一个函数，并且只接收字符串作为参数, 
		其实import语句就是调用这个函数进行导入工作的, 其返回值是对应导入模块的引用
		没有'.',则传入的是module名, __import__(module)其实就是 import module
		'''		
		mod = __import__(module_name, globals(), locals())
	else:
		'''		
		__import__('os',globals(),locals(),['path','pip']) ,等价于from os import path, pip
		'''
		name = module_name[n+1:]
		mod = getattr(__import__(module_name[:n], globals(), locals(), [name]), name)
	for attr in dir(mod):
		# dir函数的作用是列出对象的所有特性（以及模块的所有函数、类、变量等）
		if attr.startswith('_'):
			continue
		fn = getattr(mod, attr)
		if callable(fn):
			method = getattr(fn, '__method__', None)
			path = getattr(fn, '__route__', None)
			if method and path:
				add_route(app, fn)
```

## middleware
<code>middleware</code>是一种拦截器，一个URL在被某个函数处理前，可以经过一系列的<code>middleware</code>的处理。
middleware的用处就在于把通用的功能从每个URL处理函数中拿出来，集中放到一个地方。
例如，一个记录URL日志的logger可以简单定义如下：
```python
async def logger_factory(app, handler):
	async def logger(request):
		logging.info('Request: %s %s' % (request.method, request.path))
		return (await handler(request))
	return logger
```