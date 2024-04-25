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


1.内连接 隐式: select 字段列表 from 表1,表2 where 条件...; 显式: select字段列表 from表1 [inner] join表2 on条件..;

外连接 左外: select字段列表from表1 left join表2 on条件….; 右外:select 字段列表 from 表1 right join 表2 on 条件 …..;
3.子查询 标量子查询 列子查询 行子查询 表子查询

lombok @Data 提供了更综合的生成代码功能(@Getter + @setter + @Tostring + @EqualsAndHashCode)。 @NoArgsConstructor 为实体类生成无参的构造器方法。 @AllArgsConstructor 为实体类生成除了static修饰的字段之外带有各参数的构造器方法。

XML的映射：

用于判断条件是否成立，如果条件为true，则拼接SQL。 形式: ...2.

where 元素只会在子元素有内容的情况下才插入where子句，而且会自动去除子句的开头的AND或OR

动态地在行首插入SET关键字,并会删掉额外的逗号。(用在update语句中)

PageHelper分页插件 引入依赖:pagehelper-spring-boot-starter 使用:PageHelper.startPage(pageNum, pageSize);List list = empMapper.list(); Page page = (Page)list;
