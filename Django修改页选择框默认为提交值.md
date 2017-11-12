# Django修改页选择框默认为提交值

## 问题描述

修改页中有一些选择框（外键、choices），表单提交后不能记忆提交的选择，这样对于批量添加/修改同一个类型的数据，操作过多。

## 解决方案

Django admin添加一条记录调用的是add_view()模块，而add_view调用的是change_view模块，在此模块中会生成一个adminForm，这个就是模板的渲染数据，而生成这个对象时，会调用get_changeform_initial_data获取初始化数据。

根据上面的描述，我们可以在admin.py中的模型管理类中重写get_changeform_initial_data模块，设定我们需要的初始化数据。

如果想要每次修改之后获取选择框数据，则必须重写response_change，这太样太复杂了。可以选择一种前、后端结合的操作方式，前端先筛选需要添加的类型，这样我们就可以根据URL中的参数_changelist_filters获取需要的数据，这是就只需要重写get_changeform_initial_data模块就够了。

## 示例代码
```
def get_changeform_initial_data(self, request):
	"""
	Get the initial form data.
	Unless overridden, this populates from the GET params.
	"""
	initial = dict(request.GET.items())
	for k in initial:
		try:
			f = self.model._meta.get_field(k)
		except FieldDoesNotExist:
			continue
		# We have to special-case M2Ms as a list of comma-separated PKs.
		if isinstance(f, models.ManyToManyField):
			initial[k] = initial[k].split(",")
	print('in get_changeform_initial_data')
	if '_changelist_filters' in request.GET:
		v = initial['_changelist_filters']
		for v2 in v.split('&'):
			if v2.startswith('company__id__exact='):
				initial['company'] = v2.replace('company__id__exact=', '')
			if v2.startswith('category__id__exact='):
				initial['category'] = v2.replace('category__id__exact=', '')
	print('initial parameters', initial)
	return initial
```