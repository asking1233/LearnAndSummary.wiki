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
在注解中想直接用Param("xxx")形式的话
定义注解必须要：
 String value() default ""。记住函数名一定会要是value

2 android studio打包的时候 可以在BuildConfig 中动态插入静态变量。defaultConfig{buildConfigField("String", "APP_ENV", """\"$appEnvValue\"""")}


3 flutter 中saveLayer和clipPath会非常耗时，非常影响性能

3       
get 是纯幂等的操作，也就是说get 请求不会产生副作用，post 是一个非幂等炒作 会有副作用。如果把所有的get 都换成post 会导致cdn 请求失效，给web 服务器带来极大的压力

4 编译so的时候 如果需要依赖其他so，可以通过 add_library(hello SHARED IMPORTED) set_target_properties(hello PROPERTIES IMPORTED_LOCATION ${CMAKE_SOURCE_DIR}/${ANDROID_ABI}/libhello.so )的形式，手动引入。 target_link_libraries( # Specifies the target library.
                       native-lib
        hello
                       # Links the target library to the log library
                       # included in the NDK.
                       ${log-lib} )

5 getevent 可以获取用户操作屏幕的数据，可以用于用例回放。

6 adb tcpip 5555。可以开启adb 网络调试，可以获取到adb 相关数据

7 java 构造函数还没完成，就并发操作的时候，这个时候如果发生异常是无法捕捉的

8 cmake编译的时候，需要先include_directories。比如先include_directories(demo/jni)
  如果说要把一个文件下面所有的cpp用一个文件来表示，可以用
file(GLOB_RECURSE SRC_DIR_LIST
        "demo/*.cpp"),然后再add_library(export_name,SHARE,${SRC_DIR_LIST})

9 ln -sfn 可以用于指定软连接


