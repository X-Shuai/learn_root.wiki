# spring Security 基础

## 登录认证

1. 引入入依赖
2. user实体
3. 密码配置  passwordEncoder
4. UserDetailService 配置 loadByUsername
5. 配置 成功和失败的handler
6. 配置config
**配置congfig类**
```java
@Configuration
   public class BrowserSecurityConfig extends WebSecurityConfigurerAdapter {
       @Autowired
       private MyAuthenticationSucessHandler authenticationSucessHandler;
   
       @Autowired
       private MyAuthenticationFailureHandler authenticationFailureHandler;
   
   
   
       @Override
       protected void configure(HttpSecurity http) throws Exception {
           http.formLogin() // 表单登录
                   // http.httpBasic() // HTTP Basic
                   .loginPage("/authentication/require") // 登录跳转 URL
                   .loginProcessingUrl("/login") // 处理表单登录 URL
                   .successHandler(authenticationSucessHandler) // 处理登录成功
                   .failureHandler(authenticationFailureHandler) // 处理登录失败
                   .and()
                   .authorizeRequests() // 授权配置
                   .antMatchers("/authentication/require", "/login.html").permitAll() // 登录跳转 URL 无需认证
                   .anyRequest()  // 所有请求
                   .authenticated() // 都需要认证
                   .and().csrf().disable();
       }
   }
```

## 图片验证码的登录实现

 1. 图像生成
 2. 前端获取
 3. 提交验证,在密码验证前进行验证
 4. 判断验证码是否正确
 **图片验证码对象**
 ```java
 @Data
public class ImageCode {
    private BufferedImage image;
    private String code;
    private LocalDateTime expireTime;
    public ImageCode() {
    }
    public ImageCode(BufferedImage image, String code, int expireIn) {
        this.image = image;
        this.code = code;
        this.expireTime = LocalDateTime.now().plusSeconds(expireIn);
    }
    public ImageCode(BufferedImage image, String code, LocalDateTime expireTime) {
        this.image = image;
        this.code = code;
        this.expireTime = expireTime;
    }
    public boolean isExpire() {
        return LocalDateTime.now().isAfter(expireTime);
    }
}
 ```
 **生成图像**

```java
        /***
        **图像生成
        */
    private ImageCode createImageCode() {
        int width = 100; // 验证码图片宽度
        int height = 36; // 验证码图片长度
        int length = 4; // 验证码位数
        int expireIn = 120; // 验证码有效时间 120s

        BufferedImage image = new BufferedImage(width, height, BufferedImage.TYPE_INT_RGB);
        Graphics g = image.getGraphics();

        Random random = new Random();

        g.setColor(getRandColor(200, 250));
        g.fillRect(0, 0, width, height);
        g.setFont(new Font("Times New Roman", Font.ITALIC, 20));
        g.setColor(getRandColor(160, 200));
        for (int i = 0; i < 155; i++) {
            int x = random.nextInt(width);
            int y = random.nextInt(height);
            int xl = random.nextInt(12);
            int yl = random.nextInt(12);
            g.drawLine(x, y, x + xl, y + yl);
        }

        StringBuilder sRand = new StringBuilder();
        for (int i = 0; i < length; i++) {
            String rand = String.valueOf(random.nextInt(10));
            sRand.append(rand);
            g.setColor(new Color(20 + random.nextInt(110), 20 + random.nextInt(110), 20 + random.nextInt(110)));
            g.drawString(rand, 13 * i + 6, 16);
        }
        g.dispose();
        return new ImageCode(image, sRand.toString(), expireIn);
    }

    private Color getRandColor(int fc, int bc) {
        Random random = new Random();
        if (fc > 255) {
            fc = 255;
        }
        if (bc > 255) {
            bc = 255;
        }
        int r = fc + random.nextInt(bc - fc);
        int g = fc + random.nextInt(bc - fc);
        int b = fc + random.nextInt(bc - fc);
        return new Color(r, g, b);
    }
```
**接口:**
```java
@GetMapping("/code/image")
    public void createCode(HttpServletRequest request, HttpServletResponse response) throws IOException {
        ImageCode imageCode = createImageCode();
        //存放到redis或session中
        ImageIO.write(imageCode.getImage(), "jpeg", response.getOutputStream());
    }
```
**界面获取**
```html
 <span style="display: inline">
            <input type="text" name="imageCode" placeholder="验证码" style="width: 50%;"/>
            <img src="/code/image"/>
        </span>
```

