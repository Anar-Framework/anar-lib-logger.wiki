#### 1. Rolling Config

```
@Configuration
public class RollingLoggerConfig {

	private static final RollingFileAppender ANAR_ROLLING_APPENDER = new RollingFileAppender();

	static {
		
		ANAR_ROLLING_APPENDER.setAppend(true);
		ANAR_ROLLING_APPENDER.setAppenderName("org.apache.log4j.RollingFileAppender");
		ANAR_ROLLING_APPENDER.setFileName("logs/server_name.log");
		ANAR_ROLLING_APPENDER.setFileNamePattern("logs/server_name-%d{yyyy-MM-dd-HH}-%i.log");
		ANAR_ROLLING_APPENDER.setMaxFileSize("5MB");
		ANAR_ROLLING_APPENDER.setTotalCap("50MB");
		ANAR_ROLLING_APPENDER.setMaxHistory(10);
		ANAR_ROLLING_APPENDER.setImmediateFlush(true);
	}

	public static Logger getLogger(Class<?> className) {
		return Logfactory.getDefaultRollingFileLogger(ANAR_ROLLING_APPENDER, className);
	}
	
}

```

Add following in your class

```
private static final Logger LOGGER = RollingLoggerConfig.getLogger(MyClass.class);


LOGGER.info(LoggerConstants.LOG_USER_ACTION, ServiceGenericConstants.APPLICATION_NAME, ServiceGenericConstants.APPLICATION_ID, "My Message Comes Here");
```


#### 2. Console Adapter 

```

@Configuration
public class ConsoleLoggerConfig {

	private static final ConsoleAppender ANAR_CONSOLE_APPENDER = new ConsoleAppender();

	static {
		
        ANAR_CONSOLE_APPENDER.setAppenderName("testConsoleappender");
        ANAR_CONSOLE_APPENDER.setImmediateFlush(true);
        ANAR_CONSOLE_APPENDER.setTarget("System.out");
	}

	public static Logger getLogger(Class<?> className) {
		return Logfactory.getDefaultRollingFileLogger(ANAR_CONSOLE_APPENDER, className);
	}
	
}

```


Add following in your class

```
private static final Logger LOGGER = ConsoleLoggerConfig.getLogger(MyClass.class);


LOGGER.info(LoggerConstants.LOG_USER_ACTION, ServiceGenericConstants.APPLICATION_NAME, ServiceGenericConstants.APPLICATION_ID, "My Message Comes Here");
```

#### 3. File Adapter 

```

@Configuration
public class FileLoggerConfig {

	private static final FileAppender ANAR_FILE_APPENDER = new FileAppender();

	static {
		ANAR_FILE_APPENDER.setAppenderName("testFileappender");
        ANAR_FILE_APPENDER.setAppend(true);
        ANAR_FILE_APPENDER.setFileName(FILENAME);
        ANAR_FILE_APPENDER.setImmediateFlush(true);
        ANAR_FILE_APPENDER.setPrudent(false);
	}

	public static Logger getLogger(Class<?> className) {
		return Logfactory.getDefaultRollingFileLogger(ANAR_FILE_APPENDER, className);
	}
	
}

```

Add following in your class

```
private static final Logger LOGGER = FileLoggerConfig.getLogger(MyClass.class);


LOGGER.info(LoggerConstants.LOG_USER_ACTION, ServiceGenericConstants.APPLICATION_NAME, ServiceGenericConstants.APPLICATION_ID, "My Message Comes Here");
```
