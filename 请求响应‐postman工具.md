1.数组集合参数数组:
请求参数名与形参中数组变量名相同,可以直接使用数组封装集合：
请求参数名与形参中集合变量名相同，通过@RequestParam绑定参数关系




1.简单参数定义方法形参，请求参数名与形参变量名一致。如果不一致，通过@RequestParam手动映射。
2. 实体参数请求参数名，与实体对象的属性名一致，会自动接收封装
3. 数组集合参数数组：请求参数名与数组名一致，直接封装集合：请求参数名与集合名一致，@RequestParam绑定关系
4. 日期参数@DateTimeFormat
5. JSON参数@RequestBody6·路径参数@PathVariable


1.@ResponseBody
位置:Controller类上/方法上
作用:将方法返回值直接响应，若返回值类型是实体对象/集合，转JSON格式响应

2．统一响应结果
Result ( code、msg.data)
