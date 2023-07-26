## 生成验证码

### **Kaptcha** 

科学上网 官网：http://code.google.com/archive/p/kaptcha

#### 导入jar包

mvnrepository.com网站上找kaptcha 对应依赖粘贴到pom.xml

#### 编写Kaptcha配置类

#### 生成随机字符、生成图片

config文件夹下新建一个KaptchaConfig

添加Configuration表明是配置类

类中添加Bean注解 

```java
//Producer是Kaptcha的核心接口
public Producer kaptchaProducer(){
    //Spring boot没有为Kaptcha提供自动配置 需要手动设置
    Properties properties = new Properties();
    properties.setProperty("kaptcha.image.width","100");
    properties.setProperty("kaptcha.image.hight","40");
    properties.setProperty("kaptcha.textproducer.font.size","32");
    properties.setProperty("kaptcha.textproducer.font.color","0,0,0");//黑色
    properties.setProperty("kaptcha.textproducer.char.string","0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZ");
    properties.setProperty("kaptcha.textproducer.char.length","4");
    properties.setProperty("kaptcha.textproducer.noise.impl","com.google.code.kaptcha.impl.NoNoise");//生成的图片上的噪音干扰选项

    DefaultKaptcha kaptcha = new DefaultKaptcha();//核心接口的默认实现类
    Config config = new Config(properties);
    kaptcha.setConfig(config);
    return kaptcha;
}
```

#### 使用

LoginController里单独请求生成验证码的方法

```java
@RequestMapping(path = "/kaptcha",method = RequestMethod.*GET*)
public void getKaptcha(HttpServletResponse response, HttpSession session){
    //生成验证码
    String text = kaptchaProducer.createText();
    BufferedImage image = kaptchaProducer.createImage(text);

    //将验证码存入session
    session.setAttribute("kaptcha",text);

    //将图片输出给浏览器
    response.setContentType("image/png");
    try {
        OutputStream os = response.getOutputStream();
        ImageIO.*write*(image,"png",os);
    } catch (IOException e) {
        *logger*.error("响应验证码失败:" + e.getMessage());
    }
}
```

#### 验证

启动服务 直接访问localhost:8080/community/kaptcha

会直接生成一个四位的随机图片 每次刷新会得到一个新的

#### 应用到登录页面

login.html找到对应的验证码的路径修改为<img th:src="@{/kaptcha}"

访问localhost:8080/community/login可以看到对应的验证码位置图片修改 再次刷新会再次修改

**点击超链接刷新**：使用js实现

```html
<a href="javascript:refresh_kaptcha();" class="font-size-12 align-bottom">刷新验证码</a></div>
```

超链接调用refresh_kaptcha方法

```html
<script>
    function refresh_kaptcha(){
    	var path = CONTEXT_PATH + "/kaptcha?p=" + Math.random();
    	$("#kaptcha").attr("src",path);
	}
</script>
```

