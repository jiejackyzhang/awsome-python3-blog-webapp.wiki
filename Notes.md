## Web App框架
采用基于asyncio的aiohttp，这是基于协程的异步模型。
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

## Object-relational mapping (ORM)
用一个**类**来对应数据库中的一个表，一个**实例对象**来对应关系表中的一行。