# 一、简介：<br>
1、组件化开发框架，无侵入式切换网络请求框架retrofit与volley，以及数据库的管理框架等等组件的封装，如果想使用自己的网络请求框架或者数据库框架，直接切换即可。<br>
2、本框架主要由一个主项目和6个lib组成，用config.gradle采用统一的配置,统一管理编译版本及依赖包的版本，避免出现编译出错等的问题。<br>
3、封装了mvp模式，mvvm在开发当中。<br>
4、一些相关的业务可以作为一个module组件单独开发，开发完毕根据配置动态编译到主项目即可。<br>
5、可配置多渠道、多应用打包。<br>
![](C:\Users\ytg\Desktop\1531206375(1).jpg)<br>
# 二、模块介绍<br>
1、app 主要是来测试lib里一些功能的以及功能的使用范例。<br>
2、library是下拉刷新、上拉加载的请求框架。<br>
3、p_common是一些通用工具类的封装总结。<br>
4、p_db是对数据库的封装，对数据库的操作都是以对象的形式。<br>
5、p_okhttp 这个可以是你自己封装的网络请求，这里没做处理，自行添加<br>
6、p_retrofit_rx是对retrofit网络请求和rxjava异步处理的封装。<br>
7、p_volley是对volley网络请求框架的封装<br>
8、p_moduletest是一个业务模块的组件化的示例，可以单独开发运行，也可以动态配置变异成lib到打包到项目里。<br>
# 三、详细使用说明<br>
    在使用本框架的时候，新建一个项目，依赖自己需要的模块。如果想使用别的项目的某一个模块，可以根据本地私有化部署来实现，具体的看连接
[本地私有化部署](https://mp.weixin.qq.com/s?__biz=MzA3NzMxODEyMQ==&mid=2666454231&idx=1&sn=36afbf827cc3a5d94ccef545ef3f5235&chksm=8449ae51b33e274780f8f16fe4ea43acc5d6fdae0e67429af5bc350ac61c158e450257bbc6e8#rd)<br>
1、先看config.gradle<br>
 isOkhttp = false //来配置网络请求框架 选择性编译<br>
    moduleTestIsModule = false //配置组件是单独运行还是 编译到朱项目里去<br>
 if (rootProject.ext.isOkhttp) {<br>
        compile project(':p_okhttp')<br>
    } else {<br>
        compile project(':p_volley')<br>
    }<br>
if(moduleTestIsModule){<br>
    apply plugin: 'com.android.application'<br>
}else{<br>
    apply plugin: 'com.android.library'<br>
}<br>
/*全局配置信息及第三方依赖统一管理*/<br>
`ext{<br>
   isOkhttp = false //来配置网络请求框架 选择性编译<br>
    moduleTestIsModule = false //配置组件是单独运行还是 编译到朱项目里去<br>
    project.ext {<br>
        buildToolsVersion = "26.0.0"<br>
        compileSdkVersion = 26<br>
        minSdkVersion = 16<br>
        versionName = "1.0.0"<br>
        versionCode = 1<br>
        targetSdkVersion=21<br>
    }<br>
    android = [<br>
            androidSupportSdkVersion: "26.1.0"<br>
    ]<br>

    dependencies = [
            "appcompat_v7"                   : "com.android.support:appcompat-v7:${android["androidSupportSdkVersion"]}",
            "constraint_layout"              : 'com.android.support.constraint:constraint-layout:1.1.0',
            "runner"                         : 'com.android.support.test:runner:1.0.2',
            "espresso_core"                  : 'com.android.support.test.espresso:espresso-core:3.0.2',
            。。。。。。。。
    ]
}`
<br>
这样每一个lib或者module 的build.gradle文件里可以统一这样写，保证版本一致。<br>
`android {
    compileSdkVersion parent.ext.compileSdkVersion
    buildToolsVersion parent.ext.buildToolsVersion


    defaultConfig {
        minSdkVersion parent.ext.minSdkVersion
        versionCode parent.ext.versionCode
        versionName parent.ext.versionName
        testInstrumentationRunner "android.support.test.runner.AndroidJUnitRunner"
        flavorDimensions "versionCode"
    }
.....
}
`
2、