**校验验证码**
```java
/**
 * @program: security_root
 * @description: 验证码校验类
 * @author: xs-shuai.com
 * @create: 2020-02-27 14:19
 **/
@Configuration
public class ValidateCodeFilter extends OncePerRequestFilter {

    /****
     * 失败处理
     */
    @Autowired
    private MyAuthenticationFailureHandler myAuthenticationFailureHandler;

   //注入redis 或session


    /***
     * 处理验证码校验是否正确
     * @param httpServletRequest
     * @param httpServletResponse
     * @param filterChain

     */
    @Override
    protected void doFilterInternal(HttpServletRequest httpServletRequest, HttpServletResponse httpServletResponse, FilterChain filterChain) throws ServletException, IOException {
        if (StringUtils.equalsIgnoreCase("/login", httpServletRequest.getRequestURI())
                && StringUtils.equalsIgnoreCase(httpServletRequest.getMethod(), "post")) {
            try {
                validateCode(new ServletWebRequest(httpServletRequest));
            } catch (ValidateCodeException e) {
                myAuthenticationFailureHandler.onAuthenticationFailure(httpServletRequest, httpServletResponse, e);
                return;
            }
        }
        filterChain.doFilter(httpServletRequest, httpServletResponse);
    }

        /**
        **校验验证码 抛出异常 验证码错误 或验证码为空 
        */
    private void validateCode(ServletWebRequest servletWebRequest) throws ServletRequestBindingException {
       // ImageCode codeInSession =  获取到请求时放入的验证码
        String codeInRequest = ServletRequestUtils.getStringParameter(servletWebRequest.getRequest(), "imageCode");

        if (StringUtils.isBlank(codeInRequest)) {
            throw new ValidateCodeException("验证码不能为空！");
        }
        if (codeInSession == null) {
            throw new ValidateCodeException("验证码不存在！");
        }
        if (codeInSession.isExpire()) {
           //认证成功删除保存的验证码对象
            throw new ValidateCodeException("验证码已过期！");
        }
        if (!StringUtils.equalsIgnoreCase(codeInSession.getCode(), codeInRequest)) {
            throw new ValidateCodeException("验证码不正确！");
        }
        sessionStrategy.removeAttribute(servletWebRequest, ValidateController.SESSION_KEY_IMAGE_CODE);

    }
}

```
**修改配置**
```java
@Configuration
public class BrowserSecurityConfig extends WebSecurityConfigurerAdapter {
    //认证成功的handler 跳转首页或提示页面后后跳转
    @Autowired
    private MyAuthenticationSuccessHandler authenticationSuccessHandler;
    //认证失败的handler  提示失败信息
    @Autowired
    private MyAuthenticationFailureHandler authenticationFailureHandler;

    //验证码验证的filter
    @Autowired
    private ValidateCodeFilter validateCodeFilter;

    @Override
    protected void configure(HttpSecurity http) throws Exception {
        //密码验证前加入
        http.addFilterBefore(validateCodeFilter, UsernamePasswordAuthenticationFilter.class)
                .formLogin() // 表单登录
                // http.httpBasic() // HTTP Basic
                .loginPage("/login.html") // 登录跳转 URL
                .loginProcessingUrl("/login") // 处理表单登录 URL
                .successHandler(authenticationSuccessHandler) // 处理登录成功
                .failureHandler(authenticationFailureHandler) // 处理登录失败
                .and()
                .authorizeRequests() // 授权配置
                .antMatchers("/authentication/require","/code/image", "/login.html").permitAll() // 登录跳转 URL 无需认证
                .anyRequest()  // 所有请求
                .authenticated() // 都需要认证
                .and().csrf().disable();
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }
    
}

```

## 记住我

**配置数据源**

```yaml
//数据源配置
spring:
  datasource:
    url: jdbc:mysql://192.168.0.109:3307/security_learn?useUnicode=yes&characterEncoding=UTF-8&useSSL=false
    username: root
    password: root
    driver-class-name: com.mysql.jdbc.Driver

```
持久化到数据源
创建表结构
```sql
CREATE TABLE persistent_logins (
    username VARCHAR (64) NOT NULL,
    series VARCHAR (64) PRIMARY KEY,
    token VARCHAR (64) NOT NULL,
    last_used TIMESTAMP NOT NULL
)
```

