For this to work, webdrivermanager dependency should be added in Pom.xml

**Chrome Driver**

  ChromeDriverManager.getInstance().setup();
  driver = new ChromeDriver();

**Firefox Driver**
  
FirefoxDriverManager.getInstance().setup();
  driver = new FirefoxDriver();