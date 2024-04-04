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



1.@Component      声明bean的基础注解         不属于以下三类时，用此注解
@Controller     @Component的衍生注解      标注在控制器类上
@Service        @Component的衍生注解      标注在业务类上
@Repository     @Component的衍生注解      标注在数据访问类上（由于与mybatis整合，用的少）

声明bean的时候，可以通过value属性指定bean的名字，如果没有指定，默认为类名首字母小写。 
使用以上四个注解都可以声明bean,但是在springboot集成网络开发中,声明控制器bean只能用@ controller。

2. 
@Resource与@Autowired区别：
@Autowired是spring框架提供的注解而@Resource是JDK提供的注解。
@Autowired默认是按照类型注入,而@Resource默认是按照名称注入。