**表单实现**
注意:name一定是remeber-me
```html
<input type="checkbox" name="remember-me"/> 记住我
```
**配置类**
```java
@Configuration
public class BrowserSecurityConfig extends WebSecurityConfigurerAdapter {
    @Autowired
    private MyAuthenticationSucessHandler authenticationSucessHandler;

    @Autowired
    private MyAuthenticationFailureHandler authenticationFailureHandler;

    @Autowired
    private ValidateCodeFilter validateCodeFilter;

    @Autowired
    private DataSource dataSource;
    @Autowired
    private UserDetailService userDetailService;


    /**
    PersistentTokenRepository为一个接口类，
    这里我们用的是数据库持久化，所以实例用的是PersistentTokenRepository的实现类JdbcTokenRepositoryImpl。
    JdbcTokenRepositoryImpl需要指定数据源，所以我们将配置好的数据源对象DataSource
     注入进来并配置到JdbcTokenRepositoryImpl的dataSource属性中。
    createTableOnStartup属性用于是否启动项目时创建保存token信息的数据表，这里设置为false，我们自己手动创建
     */
    @Bean
    public PersistentTokenRepository persistentTokenRepository() {
        JdbcTokenRepositoryImpl jdbcTokenRepository = new JdbcTokenRepositoryImpl();
        jdbcTokenRepository.setDataSource(dataSource);
        jdbcTokenRepository.setCreateTableOnStartup(false);
        return jdbcTokenRepository;
    }

    @Override
    protected void configure(HttpSecurity http) throws Exception {
        //密码验证前加入
        http.addFilterBefore(validateCodeFilter, UsernamePasswordAuthenticationFilter.class)
                .formLogin() // 表单登录
                // http.httpBasic() // HTTP Basic
                .loginPage("/login.html") // 登录跳转 URL
                .loginProcessingUrl("/login") // 处理表单登录 URL
                .successHandler(authenticationSucessHandler) // 处理登录成功
                .failureHandler(authenticationFailureHandler) // 处理登录失败
                .and()
                //>>>>>>>>记住我的配置<<<<
                .rememberMe()
                .tokenRepository(persistentTokenRepository()) // 配置 token 持久化仓库
                .tokenValiditySeconds(3600) // remember 过期时间，单为秒
                .userDetailsService(userDetailService) // 处理自动登录逻辑
                .and()
                .authorizeRequests() // 授权配置
                .antMatchers("/authentication/require","/code/image", "/login.html").permitAll() // 登录跳转 URL 无需认证
                .anyRequest()  // 所有请求
                .authenticated() // 都需要认证
                .and().csrf().disable();
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }
}

```





## 手机验证码登陆

**验证码对象**
```java
@Data
public class SmsCode {
    private String code;
    private LocalDateTime expireTime;

    public SmsCode(String code, int expireIn) {
        this.code = code;
        this.expireTime = LocalDateTime.now().plusSeconds(expireIn);
    }

    public SmsCode(String code, LocalDateTime expireTime) {
        this.code = code;
        this.expireTime = expireTime;
    }

    /***
     * 过期
     * @return
     */
    public boolean isExpire() {
        return LocalDateTime.now().isAfter(expireTime);
    }
}
```
**发送验证码接口**
```java
 @GetMapping("/code/sms")
    public void createSmsCode(HttpServletRequest request, HttpServletResponse response, String mobile) throws IOException {
        SmsCode smsCode = createSMSCode();
        //可以放到redis中或缓存
        
        // 输出验证码到控制台代替短信发送服务
        System.out.println("您的登录验证码为：" + smsCode.getCode() + "，有效时间为60秒");
    }
```















# oauth2

oAuth 协议为用户资源的授权提供了一个安全的、开放而又简易的标准。与以往的授权方式不同之处是 oAuth 的授权不会使第三方触及到用户的帐号信息（如用户名与密码）,第三方获得认证授权就会获的资源的访问权限,

**概念**  
- 第三方应用:  客户端,用户可以访问资源的端,网页 app 小程序等,相对于我们的服务而言为第三方,而对于我们使用qq或微信登录而言,我能们的产品相对于微信或QQ而言是第三方应用程序
- 资源所有者:就是用户
- 用户代理:浏览器,app等,用户需要使用这些去访问属于他的资源
- 认证服务器:用于处理认证的服务器,验证账号,分配权限
- 资源服务器:用的资源存放位置,
  

 **实现流程**

