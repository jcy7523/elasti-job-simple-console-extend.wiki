### 下载源码后，需要安装lombok插件。
### 修改登录控制
* /elastic-job-lite-console/src/main/resources/conf/auth.properties
> 修改文件格式：  
    用户名=密码,注册中心名称1|注册中心名称2|…..  
   #root.username=root  
   #root.password=root  
   #guest.username=guest  
   #guest.password=guest  
   #用户名=密码,注册中心1|注册中心2   
   test1=test1,fucps-center|test-center   
  root=root  
  guest=guest  
  test2=test2  

* io.elasticjob.lite.lifecycle.security. WwwAuthFilter  
修改读取配置的代码和密码验证的代码  
 ```
    // 登录用户  
    private static Map<String, User> userMap = new HashMap<String, User>();  
    
    @Override  
    public void init(final FilterConfig filterConfig) throws ServletException {  
        Properties props = new Properties();  
        URL classLoaderURL = Thread.currentThread().getContextClassLoader().getResource("");  
        if (null != classLoaderURL) {  
            String configFilePath = Joiner.on(FILE_SEPARATOR).join(classLoaderURL.getPath(), "conf", "auth.properties");  
            try {  
                props.load(new FileInputStream(configFilePath));  
            } catch (final IOException ex) {  
                log.warn("Cannot found auth config file, use default auth config.");  
            }  
        }  
       Set<Object> userNameSet = props.keySet();  
       for(Object userName : userNameSet){  
    	   String passwordAndPrivlege = (String)props.get(userName);  
    	   String password = "";  
    	   String privlege = "";  
    	   if(org.apache.commons.lang3.StringUtils.isNotEmpty(passwordAndPrivlege)){  
    		   String[] passwordAndPrivlegeArr = passwordAndPrivlege.split(",");  
    		   if(passwordAndPrivlegeArr.length == 2){  
    			   password = passwordAndPrivlegeArr[0];  
    			   privlege = passwordAndPrivlegeArr[1];  
    		   }else{  
    			   // 没有设置权限  
    			   password = passwordAndPrivlege;  
    		   }  
    	   }  
    	   userMap.put( (String)userName  + ":" + password, new User((String)userName, privlege));  
       }  
        //rootUsername = props.getProperty("root.username", ROOT_DEFAULT_USERNAME);  
        //rootPassword = props.getProperty("root.password", ROOT_DEFAULT_PASSWORD);  
        //guestUsername = props.getProperty("guest.username", GUEST_DEFAULT_USERNAME);  
       // guestPassword = props.getProperty("guest.password", GUEST_DEFAULT_PASSWORD);  
    }  
     
    @Override  
    public void doFilter(final ServletRequest request, final ServletResponse response, final FilterChain chain) throws IOException, ServletException {  
        HttpServletRequest httpRequest = (HttpServletRequest) request;  
        HttpServletResponse httpResponse = (HttpServletResponse) response;  
        String authorization = httpRequest.getHeader("authorization");  
        if (null != authorization && authorization.length() > AUTH_PREFIX.length()) {  
            authorization = authorization.substring(AUTH_PREFIX.length(), authorization.length());  
            User user = userMap.get(new String(Base64.decodeBase64(authorization)));  
            if (user != null) {  
            	authenticateSuccess(httpRequest, httpResponse, user);  
            	chain.doFilter(httpRequest, httpResponse);  
            }  
            else {
                needAuthenticate(httpResponse);
            }
        } else {  
            needAuthenticate(httpResponse);  
        }  
    }  
    
    private void authenticateSuccess(final HttpServletRequest request, final HttpServletResponse response, final User user) {  
    	boolean isGuest = !ROOT_DEFAULT_USERNAME.equals(user.getUsername());  
    	response.setStatus(200);  
        response.setHeader("Pragma", "No-cache");  
        response.setHeader("Cache-Control", "no-store");  
        response.setDateHeader("Expires", 0);  
        response.setHeader("identify", isGuest ? GUEST_IDENTIFY : ROOT_IDENTIFY);  
        request.getSession().setAttribute("username", user);  
    }
```
* 修改获取注册中心配置集合的代码  
先找到入口：RegistryCenterRestfulApi.load方法，修改regCenterService.loadAll()调用为根据session中存储的user调用。    
```
public final class RegistryCenterConfigurationServiceImpl implements RegistryCenterConfigurationService {  
    private static final String ROOT_DEFAULT_USERNAME = "root";   

    ..... 
    
    @Override  
    public RegistryCenterConfigurations loadAll(User user) {  
    	String privilege = user.getPrivileges();  
    	RegistryCenterConfigurations registryCenterConfigurations = loadGlobal().getRegistryCenterConfigurations();  
    	Set<RegistryCenterConfiguration> set = registryCenterConfigurations.getRegistryCenterConfiguration();  
    	if(ROOT_DEFAULT_USERNAME.equals(user.getUsername())){  
    		return registryCenterConfigurations;  
    	}  
    	for(RegistryCenterConfiguration config : set){  
    		if(privilege.indexOf(config.getName()) == -1){  
    			set.remove(config);  
    		}  
    	}  
    	return registryCenterConfigurations;  
    }  
```  
### 打包生成console包，启动访问。  