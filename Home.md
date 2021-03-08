1 java 注解
@Api(apiName = "google.com")
Observable<JSONObject>login(@Param("username")String username);
@Retention(RetentionPolicy.RUNTIME)
@Target({ElementType.PARAMETER})
public @interface Param {
    String value() default "";
}
返回类型中的范型可以通过如下返回:
Type type = ((ParameterizedType) method.getGenericReturnType()).getActualTypeArguments()[0];
param 参数的value可以通过
String key = ((Param)(annotations[j])).value();