**认证服务器:** 认证服务器负责对用户进行认证，并授权给客户端权限。在为每一个客户端分配一个client_id  
**oauth2开放平台:** 开放平台是一种协议,客户端自己去这上面进行注册、申请，通过之后系统自动分配 client_id ，并完成配置的自动更新（通常是写进数据库）。通常需要填写客户端程序的类型（Web、App 等）、企业介绍、执照、想要获取的权限等等信息。这些信息在得到服务提供方的人工审核通过后，开发平台就会自动分配一个 client_id 给客户端了。
 - 申请的客户端填写一个回调地址,www.xs-shuai.com/auth
 - 授权成功后,跳转到www.xs-shuai.com/auth?access_token=123456789
 - 客户端在接口获取token,代表授权操作已完成  
 **refresh Token**   
 - token 是授权凭证,可能会泄露,一般有一定的有效期,所以token过期后的个刷新接口,获得新的token
 - 在获取token时,也会返回一个refresh_token,保存到客户端以便下一次进行获取
 - 通过refreshtoken获得新的token,请求接口后客户端保存refresh_token就会失效,在刷新接口会重定向到回调地址返回refresh_token和access_token

## 授权模式

客户端获得用户的授权,才能获得token,授权方式如下
- implicit：简化模式，不推荐使用
- authorization code：授权码模式
- resource owner password credentials：密码模式
- client credentials：客户端模式  

**简化模式** 

纯静态的资源,没有后端服务,只有js控制的代码,不能保存token,只能通过用户授权,重定向到页面,之后获得token,访问资源  
**==授权模式==**  
授权码模式适用于有自己的服务器的应用，它是一个一次性的临时凭证，用来换取 access_token 和 refresh_token。
  xs-server.com提供授权服务 xs-client 访问的客户端,
1. 用户访问到xs-client,在xs-client需要获得用户的token,
2. xs-client发起认证请求,xs-server返回授权页面,
3. 用户授权
4. 重定向到xs-client的回调地址,获得code,
5. 地址再次请求到认证服务器
6. 获取授权access_token和refresh_token
7. 保存refres_token和access_token,访问资源

**密码模式:**   
密码模式中，用户向客户端提供自己的用户名和密码。客户端使用这些信息，向 "服务商提供商" 索要授权。用户必须把自己的密码给客户端，但是客户端不储存密码。仅获得token,和refreshtoken

**客户端模式:**  

如果信任关系再进一步，或者调用者是一个后端的模块，没有用户界面的时候，可以使用客户端模式。鉴权服务器直接对客户端进行身份验证，验证通过后，返回 token

# 实践SSO
1. 需要一个授权服务器,
2. 两个客户端

**授权服务配置**
1. user类
```java
@Data
public class MyUser implements Serializable {
    private static final long serialVersionUID = 3497935890426858541L;
    private String userName;
    private String password;
    private boolean accountNonExpired = true;
    private boolean accountNonLocked= true;
    private boolean credentialsNonExpired= true;
    private boolean enabled= true;
}

```
2. userService配置

```java
@Component
public class UserDetailService implements UserDetailsService {
    @Autowired
    private PasswordEncoder passwordEncoder;

    @Override
    public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
        MyUser user = new MyUser();
        user.setUserName(username);
        user.setPassword(this.passwordEncoder.encode("123456"));
//随意配置一个对象
        return new User(username, user.getPassword(), user.isEnabled(),
                user.isAccountNonExpired(), user.isCredentialsNonExpired(),
                user.isAccountNonLocked(), AuthorityUtils.commaSeparatedStringToAuthorityList("user:add"));
    }
}

```
3. 配置WebSecurityConfig

```java
@Configuration
public class WebSecurityConfig  extends WebSecurityConfigurerAdapter {
    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }
    默认配置
    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http.formLogin()
                .and()
                .authorizeRequests()
                .anyRequest()
                .authenticated();
    }
}
```
4. 授权配置

