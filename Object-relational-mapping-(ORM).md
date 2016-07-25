用一个**类**来对应数据库中的一个表，一个**实例对象**来对应关系表中的一行。具体步骤如下：

1. 实现**原类**metaclass：<code>ModelMetaclass</code>：创建一些特殊的类属性，用来完成类属性和表的映射关系，并定义一些默认的SQL语句。metaclass允许你创建类或者修改类，可以把类看成是metaclass创建出来的“实例”。
2. 实现所有ORM映射的**基类**<code>Model</code>：<code>Model</code>从<code>dict</code>继承，所以具备所有<code>dict</code>的功能，同时又实现了特殊方法__getattr__()和__setattr__()，用于获取和设置实例属性的值，并实现相应的SQL处理函数。
3. 实现三个映射数据库表的类：User、Blog、Comment，在应用层用户只要使用这三个类即可。

```python
class ModelMetaclass(type):

	def __new__(cls, name, bases, attrs):
		
		# exclude class Model itself 
		if name == 'Model':
			return type.__new__(cls, name, bases, attrs)

		...

		attrs['__mappings__'] = mappings # store mappings of column attribute name and its type
		attrs['__table__'] = tableName
		attrs['__primary_key__'] = primaryKey # attribute name of primary key
		attrs['__fields__'] = fields # attribute names excluding primary key
		# construct default statements for SELECT, INSERT, UPDATE, DELETE
		attrs['__select__'] = 'select `%s`, %s from `%s`' % (primaryKey, ', '.join(escaped_fields), tableName)
		attrs['__insert__'] = 'insert into `%s` (%s, `%s`) values (%s)' % (tableName, ', '.join(escaped_fields), primaryKey, create_args_string(len(escaped_fields) + 1))
		attrs['__update__'] = 'update `%s` set %s where `%s`=?' % (tableName, ', '.join(map(lambda f: '`%s`=?' % (mappings.get(f).name or f), fields)), primaryKey)
		attrs['__delete__'] = 'delete from `%s` where `%s`=?' % (tableName, primaryKey)
		return type.__new__(cls, name, bases, attrs)

class Model(dict, metaclass=ModelMetaclass):

	def __init__(self, **kw):
		super(Model, self).__init__(**kw)

	def __getattr__(self, key):
		try:
			return self[key]
		except KeyError:
			raise AttributeError(r"'Model' object has no attribute '%s'" % key)

	def __setattr__(self, key, value):
		self[key] = value

        ...	

	@classmethod
	async def findAll(cls, where=None, args=None, **kw):
                ...		

	
	@classmethod
	async def find(cls, pk):
		...

	async def save(self):
		...

	async def update(self):
		...

	async def remove(self):
	        ...

class User(Model):
	__table__ = 'users'

	id = StringField(primary_key=True, default=next_id, ddl='varchar(50)')
	email = StringField(ddl='varchar(50)')
	passwd = StringField(ddl='varchar(50)')
	admin = BooleanField()
	name = StringField(ddl='varchar(50)')
	image = StringField(ddl='varchar(500)')
	created_at = FloatField(default=time.time)

...