```java
@Configuration
@EnableAuthorizationServer
public class SsoAuthorizationServerConfig extends AuthorizationServerConfigurerAdapter {

    @Autowired
    private PasswordEncoder passwordEncoder;
    @Autowired
    private UserDetailService userDetailService;

    @Bean
    public TokenStore jwtTokenStore() {
        return new JwtTokenStore(jwtAccessTokenConverter());
    }

    @Bean
    public JwtAccessTokenConverter jwtAccessTokenConverter() {
        JwtAccessTokenConverter accessTokenConverter = new JwtAccessTokenConverter();
        accessTokenConverter.setSigningKey("test_key");
        return accessTokenConverter;
    }

    @Override
    public void configure(ClientDetailsServiceConfigurer clients) throws Exception {
    //在内存中配置客户端
        clients.inMemory()
                .withClient("app-a")
                .secret(passwordEncoder.encode("app-a-1234"))
             .authorizedGrantTypes("refresh_token","authorization_code")
                .accessTokenValiditySeconds(3600)
                .scopes("all")
                .redirectUris("http://127.0.0.1:9090/app1/login")
        .and()
                .withClient("app-b")
                .secret(passwordEncoder.encode("app-b-1234"))
                .authorizedGrantTypes("refresh_token","authorization_code")
                .accessTokenValiditySeconds(7200)
                .scopes("all")
                .redirectUris("http://127.0.0.1:9091/app2/login");
    }

    @Override
    public void configure(AuthorizationServerEndpointsConfigurer endpoints) {
        endpoints.tokenStore(jwtTokenStore())
                .accessTokenConverter(jwtAccessTokenConverter())
                .userDetailsService(userDetailService);
    }
    @Override
    public void configure(AuthorizationServerSecurityConfigurer security) {
        security.tokenKeyAccess("isAuthenticated()"); // 获取密钥需要身份认证
    }
}

```

6. server的yml配置
```yml
server:
  port: 8080
  servlet:
    context-path: /server
```

**客户端配置**
1.配置congfig
```java
@Order(101)
@Configuration
@EnableGlobalMethodSecurity(prePostEnabled = true)
public class WebSecurityConfigurer extends WebSecurityConfigurerAdapter {
}
```
2.启动类添加配置
```java
@EnableOAuth2Sso
@SpringBootApplication
public class OssApplicationOne {
    public static void main(String[] args) {
        SpringApplication.run(OssApplicationOne.class,args);
    }
}
```
3.yml的配置

	配置clientid和client_secret 以及授权服务地址

```yml
security:
  oauth2:
    client:
      client-id: app-a
      client-secret: app-a-1234
      user-authorization-uri: http://127.0.0.1:8080/server/oauth/authorize
      access-token-uri: http://127.0.0.1:8080/server/oauth/token
    resource:
      jwt:
        key-uri: http://127.0.0.1:8080/server/oauth/token_key
server:
  port: 9090
  servlet:
    context-path: /app1
```
4.客户端2的yml配置
	启动类加入注解
```yml
security:
  oauth2:
    client:
      client-id: app-b
      client-secret: app-b-1234
      user-authorization-uri: http://127.0.0.1:8080/server/oauth/authorize
      access-token-uri: http://127.0.0.1:8080/server/oauth/token
    resource:
      jwt:
        key-uri: http://127.0.0.1:8080/server/oauth/token_key
server:
  port: 9091
  servlet:
    context-path: /app2

```


# 源码部分



![https://user-gold-cdn.xitu.io/2018/1/3/160b9fd026c8e4fb?w=1620&h=1622&f=png&s=53539](https://user-gold-cdn.xitu.io/2018/1/3/160b9fd026c8e4fb?imageView2/0/w/1280/h/960/format/webp/ignore-error/1)

**AuthAuthenticationManager**

提供了认证方法的入口，接收一个`Authentiaton`对象作为参数;

```java
public interface AuthenticationManager {
	Authentication authenticate(Authentication authentication)
			throws AuthenticationException;
}

```
**ProviderManager**
AuthenticationManager 的一个实现类，提供了基本的认证逻辑和方法；它包含了一个 List<AuthenticationProvider> 对象，通过 AuthenticationProvider 接口来扩展出不同的认证提供者(当Spring Security默认提供的实现类不能满足需求的时候可以扩展AuthenticationProvider 覆盖supports(Class<?> authentication)方法)；
AuthenticationManager 接收 Authentication 对象作为参数，并通过 authenticate(Authentication) 方法对其进行验证；AuthenticationProvider实现类用来支撑对 Authentication 对象的验证动作；UsernamePasswordAuthenticationToken实现了 Authentication主要是将用户输入的用户名和密码进行封装，并供给 AuthenticationManager 进行验证；验证完成以后将返回一个认证成功的 Authentication 对象；


```java


```